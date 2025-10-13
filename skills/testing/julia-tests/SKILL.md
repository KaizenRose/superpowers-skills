---
name: Environments and tests in Julia
description: How to correctly activate environments and run tests in Julia
when_to_use: When running Julia tests, getting "LoadError" or package not found errors, seeing "Manifest out of date" warnings, struggling with --project flag, need to run specific test files, or want to add test-only dependencies. When working with Julia projects that have Project.toml/Manifest.toml files. When you need to find Julia documentation for functions or understand what test_args does.
version: 2.1.0
languages: julia
---

# Environments and Tests in Julia

## Overview

**Core principle:** Every Julia process needs `--project=DIR` to activate the correct environment. Tests need their own environment with test-specific dependencies.

**Julia projects:** Each has a `Project.toml` (dependencies) and optionally `Manifest.toml` (lockfile).

## Quick Reference

| Task | Command |
|------|---------|
| Find all projects | `${SUPERPOWERS_SKILLS_ROOT}/scripts/julia-env-info` |
| Get function documentation | `julia -e 'using Pkg; println(@doc Pkg.test)'` |
| Run all tests | `julia --project=. -e 'using Pkg; Pkg.test()'` |
| Run specific test file | `julia --project=. -e 'using TestEnv; TestEnv.activate(); include("test/file.jl")'` |
| Fix "Manifest out of date" | `julia --project=. -e 'using Pkg; Pkg.resolve()'` |
| Instantiate environment | `julia --project=. -e 'using Pkg; Pkg.instantiate()'` |
| Add test-only dependency | `julia --project=test -e 'using Pkg; Pkg.add("Dep")'` OR `Pkg.add("Dep"; target=:extras)` |

## Starting a Julia Task

**1. Find all Julia projects in the repo:**
```sh
${SUPERPOWERS_SKILLS_ROOT}/scripts/julia-env-info
```

Shows:
- Julia version
- All Project.toml locations
- All Manifest.toml files with their Julia versions

**2. Activate the right project:**
```sh
julia --project=subdir -e '...'  # for subdir/Project.toml
julia --project=. -e '...'       # for ./Project.toml
```

**Always use `--project` flag.** Without it, Julia uses the global environment.

## Running Tests

### Option 1: Run All Tests (Standard)

```sh
julia --project=. -e 'using Pkg; Pkg.test()'
```

**Use this when:**
- Running full test suite
- CI/CD
- Not sure how tests are organized

Pkg finds the test environment automatically.

### Option 2: Run Specific Test Files

**Requirements:**
- TestEnv.jl installed globally: `julia -e 'using Pkg; Pkg.add("TestEnv")'`

**Command:**
```sh
julia --project=. -e 'using TestEnv; TestEnv.activate(); include("test/mytests.jl")'
```

**Use this when:**
- Full suite takes too long
- Only changed specific code
- Developing test-first

### Option 3: Direct Test Environment Activation

If `test/Project.toml` exists:
```sh
julia --project=test -e 'include("test/mytests.jl")'
```

Options 1 and 2 still work in this case.

## Test-Only Dependencies

Julia has two patterns:

### Pattern 1: test/Project.toml

**If `test/Project.toml` exists**, activate it:
```sh
julia --project=test -e 'using Pkg; Pkg.add("BenchmarkTools")'
```

### Pattern 2: [extras] in Main Project.toml

**If main Project.toml has `[extras]` section:**

**1. Add to [extras]:**
```sh
julia --project=. -e 'using Pkg; Pkg.add("BenchmarkTools"; target=:extras)'
```

**2. Manually update [targets]:**
```toml
[extras]
Test = "8dfed614-e22c-5e08-85e1-65c5234f0b40"
BenchmarkTools = "6e4b80f9-dd63-53aa-95a3-0cdb28fa8baf"

[targets]
test = ["Test", "BenchmarkTools"]  # Add BenchmarkTools here
```

**Which to use:** Check what exists. Don't mix both.

## Common Issues

### "Manifest out of date" Warning

**Cause:** Project.toml changed (e.g., after `git pull`)

**Fix:**
```sh
julia --project=. -e 'using Pkg; Pkg.resolve()'
```

### Version Mismatches

**Cause:** Manifest.toml created with different Julia version

**Check versions:**
```sh
${SUPERPOWERS_SKILLS_ROOT}/scripts/julia-env-info
```

Shows your Julia version and each Manifest's Julia version.

**Fix:** Re-resolve manifest or delete it (ask user before deleting).

### Tests Fail with LoadError

**Cause:** Wrong environment activated or dependencies not installed

**Fix:**
1. Check `--project` flag points to correct directory
2. Run `Pkg.instantiate()` to install dependencies
3. For tests, use `Pkg.test()` not direct file execution

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `julia test/runtests.jl` | `julia --project=. test/runtests.jl` |
| `Pkg.test(test_args=["file.jl"])` | `test_args` are command-line arguments (ARGS), NOT file selectors. Use TestEnv to run specific files. |
| Deleting Manifest.toml carelessly | Ask user before deleting |
| Missing `--project` flag | Add `--project=.` or `--project=DIR` |
| Forgetting to resolve after pull | Run `Pkg.resolve()` |

## Environment Types

**Global:** Used without `--project`. Install dev tools here (TestEnv.jl).

**Local:** Activated with `--project`. Package dependencies.

**Stacked:** Local environment can use global packages, but packages can't declare undeclared global deps.
