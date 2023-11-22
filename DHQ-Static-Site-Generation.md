# DHQ Static Site Generation

<!-- Intro describing what this accomplishes -->

DHQ’s static site processes are driven by the build tool [Apache Ant](https://ant.apache.org/manual/index.html). When you run Ant, it will look for a `build.xml` file in your current directory, and use the “targets” defined in that file to execute a series of tasks. [DHQ’s build file](https://github.com/Digital-Humanities-Quarterly/dhq-journal/blob/static_site_generation/build.xml) can be found in the main directory of the repository, along with the [modifiable properties](https://github.com/Digital-Humanities-Quarterly/dhq-journal/blob/static_site_generation/build-properties.xml) defined by DHQ.


## Installing Ant

In order to run an Ant build, you will first need to have Ant installed. If you only plan to run Ant through the oXygen editor, you don’t have to do anything special — oXygen comes bundled with Ant and will be able to process your build file without any additional installation from you. If you plan to run Ant through the Terminal (command line), however, please keep reading.

You should check to see if you already have Ant installed by running `ant -version` from your Terminal. If Ant is installed, you should see a message that includes the version number and compilation date of your copy of Ant. If Ant is *not* installed, the Terminal will report that the command was not found.

If you are on a Linux computer, search your package manager for the `ant` package. If it is not available, you may have to install Ant using one of the other methods described below.

If you are on a Mac or using Linux, you can obtain Ant through the [Homebrew package manager](https://brew.sh/). Once Homebrew is installed, you can run `brew install ant` from the command line.

To install Ant from a binary distribution, you can obtain a copy of the current release from the [Ant Binary Distributions](https://ant.apache.org/bindownload.cgi) page. Then, follow the instructions in the [“Installing Apache Ant” documentation](https://ant.apache.org/manual/index.html).


## Using Ant for DHQ

This is an overview on how to use Ant. More specific workflows are covered later in this document.

An Ant [build file](https://github.com/Digital-Humanities-Quarterly/dhq-journal/blob/static_site_generation/build.xml) lists various `<target>`s, each of which represents a separate workflow you might employ. If you do not name the `<target>` you want to execute, Ant will run the target named in the `default` attribute on `<project>`, around line 1. In the DHQ’s build file, the default build target is `previewArticle`, which generates HTML for proofing an article.

### Running Ant from the command line

First, navigate to your local copy of the DHQ repository. For example:

```shell
cd /Users/aclark/Documents/DHQ/dhq-journal
```

A basic Ant command looks like this:

```shell
ant [target]
```

You can either:
- omit `[target]` to run the default build target, `previewArticle`; *or*
- replace `[target]` with the name of the build target you would like to use instead.

For a list of DHQ’s `<target>s`, you can run

```shell
ant help
```


#### Ant with Saxon for XSL transformations

Most of DHQ’s build targets require the XSLT processor Saxon HE. When you run Ant, you’ll probably need to tell Ant to load in the processor from DHQ’s `common/lib` directory. This is what an Ant command would look like in a Mac or Linux shell:

```shell
ant -lib common/lib [target]
```

On Windows, the command would look like this:

```shell
ant -lib common\lib [target]
```

The DHQ build file checks to make sure that Saxon is available before attempting to run any XSLT stylesheets. If you forget the `-lib common/lib` argument, don’t worry! Ant will put out a message describing the right command to use for your operating system.


#### Ant with pre-set properties

Some of DHQ’s build targets will ask you to define some value to be used in processing. By default, these targets will provide a prompt where you will type or paste in the value you want. However, you can also provide these values ahead of time using this format:
```shell
ant [-Dproperty=value] [target]
```

For example, the `previewArticle` target will default to asking you for the ID of the article you’d like to preview:

```shell
> ant -lib common/lib previewArticle

Buildfile: /Users/aclark/Documents/DHQ/dhq-journal/build.xml

previewArticle:

    [input] Please type the ID of the article you want to preview:

000668
```

If you want to quickly repeat the same transformation, you could instead provide the article ID as part of the command, e.g.:

```shell
ant -lib common/lib -Darticle.id=000668 previewArticle
```


### Running Ant from oXygen

*TO DO*

***

## Build targets

### Getting an article preview


### Generating a full static copy of DHQ


<!--
Other possible sections: 
  comparison with old system, 
  inconsistencies -->