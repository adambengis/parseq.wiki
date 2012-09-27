ParSeq is available in binary and source form.

# Getting ParSeq Binaries

ParSeq releases are published to the [Maven Central Repository](http://search.maven.org/).

## Maven

To use ParSeq with Maven, include this dependency (changing `version` as appropriate):

```
<dependency>
    <groupId>com.linkedin.parseq</groupId>
    <artifactId>parseq</artifactId>
    <version>1.0.0</version>
</dependency>
```

## Ivy

To use ParSeq with Ivy, include this dependency (changing `rev` as appropriate):

```
<dependency org="com.linkedin.parseq" name="parseq" rev="1.0.0" />
```

## Binary Download

The binaries for ParSeq can also be [downloaded directly](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.linkedin.parseq%22%20AND%20a%3A%22parseq%22).

# Building ParSeq from Source

To build ParSeq from source, download and install the following build pre-requisites:

* [Java JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html). It is possible to compile ParSeq with Java 1.7 but our releases are compiled with Java 1.6.
* [Apache Ant](http://ant.apache.org/index.html) 1.8.2 or later.
* _Optionally_ [node.js](http://nodejs.org/) and [npm](https://github.com/isaacs/npm) for trace visualization.

To build ParSeq:

1. Clone the ParSeq repository: `git clone git://github.com/linkedin/parseq.git`

2. Use `ant test` to verify that the source code passes all unit tests. If you do not have node.js installed, you can skip the javascript tests with: `ant -Dno.test.tracevis=1 test`

3. Use `ant dist` to build the ParSeq library into the dist directory.