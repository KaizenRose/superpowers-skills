---
name: Environments and tests in Julia
description: How to correctly activate environments and run tests in Julia
when_to_use: when running Julia tests or struggling with project environments in Julia
version: 1.0.0
languages: julia
---

## Julia projects

Julia code is organized into projects, each with a Project.toml (name and dependencies) and potentially a Manifest.toml (lockfile). An environment might contain more than one Julia project in subfolders.

When getting started with a Julia task, run

```sh
${SUPERPOWERS_SKILLS_ROOT}/scripts/julia-env-info
```

to locate all the Project.toml and Manifest.toml files:

```sh
ENV
KEY                      VALUE
julia_present            yes
julia_path               ${HOME}/.juliaup/bin/julia
julia_version            1.11.7
juliaup_present          yes
uses_juliaup             yes
juliaup_default_channel  release
juliaup_default_version  1.11.7
juliaup_default_file     ${HOME}/.julia/juliaup/julia-1.11.7+0.aarch64.apple.darwin14/bin/julia

PROJECTS
PATH
./subdir/Project.toml
./docs/Project.toml

MANIFESTS
PATH                                julia_version
./Manifest.toml                     1.11.7
./docs/Manifest.toml                1.11.7
./subdir/Manifest.toml              1.11.7
./subdir/test/Manifest.toml         1.11.7
```

Then when starting Julia, pass the `--project` flag to specify the directory in which one of them is in. For example,

```sh
julia --project=subdir -e 'using Pkg; Pkg.instantiate()'
```

to instantiate an existing environment (i.e. download dependencies, but do not mutate the environment or lockfile).

Basically every `julia` process you spawn should have a specified `--project` flag pointing to a directory with a project file in it. You can use `.` to refer to the current directory, or `..` to refer to the parent directory. If you want to create a new Julia project, again pass `--project` pointing to the directory you want to create the Julia project in, then Pkg to add dependencies, which will automatically generate the Project.toml file.

Manifest.toml files are Julia-version-specific, and are automatically used when a package is activated to use the existing locked versions of dependencies. This can cause a conflict if the version of Julia you are using is different from the one that was used to resolve the Manifest.toml. That is why the `julia-env-info` script tells you the default version of Julia being used, as well as the one recorded in each Manifest.toml. 

Another common situation is that a Project.toml file will be checked-in to git, but not the Manifest.toml. For libraries, this is common practice, as we cannot specify the versions of all transitive dependencies for our users, as we are one of many libraries. In this case, the local Manifest.toml may get out of date with respect to a Project.toml that incorporates remote changes. When this happens, one gets the warning message:

```
Warning: The project dependencies or compat requirements have changed since the manifest was last resolved.
```

In this case, run `julia --project=my_project -e 'using Pkg; Pkg.resolve()'` to re-resolve the manifest using the latest Project.toml.

Additionally, in some cases, it is OK to delete the Manifest.toml file to start fresh. In other cases, it isn't. You should ask the user if you aren't sure before deleting a file.

## Tests

Most Julia projects use the Test stdlib for tests. Tests are organized into nestable testsets (`@testset`), and individual tests (`@test`).

Here is how to get the docstring for `@test`:

```sh
julia -e 'using Test; println(@doc @test)'
```

To run tests, you **need to activate the right environment** in order to get the test dependencies. There are a few ways to do this:

1. Activate the project itself, and use `Pkg.test`. For example,  `julia --project=subdir -e 'using Pkg; Pkg.test()'`. Then Pkg will figure out the right test environment to use. This will run _all_ of the tests, which may or may not be what you want, but it works basically every time since this is the universal entrypoint to testing in Julia.
2. Activate the test environment using TestEnv.jl. TestEnv.jl is a developer tool which uses the same machinery as Pkg to determine the correct test environment. The advantage here is that it does not run the tests automatically, so you can pick and choose what to run in that environment. For example: `julia --project=subdir -e 'using TestEnv; TestEnv.activate(); include("test/mytests.jl")'`. The problem here is that you need TestEnv to be installed globally as a developer tool for this to work. The user may or may not have it installed. You can ask if they want to install it. To install it globally, run the command `julia -e 'using Pkg; Pkg.add("TestEnv")'`. Here we have _not_ passed `--project`, so we use the global environment. That should be done rarely since most of the time we want the local one. Julia uses _stacked_ environments, so packages installed in the global one can be used when you have a local one installed (but may not be used as undeclared dependencies of a package; instead, add the dependency to the local package's environment if you want to use it from within the package).
3. Some projects have a `test/Project.toml` file. In that case, you can activate the test environment itself: `julia --project=subdir/test -e '...'`. However, TestEnv and Pkg can figure this out, so options (1) and (2) still work in this case.
