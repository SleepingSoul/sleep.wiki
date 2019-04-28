## Overview

First of all, we are using [vcpkg](https://github.com/Microsoft/vcpkg) package manager for almost all libraries in our use.
In my opinion, **vcpkg** is a very convenient solution for it. So, we keep it as a submodule of our repository.

## vcpkg as our submodule

So, our project has its own **vcpkg** instance. All libraries are installed there and used only by our project. Our **vcpkg** instance affects only local environment so you cannot use these libraries from your other projects.

## How it works?

the _install_dependencies_ script is doing the following things:
- install **vcpkg**
- install all libraries using this **vcpkg** instance
- create a **nuget** package that contains all these libraries using **vcpkg** command: `vcpkg integrate project`
- renames this package

And then you install this package using **nuget management console**.

## Why is this good?

Because this way we avoid modifying the **vcproj** file by linking libraries, adding post-build steps for dlls, etc. And we don't need to keep all the libraries in our repository.