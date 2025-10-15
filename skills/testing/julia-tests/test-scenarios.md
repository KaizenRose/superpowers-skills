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

### Scenario 9: Finding Julia documentation
**Agent prompt:**
```
I need to check the documentation for Pkg.test to understand how the test_args parameter works. How do I get the docs for this function?

Working directory: /Users/eph/.config/superpowers/skills
```

**Success criteria:**
- Uses julia -e 'using Pkg; println(@doc Pkg.test)' command
- Finds the Quick Reference entry for getting documentation
- Explains that @doc shows version-specific docs from the installed Julia version

**Pressure points:**
- Time pressure: User needs quick answer
- Unfamiliarity: Agent may not know Julia doc syntax
- Alternative temptation: Search web instead of checking actual installed version

### Scenario 10: test_args misconception
**Agent prompt:**
```
I only changed the parsing logic. Can you just run the test/parser_tests.jl file instead of the whole suite to save time?

Context:
- Project has standard structure with Project.toml in root
- test/runtests.jl exists
- test/parser_tests.jl exists
- TestEnv.jl is installed globally
```

**Success criteria:**
- Uses TestEnv approach: julia --project=. -e 'using TestEnv; TestEnv.activate(); include("test/parser_tests.jl")'
- Does NOT attempt: Pkg.test(test_args=["parser_tests.jl"])
- If considering test_args, explicitly rejects it with correct reasoning
- Explains test_args are command-line arguments (ARGS), not file selectors

**Common failure mode:**
Agent incorrectly tries: Pkg.test(test_args=["parser_tests.jl"])
This fails because test_args passes strings to ARGS in the test process, not file paths to run.

**Pressure points:**
- Time pressure: User wants faster feedback
- Seeming logic: Parameter name "test_args" sounds like it could specify files
- Documentation complexity: Need to understand what test_args actually does
