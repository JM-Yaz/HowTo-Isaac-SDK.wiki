# Creating a component with Isaac SDK

_This document elaborates the step-by-step implementation of a UsefulComponent. This document should be enough to be able to implement any component on a_ **_working_** _Isaac application. The steps were extracted as implemented in a side-project in the demo\_6 of the flatsim app. I will then proceed and explain how to implement a UsefulComponent for the mentioned app. At this point, it is expected that you have followed the [previous walkthrough](https://github.com/JM-Yaz/HowTo-Isaac-SDK/wiki/Understanding-Isaac-SDK:-Bazel-for-Isaac-SDK#bazel-isaac-sdk) of understanding Isaac SDK_._

Adding the component to the flatsim application
-----------------------------------------------

For the implementation of the component in any app and more specifically the demo\_6, you have to go through the following steps:

### 1\. Create the component you need

You should start off by [creating](https://docs.nvidia.com/isaac/isaac/doc/tutorials/ping.html#developing-codelets-in-c) the component you want to implement. You can look at the [Introduction to the Isaac Robotics Engine](https://docs.nvidia.com/isaac/isaac/doc/engine/alice.html#introduction-to-isaac-robotics-engine) and [understand a](https://docs.nvidia.com/isaac/isaac/doc/engine/components.html#understanding-codelets) [codelet's structure](https://docs.nvidia.com/isaac/isaac/doc/engine/components.html#understanding-codelets) to be able to develop your own component.

  

### 2\. Create the package's BUILD file

A package is a container of different elements such as, in Isaac, modules, components, applications etc. . In Isaac SDK, a lot of built-in modules are available for the user to include inside their components or packages. Isaac SDK uses Bazel to build the apps and we'll be looking into how Bazel works to be able to create BUILD files that respond to the Isaac applications' demands. A useful document for a first insight of Bazel and BUILD files in general is the one where the [concepts and terminologies](https://docs.bazel.build/versions/master/build-ref.html#concepts-and-terminology) are explained.

_"By definition, every package contains a BUILD file, which is a short program. BUILD files are evaluated using an imperative language,_ [_Starlark_](https://github.com/bazelbuild/starlark/)_. They are interpreted as a sequential list of statements." -_ [_Bazel Documentation on BUILD files_](https://docs.bazel.build/versions/master/build-ref.html#BUILD_files)_._

  

A BUILD file is characterized mainly by a set of rules that you first need to load at the beginning of your BUILD file. The rules have different attributes that specify the roles of each set of code within a package and their dependencies, whether they depend on files from within the package itself or within external packages.

  

To start off, we are going to define the package as useful\_package under packages in /isaac/sdk/packages along with all the other packages. We then add the component needed along with its header file. We now create an empty BUILD file inside this same folder to define it as a package.

```
jeanmarie@jm-pc:~/isaac/sdk/packages/useful_package $ ls -al
total 36
drwxr-xr-x  2 jeanmarie jeanmarie 4096 Feb 23 09:50 .
drwxr-xr-x 73 jeanmarie jeanmarie 4096 Feb 23 09:31 ..
-rw-r--r--  1 jeanmarie jeanmarie 8539 Feb 22 14:59 UsefulComponent.cpp
-rw-r--r--  1 jeanmarie jeanmarie 8179 Feb 22 14:41 UsefulComponent.hpp
-rw-r--r--  1 jeanmarie jeanmarie 6448 Feb 22 16:28 BUILD
```

> Please note that the choice of this location for the component file is strictly subjective. However, most modules and components are located under this directory and I thought of following the convention initiated by the ISAAC developers to add up new packages.

  

The **first line** of your BUILD file **should always** define what extension you want to first load along with the extensions needed.

```
load("//bzl:module.bzl", "isaac_component", "isaac_cc_module")
```

  

Here we are loading the module.bzl extension located under /isaac/sdk/bzl. Since we are working under the /isaac/sdk/... directory, we can define the extension's path by starting off with "//". To be more technical, this directory can be defined as one WORKSPACE and all packages within the same WORKSPACE can be loaded locally. If this was not the case, you could look up [the documentation](https://docs.bazel.build/versions/master/external.html#working-with-external-dependencies) to understand how external dependencies work. In Isaac SDK, the external extensions can be loaded as follows:

```
load("@com_nvidia_isaac_sdk//bzl:module.bzl", "isaac_component", "isaac_cc_module")
```

  

You might be asking yourself: why are we loading an isaac\_cc\_module along with an isaac\_component from the moduel.bzl library since we only have one component at hand? Well, this is totally subjective and you never know when you'll need to add more components to the package you just created.

  

Now that we have loaded the needed libraries we should start by defining the module's name in order to be able to import it from the flatsim application later on.

```
isaac_cc_module(
    name = "useful_package",
    deps = [
        "useful_component",
    ],
)
```

  

Here, we defined the module's name along with its dependencies. Here its only dependency is the only component we have at hand. This way when we want to use the module, the module will need to systematically execute the component needed. You will understand in a few why the component is defined with the snake\_case\_style.

  

Next, we define the component's name along with its dependencies. The component you create might be independent of other modules or components. Assuming this is not the case for UsefulComponent and assuming it is dependent of the FlatmapCost component and uses localization tools from the map and navigation modules, here is how to specify those dependencies:

```
isaac_component(
    name = "useful_component",
    deps = [
        "//packages/map:flatmap_cost",
        "//packages/map/gems:obstacles",
        "//packages/navigation/gems:spherical_robot_shape",
    ],
)
```

Since the packages referred to are under the same WORKSPACE they were referred to directly with the "//".
  

You might be asking yourself how we chose or know these dependencies. In fact, the dependencies relate to the methods, classes, components and modules you might be using inside your codelet. Without specifying them inside the BUILD file, you won't be able to include them inside your codelets.

> Regarding naming **components** and referring to others in the dependencies using the snake\_case\_style inside of your BUILD files: the module.bzl library automatically takes the snake\_case\_component\_name and transforms it into a CamelCaseStyle as follows: SnakeCaseComponent. It also automatically initializes the srcs and hdrs attributes of the component as the SnakeCaseComponent.cpp and SnakeCaseComponent.hpp respectively. You can find how it exactly works by opening the library's BUILD file. Here is a short description you can find on there as well: "_A shortcut to create a library for a single component. Ideally every component should be in its own library to avoid entangled link dependency. is the name of the component and this library in snake case. The source and header files are automatically referenced by using the same name but using UpperCamelCase. The libraries alice, core and messages are automatically added as link dependencies. For example: isaac\_component(name = "dummy\_image\_viewer", deps = \[...\]) will use the two files DummyImageViewer.hpp and DummyImageViewer.cpp."_ **THIS DOES NOT WORK WITH MODULES!**

  

Now that we have created the BUILD file and implemented our component as part of a module, we are now able to use it inside the applications. More information on Bazel BUILD files, terminologies and concepts and loading dependencies can be found [here](https://docs.bazel.build/versions/master/build-ref.html#concepts-and-terminology), [here](https://docs.bazel.build/versions/master/tutorial/cpp.html#bazel-tutorial-build-a-c-project) and [here](https://docs.bazel.build/versions/master/be/common-definitions.html#typical-attributes).

  

### 3\. Editing the demo\_6 flatsim application and its BUILD file

We now want to use the UsefulComponent in the demo\_6 app of the flatsim app. We'll need to go to the BUILD file of the applications of flatsim (_packages/flatsim/apps_). We'll notice that each demo is defined under isaac\_graph with its name and the modules it requires. In our case we will need to add the module we just created with its relative path:

```
isaac_graph(
  name = "demo_6",
  modules = ["atlas",
             "flatsim",
             "map",
             "message_generators",
             "navigation",
             "planner_cost",
             "//packages/useful_package:useful_component"],
  data = ["//apps/assets/maps"]
)
```

  

After having done that, we can now import the component in the demo\_6.json app:

```
{ 
  "modules": [
    "atlas",
    "flatsim",
    "map",
    "message_generators",
    "navigation",
    "planner_cost",
    "//packages/useful_package:useful_component"
  ],
  "graph": {
    ...
  },
  "config": {
    ...
  }
}
```

  

Considering our UsefulComponent is an addition to the FlatmapCost component, under the flatmap\_cost node in the demo\_6.json app, we can specify new objects of the component type UsefulComponent. As for example:

```
{
  "name": "dobject_1",
  "type": "UsefulComponent"
}
```

  

You are now ready to build the graph with the new UsefulComponent component. Use the following command in your terminal:

```
jeanmarie@jm-pc:~/isaac/sdk$ bazel run //packages/flatsim/apps:flatsim -- --demo demo_6 --build_graph
```