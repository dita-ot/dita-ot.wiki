> [!Note]
> The target audience for this document is map-first pre-processing developers.

Map-first pre-processing at a high level is split into two stages, in order:

1. Map processing (`preprocess2.maps`)
2. Topic processing (`preprocess2.topics`)

## Map processing

Map processing is split into following stages, in order:

1. `map-reader`
1. `map-mapref`
1. `map-reader-profile`
1. `map-branch-filter`
1. `map-keyref`
1. `map-conrefpush`
1. `map-conref`
1. `map-profile`

## Topic processing

Topic processing is split into following stages, in order:

1. `topic-reader`
1. `topic-branch-filter`
1. `topic-map-conref`
1. `topic-keyref`
1. `topic-copy-to`
1. `topic-conrefpush`
1. `topic-conref`
1. `topic-profile`
1. `preprocess2.topic-fragment`
1. `topic-chunk`
1. `topic-move-meta-entries`
1. `topic-maplink`
1. `topic-topicpull`
