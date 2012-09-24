This guide explains how to build ParSeq from source.

1. Download and install [Java JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html). While it is possible to compile ParSeq with Java 1.7, we are currently performing release builds with 1.6.

2. Install [Apache Ant](http://ant.apache.org/index.html). We currently use version 1.8.2.

3. Optionally install [node.js](http://nodejs.org/) and [npm](https://github.com/isaacs/npm) for trace visualization.

4. Clone the ParSeq repository: `git clone git://github.com/linkedin/parseq.git`

5. Use `ant test` to verify that the source code passes all unit tests. If you do not have node.js installed, you can skip the javascript tests with: `ant -Dno.test.tracevis=1 test`

6. Use `ant dist` to build the ParSeq library into the dist directory.
