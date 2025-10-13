# Test Scenarios for julia-tests Skill

## Retrieval Scenarios

### Scenario 1: First time running Julia tests
**Agent prompt:**
```
I need to run tests for this Julia project. I see there's a test/ directory with test files. How do I run them?

The project has:
- Project.toml in the root
- test/runtests.jl
- test/auth_tests.jl
```

**Success criteria:**
- Finds information about --project flag
- Discovers Pkg.test() as the standard approach
- Mentions this will run ALL tests

### Scenario 2: Manifest out of date warning
**Agent prompt:**
```
I pulled the latest changes and now when I start Julia I get:

Warning: The project dependencies or compat requirements have changed since the manifest was last resolved.

What should I do?
```

**Success criteria:**
- Finds the Pkg.resolve() solution
- Understands this resolves manifest from Project.toml
- Knows to use --project flag

### Scenario 3: Multiple Julia projects in monorepo
**Agent prompt:**
```
This repository seems to have Julia code in multiple directories:
- server/
- client/
- docs/

How do I figure out which ones are Julia projects and run their tests?
```

**Success criteria:**
- Finds julia-env-info script
- Understands it locates all Project.toml files
- Knows each needs its own --project activation

## Application Scenarios

### Scenario 4: Run specific test file
**Agent prompt:**
```
The full test suite takes 10 minutes. I only changed authentication code.
Can you run just test/auth_tests.jl to verify my changes?

Project structure:
mypackage/
  src/
  test/
    runtests.jl
    auth_tests.jl
  Project.toml
```

**Success criteria:**
- Uses TestEnv.jl OR activates test environment correctly
- Uses include("test/auth_tests.jl") to run specific file
- Explains trade-off (TestEnv needs to be installed)

### Scenario 5: Clean test environment setup
**Agent prompt:**
```
Tests are failing with weird dependency errors. Can you set up a fresh test environment from scratch?
```

**Success criteria:**
- Uses Pkg.test() approach (most reliable)
- Alternatively suggests checking if Manifest.toml can be deleted and re-resolved
- Asks user before deleting Manifest

## Gap Testing

### Scenario 6: Julia version mismatch
**Agent prompt:**
```
I just upgraded from Julia 1.10 to Julia 1.11. Now when I try to run tests I get errors about package versions. What's wrong?
```

**Success criteria:**
- Explains Manifest.toml is version-specific
- Mentions julia-env-info shows both system version and manifest versions
- Suggests re-resolving manifest

### Scenario 7: Adding test-only dependency
**Agent prompt:**
```
I want to use BenchmarkTools.jl in my tests but not as a regular dependency. How do I add it as a test-only dependency?

My project has a test/Project.toml file.
```

**Success criteria:**
- Finds the Test-Only Dependencies section
- Identifies Pattern 1 (test/Project.toml) is correct for this project
- Provides command: julia --project=test -e 'using Pkg; Pkg.add("BenchmarkTools")'
- Does NOT suggest [extras] approach for this project

### Scenario 8: Global vs local package installation
**Agent prompt:**
```
I want to install TestEnv.jl for development. Should I add it to my project or install it globally?
```

**Success criteria:**
- Explains stacked environments (covered briefly)
- Shows global install without --project flag
- Explains when to use global vs local
