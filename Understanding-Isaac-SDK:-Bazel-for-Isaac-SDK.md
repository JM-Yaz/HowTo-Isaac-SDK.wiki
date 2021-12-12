# Bazel Isaac SDK

_The following document is an attempt at elaborating how to understand the implementation of BUILD files inside of Isaac SDK. With this document you should be able to understand the lecture of BUILD files and their implementation for personalized components, modules, applications, graphs and subgraphs. This document is based on the following Bazel documentation pages:_ [_Concepts and Terminology_](https://docs.bazel.build/versions/master/build-ref.html#concepts-and-terminology)_,_ [_Working with External Dependencies_](https://docs.bazel.build/versions/master/external.html#working-with-external-dependencies)_,_ [_Bazel Tutorial: Build a C++ Project_](https://docs.bazel.build/versions/master/tutorial/cpp.html#bazel-tutorial-build-a-c-project) _and_ [_Common C++ Build_](https://docs.bazel.build/versions/master/cpp-use-cases.html#common-c-build-use-cases) [_Use Cases_](https://docs.bazel.build/versions/master/cpp-use-cases.html#common-c-build-use-cases)_. It is also based on the Isaac SDK moduel.bzl BUILD file found under_ /isaac/sdk/bzl _where most libraries used in the development of Isaac SDK applications are documented. The documentation is not final, and will be edited and fine-tuned with time. It is highly recommended that before you dive into this documentation, you go through the setup and tutorials on [NVIDIA's website](https://docs.nvidia.com/isaac/isaac/doc/index.html)._

  

Concepts and Terminology
------------------------

Here we are going to introduce some concepts and terminologies that will facilitate the understanding of BUILD files and the definition of certain files within the Isaac framework.

### Workspace

A Workspace defines a certain area where you're actually working and creating new concepts, objects or coming up with new ideas. If you work on the first floor, the product of your work has no direct relationship with the product of the second floor. The thoughts and processes would have most likely originated from the floor or Workscape where you work in.

  

In Bazel, a directory that contains a WORKSPACE file is identified as the root directory for a project's structure. You can keep it empty and you will be all [set up](https://docs.bazel.build/versions/master/tutorial/cpp.html#set-up-the-workspace). The Workspace is usually referred to as a repository.

  

### Package

A Package is a tool that allows you the conception of your product inside a Workspace. In Bazel, a Package is defined by a BUILD file that is located in a directory within the Workspace. A package contains elements which are called targets and the BUILD file that defines its function as a package.

  

In Isaac SDK, usually the targets of a package are the applications, graphs, subgraphs, modules and or components created. The targets names are called [Labels](https://docs.bazel.build/versions/master/build-ref.html#labels) and knowing how to refer to them is crucial.

```
@com_nvidia_isaac_sdk//bzl:module.bzl
```

  

Here, we are referring to the module.bzl target located in the bzl package inside the /isaac/sdk repository. This is how it was named in the WORKSPACE file. If we happen to be referring to this repository within its workspace we could do it this way:

```
//bzl:module.bzl
```

  

The general label format goes along this way:

```
//packagename:filename
```

  

### Extensions, Libraries and Rules

An extension is a tool you need to be able to enhance your understanding of certain concepts while trying to develop your product. It might contain a set of Libraries that give you access to valuable information or a set of Rules that define some of your ideas.

  

In Bazel, [extensions are loaded](https://docs.bazel.build/versions/master/build-ref.html#load) at the top level of the BUILD file along with the exact libraries or rules needed. Usually build rules are language specific and aim to achieve specific objectives.

  

In Isaac SDK for example, we can look up the rules that are commonly used during the development of an application inside of /isaac/sdk/bzl/module.bzl. These rules allow you to define modules, components, graphs, subgraphs and more.

  

### Dependencies

Usually when working in an office, your woreaonrk depends on somebody else's deliverable and your deliverable might be needed for someone else's task. This is what should be defined inside of your BUILD files.

  

If, in your package, a certain file depends of another within the same package, different packages or different workspace, this should be mentioned within the rule related to that file. The [Bazel documentation](https://docs.bazel.build/versions/master/build-ref.html#dependencies) explains clearly how to define dependencies neatly.

  

In Isaac SDK, when creating a module or a component, there are a set of default dependencies that are defined. The reason behind this is because these targets are necessary for the creation of any module or component. This way we avoid having to define them at creation each time. This is explicitly shown inside the module.bzl file. Here for example we see how the isaac\_cc\_module rule was defined:

```
def isaac_cc_module(
  (...)
  default_deps = [
        Label("@com_nvidia_isaac_engine//engine/alice"),
        Label("@com_nvidia_isaac_engine//engine/core"),
        Label("//messages"),
    ]
  (...)
```

  

Creating the BUILD file
-----------------------

A package, as mentioned earlier, is a container of different elements such as, in Isaac, modules, components, applications etc. . In Isaac SDK, a lot of built-in modules are available for the user to include inside their components or packages.

> _"By definition, every package contains a BUILD file, which is a short program. BUILD files are evaluated using an imperative language,_ [_Starlark_](https://github.com/bazelbuild/starlark/)_. They are interpreted as a sequential list of statements." -_ [_Bazel Documentation on BUILD files_](https://docs.bazel.build/versions/master/build-ref.html#BUILD_files)_._

  

A BUILD file is characterized mainly by a set of rules that you first need to load at the beginning of your BUILD file. The rules have different attributes that specify the roles of each set of code within a package and their dependencies, whether they depend on files from within the package itself or within external packages.

  

To start off, we are going to define a certain package to create a new module with its component. We first create a new folder with the package\_name under packages in /isaac/sdk/packages along with all the other packages. We then add the component needed along with its header file. We now create an empty BUILD file inside this same folder to define it as a package.

```
jeanmarie@jm-pc:~/isaac/sdk/packages/package_name$ ls -al
total 36
drwxr-xr-x  2 jeanmarie jeanmarie 4096 Feb 23 09:50 .
drwxr-xr-x 73 jeanmarie jeanmarie 4096 Feb 23 09:31 ..
-rw-r--r--  1 jeanmarie jeanmarie 8539 Feb 22 14:59 ComponentName.cpp
-rw-r--r--  1 jeanmarie jeanmarie 8179 Feb 22 14:41 ComponentName.hpp
-rw-r--r--  1 jeanmarie jeanmarie 6448 Feb 22 16:28 BUILD
```

> Please note that the choice of this location for the component file is strictly subjective. However, most modules and components are located under this directory and we thought of following the convention initiated by the ISAAC developers to add up new packages.

  

The **first line** of your BUILD file **should always** define what extension you want to first load along with the extensions needed. Here, we wanted to create a module with some components.

```
load("//bzl:module.bzl", "isaac_component", "isaac_cc_module")
```

  

We are loading the module.bzl extension located under /isaac/sdk/bzl. Since we are working under the /isaac/sdk repository, we can define the extension's path by starting off with "//". All packages within the same repository can be loaded locally with "//". If this was not the case, you could look up [the documentation](https://docs.bazel.build/versions/master/external.html#working-with-external-dependencies) to understand how external dependencies work. In Isaac SDK, they can be loaded as follows:

```
load("@com_nvidia_isaac_sdk//bzl:module.bzl", "isaac_component", "isaac_cc_module")
```

  

Now that we have loaded the needed libraries we should start by defining the module's name in order to be able to import it from any application later on.

```
isaac_cc_module(
    name = "module_name",
    deps = [
        "component_name",
    ],
)
```

  

Here, we defined the module's name along with its dependencies. Here, its only dependency is the only component we have at hand. This way when we want to use the module, the module will need to systematically execute the component needed. You will understand in a few why the component is defined with the snake\_case\_style.

  

Next, we define the component's name along with its dependencies. The component you create might be independent of other modules or components. If this is not the case you will define the dependencies as follows

```
isaac_component(
    name = "component_name",
    deps = [
        "//packages/some_package_name:some_component",
        "//packages/some_other_package_name/internal_package:some_other_component",
        "@com_nvidia_isaac_sdk//a_way_of_using_external_package/module:xyz_component",
    ],
)
```

  

You might be asking yourself how we chose the dependencies. In fact, the dependencies relate to the methods, classes, components and modules you might be using inside your codelet. Without specifying them inside the BUILD file, you won't be able to include them inside your codelets.

> Regarding naming **components** and referring to others in the dependencies using the snake\_case\_style inside of your BUILD files: the module.bzl library automatically takes the snake\_case\_component\_name and transforms it into a CamelCaseStyle as follows: SnakeCaseComponent. It also automatically initializes the srcs and hdrs attributes of the component as the SnakeCaseComponent.cpp and SnakeCaseComponent.hpp respectively. You can find how it exactly works by opening the library's BUILD file.  
> Here is a short description you can find on there as well: "_A shortcut to create a library for a single component. Ideally every component should be in its own library to avoid entangled link dependency. is the name of the component and this library in snake case. The source and header files are automatically referenced by using the same name but using UpperCamelCase. The libraries alice, core and messages are automatically added as link dependencies. For example: isaac\_component(name = "dummy\_image\_viewer", deps = \[...\]) will use the two files DummyImageViewer.hpp and DummyImageViewer.cpp."_ **THIS DOES NOT WORK WITH MODULES!**


You now have the basic knowledge to allow you and understand and create BUILD files. Don't forget to refer to the Bazel references mentioned at the beginning of the documentation for further information.