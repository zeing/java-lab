# Java Lab

An archive of Java lab exercises. Sources are grouped by topic, with their original filenames and contents preserved.

## Browse the exercises

| Folder | Topics |
| --- | --- |
| [`basics/`](basics/) | Console input and output, loops, and introductory programs. |
| [`numbers/`](numbers/) | Digit reversal, powers, and sums. |
| [`arrays/`](arrays/) | Array comparisons, sorting, rotation, and other small exercises. |
| [`matrices/`](matrices/) | Matrix representation and multiplication exercises. |
| [`geometry/`](geometry/) | Points, rectangles, squares, and triangles with example drivers. |
| [`oop/`](oop/) | Bank accounts, game objects, and inheritance exercises. The two inheritance versions are kept separately because they declare the same class names. |

## Running an exercise

Open or compile one exercise at a time. The sources are in Java's default package; the folders are for browsing, not package names. Files named `Test*.java` are exercise drivers or examples, not a single automated test suite.

For a quick example with JDK 11 or later:

```sh
java basics/hellojava.java
```

For an exercise split across files, compile the related files together. For example:

```sh
mkdir -p /tmp/java-lab-account
javac -d /tmp/java-lab-account oop/accounts/Account.java oop/accounts/Client.java
java -cp /tmp/java-lab-account Client
```

Some exercises are drafts and may not compile unchanged. This repository is not intended to be built as one application.
