Welcome to the HowTo-Isaac-SDK wiki! I highly recommend that you go through [the setup and tutorial of Isaac SDK on NVIDIA's website](https://docs.nvidia.com/isaac/isaac/doc/index.html) first before referring to this documentation.

# Bazel for Isaac SDK

_This document is an attempt at elaborating how to understand the implementation of BUILD files inside of Isaac SDK. With this document you should be able to understand the lecture of BUILD files and their implementation for personalized components, modules, applications, graphs and subgraphs. This document is based on the following Bazel documentation pages: [Concepts and Terminology](https://docs.bazel.build/versions/master/build-ref.html#concepts-and-terminology), [Working with External Dependencies](https://docs.bazel.build/versions/master/external.html#working-with-external-dependencies), [Bazel Tutorial: Build a C++ Project](https://docs.bazel.build/versions/master/tutorial/cpp.html#bazel-tutorial-build-a-c-project) and [Common C++ Build Use Cases](https://docs.bazel.build/versions/master/cpp-use-cases.html#common-c-build-use-cases). It is also based on the  Isaac SDK moduel.bzl BUILD file found under /isaac/sdk/bzl where most libraries used in the development of Isaac SDK applications are documented. The documentation is not final, and will be edited and fine-tuned with time._

## Concepts and Terminology

Here we are going to introduce some concepts and terminologies that will facilitate the understanding of BUILD files and the definition of certain files within the Isaac framework.

### Workspace

A Workspace defines a certain area where you're actually working and creating new concepts, objects or coming up with new ideas. If you work on the first floor of a company, the product of your work has no direct relationship with the product of the second floor. The thoughts and processes would have most likely originated from the floor or Workscape where you work in. 

In Bazel, a directory that contains a WORKSPACE file is identified as the root directory for a project's structure. You can keep it empty and you will be all [set up](https://docs.bazel.build/versions/master/tutorial/cpp.html#set-up-the-workspace). The Workspace is usually referred to as a repository.

### Package

A Package is a tool that allows you the conception of your product inside a Workspace. In Bazel, a Package is defined by a BUILD file that is located in a directory within the Workspace. A package contains elements which are called targets and the BUILD file that defines its function as a package.

In Isaac SDK, usually the targets of a package are the applications, graphs, subgraphs, modules and or components created. The targets names are called Labels and knowing how to refer to them is crucial.
`@com_nvidia_isaac_sdk//bzl:module.bzl`

Here, we are referring to the module.bzl target located in the bzl package inside the /isaac/sdk repository. This is how it was named in the WORKSPACE file. If we happen to be referring to this repository within its workspace we could do it this way:

`//bzl:module.bzl`

The general label format goes along this way:

`//packagename:filename`




