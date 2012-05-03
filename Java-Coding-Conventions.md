# Java Coding practices in the DITA-OT

The core developers on the DITA Open Toolkit generally try to keep several coding practices and design patterns in mind when adding to the toolkit's Java code. If you are interested in digging around in the DITA Open Toolkit, or in contributing Java patches back to the core toolkit, you may want to keep these practices in mind.

Note that this page is currently under development.

## General Code Conventions

* Always use the specialized form to refer to elements. That is - do not write code that uses the `indexterm` element name; instead, code should depend upon the class attribute token, such as " topic/indexterm ".
* APIs should not be removed without a lot of thought and preparation.
* All coding must use Java 1.5.
* If you contribute to a Java file, you should add yourself to the Javadoc using `@author` tag. Note that this convention was added recently, so author information from the first few years of OT development is often missing.

The DITA-OT project follows [Code Conventions for the Java TM Programming Language](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) conventions with the following modifications:

* preferred maximum line length is 80 but for readability this can be extended to 120 characters
* use 4 spaces instead of a tab character for indentation

The guidelines set forth in [http://java.sun.com/docs/books/effective/ Effective Java Second Edition] should be followed when possible. Example principles include:

* Item 15: Minimize mutability
* Item 23: Don't use raw types in new code
* Item 44: Write doc comments for all exposed API elements
* Item 46: Prefer for-each loops to traditional for loops
* Item 58: Use checked exceptions for recoverable conditions and run-time exceptions for programming errors

## Boilerplate

As with other coding modules, each Java file should contain a statement at the top indicating the copyright holder, and indicating the license. All code contributed to the toolkit must be compatible with the Apache 2.0 and CPL licenses. The default boilerplate is

    /*
     * This file is part of the DITA Open Toolkit project hosted on
     * Sourceforge.net. See the accompanying license.txt file for
     * applicable licenses.
     */
    /*
     * (c) Copyright IBM Corp. ''YEAR'' All Rights Reserved.
     */

## Imports

Import statements should be explicit in order to overcome name clashes. Blank line separated order of import groups should be:

    java.*
    
    javax.*
 
    *

Imports inside the group should be sorted alphabetically. Static imports should come before normal imports.

## Documenting code

Java code should be documented using Javadoc comment. Instead of using in-line comments to document the code, split the code into smaller methods and document each method.
Do not add in-line change documents for bug fixes, git blame is intended for that purpose.

## Unit tests

Each Java class should have an associated JUnit test case. Test cases must create all temporary files into a temporary folder and delete them after the test is run.