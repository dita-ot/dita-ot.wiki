> [!Note]
> The target audience for this document is DITA-OT developers. It is the normative reference for the design of common processing.

# Common processing

Common processing is the map-first replacement for legacy common processing. Its Ant targets are named `preprocess2*` and are defined in `org.dita.base/build_preprocess2_template.xml`. Legacy common processing is the `preprocess` target.

## Principles

- **Maps first.** Maps do not depend on topics, so all map processing completes before any topic is read. There are usually far more topics than maps, so the final map decides which topics are read and processed.
- **Topics are processed one at a time.** DITA-OT assumes the source set can be larger than memory. Some DITA implementations keep all content in memory; DITA-OT must support very large source sets. Modules must not require all topics in memory at once.
- **Filter before resolving references.** The DITA specification does not set a processing order for filtering, content reference resolution and key space construction, and different orders can give different results ([Processing interoperability considerations](https://dita-lang.org/2.0/dita/non-normative/interoperability-considerations)). DITA-OT filters first. Filtered-out content is never parsed, so its references need not resolve, and later steps process less.
- **Flat temporary directory.** Temporary files are named by hash, so the temporary directory needs no directory structure (see [Temporary file names](#temporary-file-names)).

## Targets

| Target | Purpose |
| --- | --- |
| `preprocess2` | Full common processing: init, `ditaval-merge`, maps, topics, cleanup, copy files |
| `preprocess2-topic` | Optimization for input the user knows is a topic, not a map. Skips map steps and the steps that need a map |
| `preprocess2.maps` | Map stage |
| `preprocess2.topics` | Topic stage |

`preprocess2` runs these targets in order:

1. `preprocess2.init`
2. `ditaval-merge`
3. `preprocess2.maps`
4. `preprocess2.topics`
5. `map-clean-map`
6. `clean-preprocess`
7. `copy-files2` (`copy-image2`, `copy-html2`, `copy-flag`)
8. `preprocess2.post`

```mermaid
flowchart LR
  init[preprocess2.init] --> dv[ditaval-merge] --> maps
  subgraph maps[Map stage]
    direction TB
    m1[map-reader] --> m2[map-mapref] --> m3[map-reader-profile] --> m4[map-branch-filter] --> m5[map-keyref] --> m6[map-iterative-resolution] --> m7[map-conrefpush] --> m8[map-conref] --> m9[map-profile]
  end
  maps --> topics
  subgraph topics[Topic stage]
    direction TB
    t1[topic-reader] --> t2[topic-branch-filter] --> t3[topic-map-conref] --> t4[topic-keyref] --> t5[topic-copy-to] --> t6[topic-conrefpush] --> t7[topic-conref] --> t8[topic-profile] --> t9[topic-fragment] --> t10[topic-chunk] --> t11[topic-move-meta-entries] --> t12[topic-maplink] --> t13[topic-topicpull]
  end
  topics --> clean[map-clean-map, clean-preprocess] --> copy[copy-files2] --> post[preprocess2.post]
```

Extension points `depend.preprocess2.maps.pre`, `depend.preprocess2.maps.post`, `depend.preprocess2.topics.pre` and `depend.preprocess2.topics.post` wrap the map and topic stages.

`preprocess2.init` always sets the temporary file name scheme to `HashTempFileScheme`. It sets `map.filter-on-parse` and `topic.filter-on-parse` to `true` when `filter-stage` is `early`.

## Map stage (`preprocess2.maps`)

Steps run in this order:

| # | Target | Module | Notes |
| --- | --- | --- | --- |
| 1 | `map-reader` | `MapReaderModule` | Reads maps only |
| 2 | `map-mapref` | `MaprefModule` | Merges referenced maps |
| 3 | `map-reader-profile` | `ProfileModule` | Only when `map.filter-on-parse` is `true` |
| 4 | `map-branch-filter` | `MapBranchFilterModule` | |
| 5 | `map-keyref` | `KeyrefModule`, `MaprefModule` | Also stores the key space (`.key-space.xml`) |
| 6 | `map-iterative-resolution` | `MapModule` | Repeats steps 3 to 5 until keyrefs are resolved |
| 7 | `map-conrefpush` | `ConrefPushModule` | |
| 8 | `map-conref` | XSLT `map-conref.xsl` | |
| 9 | `map-profile` | `ProfileModule` | Only when `map.filter-on-parse` is not `true` |

### Rationale

**`map-reader` does not filter.** Map filtering needs subject schemes, and subject schemes can be in nested maps. Nested maps are not merged at read time, so maps cannot be filtered during the initial read as topics can. Filtering follows `map-mapref`.

**Reading.** `MapReaderModule` replaces `gen-list` and `debug-filter` for maps. It reads each map through a SAX pipe, writes the result to the temporary store, and records the referenced maps, topics and other resources in `Job`. It follows map references and reads those maps too. Validation, normalization and key definition collection happen in the same pass.

**Early and late map filtering.** Filtering has two positions because users have different needs. Early filtering (`filter-stage=early`, `map-reader-profile`) reduces the number of resources read. Late filtering (`map-profile`) keeps all resources available during common processing, for workflows that depend on that, even if most of the content is discarded before publishing.

**`map-branch-filter` before `map-keyref`.** Branch filtering creates the copies that key scopes require, so keyref must see its result.

**`map-conrefpush` and `map-conref` last.** Map conref needs the final map structure. Conrefs whose target is not available in the map stage, such as a target in a topic, stay unresolved. `topic-map-conref` resolves them in the topic stage.

### Iterative resolution

`MapModule` repeats `ProfileModule` (when early filtering is on), `MapBranchFilterModule`, `KeyrefModule` and `MaprefModule`. It stops when no `topicref` has `@keyref` and no `@href`, or after `preprocess.max-iteration-count` iterations (default `10`, in `configuration.properties`).

A key can resolve to a map reference. The resolved map brings in new `topicref` elements and key definitions, so keyref and mapref must run again. Iterations reuse the initial subject scheme key space, as normal key resolution does; they do not read new subject schemes.

```mermaid
flowchart TD
  start([Start]) --> check{Unresolved topicref with @keyref and no @href?}
  check -- no --> done([Done])
  check -- yes --> limit{Iteration count reached preprocess.max-iteration-count?}
  limit -- yes --> warn([Warn and stop])
  limit -- no --> p[ProfileModule, if early filtering]
  p --> b[MapBranchFilterModule] --> k[KeyrefModule] --> r[MaprefModule] --> reset[reset modules] --> check
```

`replace-keyref=true` turns `@keyref` into `dita-ot:orig-keyref` even when resolution fails, so a key that cannot be resolved does not keep the loop running. Modules that hold state between runs implement `reset()`, which `MapModule` calls after each iteration.

## Topic stage (`preprocess2.topics`)

Steps run in this order:

| # | Target | Module | Notes |
| --- | --- | --- | --- |
| 1 | `topic-reader` | `TopicReaderModule` | Reads topics that the final map references |
| 2 | `topic-branch-filter` | `TopicBranchFilterModule` | |
| 3 | `topic-map-conref` | XSLT `conref.xsl` | Resolves map conrefs left over from the map stage |
| 4 | `topic-keyref` | `KeyrefModule` | |
| 5 | `topic-copy-to` | `CopyToModule` | |
| 6 | `topic-conrefpush` | `ConrefPushModule` | |
| 7 | `topic-conref` | XSLT `conref.xsl` | |
| 8 | `topic-profile` | `FilterModule` | Only when `map.filter-on-parse` is not `true` |
| 9 | `preprocess2.topic-fragment` | SAX filters | |
| 10 | `topic-chunk` | `ChunkModule` | |
| 11 | `topic-move-meta-entries` | `MoveMetaModule` | |
| 12 | `topic-maplink` | `MoveLinksModule` | |
| 13 | `topic-topicpull` | XSLT `topicpull.xsl` | |

### Rationale

**`topic-reader`.** Reads only topics still referenced after map filtering. Topics that are filtered out are never read.

**`topic-branch-filter` first.** It removes content from topics, so later steps process less.

**`topic-map-conref` before `topic-keyref`.** A map `@conref` can target a topic, and topics are not available in the map stage ([#2420](https://github.com/dita-ot/dita-ot/issues/2420), [#4261](https://github.com/dita-ot/dita-ot/pull/4261)). A `keydef` can carry such a conref in its metadata, for example in `keyword`. The conref must be resolved before `topic-keyref` copies the key text into topics.

**`topic-copy-to` after `topic-keyref`.** Content is duplicated as late as possible, so keys and other steps process the source once, not once per `copy-to` copy.

**`preprocess2.topic-fragment`.** One SAX pass applies these filters: `TopicFragmentFilter`, `NormalizeTableFilter`, `NormalizeSimpleTableFilter`, `CoderefResolver` and `NormalizeCodeblock`. This is an optimization. Order mostly does not matter, except that `CoderefResolver` must run before `NormalizeCodeblock`, because `coderef` content must be inserted before the code block is normalized. The target name is kept for backwards compatibility.

## Cleanup

`map-clean-map` runs after the topic stage, not at the end of the map stage. It removes processing-time structures from maps, and the topic stage may use or rely on them. Removing them last makes the final maps and topics as close to valid DITA as possible. `clean-preprocess` is part of the same final cleanup.

## Temporary file names

`HashTempFileScheme` names a temporary file by the SHA-1 hash of the normalized source URI without fragment, plus the original extension. All files are in the temporary directory root.

Hashing avoids two problems: topics outside the map directory colliding in the temporary directory or escaping it, and the need to move the base directory, which contains all source files, when a newly parsed file references a path above it. DITA-OT calls that adjustment "uplevels". `preprocess2.post` still computes `uplevels` for the output directory.

## Shared infrastructure

Legacy common processing uses these too. They are not part of the common processing design.

- `Job` and `FileInfo` track which files exist for processing or are referenced. `.job.xml` is the serialization of `Job`.
- `.key-space.xml` is the serialization of the root key space.
- `store-type` selects the temporary file Store (Stream Store on disk, or Cache Store in memory).

## Differences from legacy common processing

| Legacy common processing (`preprocess`) | Common processing (`preprocess2`) |
| --- | --- |
| `gen-list` and `debug-filter` read all files and write list files | `MapReaderModule` and `TopicReaderModule` read maps and topics separately |
| Map and topic steps are interleaved | Map stage completes before topic stage |
| Temporary files keep the source directory structure | Temporary files are hash-named |
