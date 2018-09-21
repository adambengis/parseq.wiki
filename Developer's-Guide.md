The easiest way to get and use ParSeq is with a dependency management tool, such as [Ivy](#ivy) or [Maven](#maven). These and similar tools will automatically get all required dependencies for ParSeq.

You can also [download the binaries][maven-central], but you must also download ParSeq's dependencies (see the [`pom`][maven-central] for a list of dependencies).

Lastly, if you want the very latest code or want to make changes to ParSeq, you can [build ParSeq from source](#source).

# Dependency Management Integration

ParSeq releases are hosted on the [Maven Central Repository][maven-central]. We provide steps for integration with two common dependency management tools in the following subsections.

<a name="gradle"></a>
## Gradle Integration
To integrate with an Gradle project, add the snippet below to your `build.gradle` file. Change the version value to the release you intend to consume.
```
dependencies {
   compile group: 'com.linkedin.parseq', name: 'parseq', version:'3.0.0'
}
```

<a name="ivy"></a>
## Ivy Integration

To integrate with an Ivy project, add the code block below to your `ivy` file. Make sure to update `*rev*` to the release you intend to consume (for example: `2.0.5`).

```
<dependency org="com.linkedin.parseq" name="parseq" rev="*rev*" />
```

<a name="maven"></a>
## Maven Integration

To integrate with a Maven project, add the code block below to your `pom` file. Make sure to update `*version*` to the release you intend to consume (for example: `2.0.5`).

```
<dependency>
    <groupId>com.linkedin.parseq</groupId>
    <artifactId>parseq</artifactId>
    <version>2.0.5</version>
</dependency>
```

<a name="source"></a>
# Building ParSeq from Source

To build ParSeq from source, download and install the following build pre-requisites:

* [Java JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html).
* [Apache Ant](http://ant.apache.org/index.html) 1.8.2 or later.
* _Optionally_ [node.js](http://nodejs.org/) and [npm](https://github.com/isaacs/npm) for trace visualization.

To build ParSeq:

1. Clone the ParSeq repository: `git clone git://github.com/linkedin/parseq.git`

2. Use `ant test` to verify that the source code passes all unit tests. If you do not have node.js installed, you can skip the javascript tests with: `ant -Dno.test.tracevis=1 test`

3. Use `ant dist` to build the ParSeq library into the dist directory.

[maven-central]: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.linkedin.parseq%22%20AND%20a%3A%22parseq%22