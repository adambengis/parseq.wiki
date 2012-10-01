You can integrate ParSeq with your project using a dependency management tool (such as [Ivy](#ivy) or [Maven](#maven)), [download the binaries](#binaries) directly, or [build ParSeq from source](#source).

# Dependency Management Integration

ParSeq releases are hosted on the [Maven Central Repository][]. We provide steps for integration with two common dependency management tools in the following subsections.

<a name="ivy"></a>
## Ivy Integration

To integrate with an Ivy project, add the code block below to your `ivy` file. Make sure to update `*rev*` to the release you intend to consume (for example: `1.0.0`).

```
<dependency org="com.linkedin.parseq" name="parseq" rev="*rev*" />
```

<a name="maven"></a>
## Maven Integration

To integrate with a Maven project, add the code block below to your `pom` file. Make sure to update `*version*` to the release you intend to consume (for example: `1.0.0`).

```
<dependency>
    <groupId>com.linkedin.parseq</groupId>
    <artifactId>parseq</artifactId>
    <version>1.0.0</version>
</dependency>
```

<a name="binaries"></a>
# Binaries

You can download the latest release of ParSeq (the JAR, javadoc, and sources) from the [Maven Central Repository][]. You can get older releases of ParSeq from this repository as well.

We do not include dependencies in the JAR hosted directly on the Maven Central Repository, so be sure to check the pom file for necessary dependencies.

<a name="source"></a>
# Building ParSeq from Source

To build ParSeq from source, download and install the following build pre-requisites:

* [Java JDK 1.6](http://www.oracle.com/technetwork/java/javase/downloads/index.html). It is possible to compile ParSeq with Java 1.7 but our releases are compiled with Java 1.6.
* [Apache Ant](http://ant.apache.org/index.html) 1.8.2 or later.
* _Optionally_ [node.js](http://nodejs.org/) and [npm](https://github.com/isaacs/npm) for trace visualization.

To build ParSeq:

1. Clone the ParSeq repository: `git clone git://github.com/linkedin/parseq.git`

2. Use `ant test` to verify that the source code passes all unit tests. If you do not have node.js installed, you can skip the javascript tests with: `ant -Dno.test.tracevis=1 test`

3. Use `ant dist` to build the ParSeq library into the dist directory.

[Maven Central Repository]: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.linkedin.parseq%22%20AND%20a%3A%22parseq%22