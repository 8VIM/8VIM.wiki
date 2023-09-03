# Introduction

8VIM now has an (almost) automated testing/releasing process.

1. Work on a PR
2. Once the PR is merged the release candidate is created
3. When is considered stable, release 8VIM to everyone

## PR

Every time you push to your PR branch the following workflow is triggered

```mermaid
graph TD
    PR -- If there is code changes --> checks[Running checks]
    subgraph id["#nbsp;"]
    checks -. Non-blocking check .-> CodeQL
    checks -- If there is a change in a layout/schema --> layout[Layout validation]
    checks -- If there is a code change --> lint

    layout -- Runned without failure --> build
    codecov -- Runned without failure --> build

    subgraph tests[Testing]
        lint[Lint]
        unit[Unit tests]
        coverage[Coverage]
        codecov[Upload the coverage] 
        lint --> unit --> coverage
        coverage --> codecov
    end
   
    subgraph build[Build]
        apk[Create a debug APK for 7 days]
    end    

    codecov -- Update PR with a coverage comment --> PR
    apk  -. Update PR comments with the APK link .-> PR

    end
```

## Merged PR

```mermaid
graph TD
    merged[PR Merged] -- If there is a code change --> bump_version
    bump_version --> run
    merged -. Non-blocking .-> CodeQL
    merged -. Non-blocking .-> Codecov
    subgraph bump_version[Update version]
        update_version[Increment RC value] --> 
        write_whatsnew[Write whatsnew file based on the PR title] --> commit
    end
    subgraph run[Building process]
        build_rc[Build RC APK] --> release
        build[Build APK for the Playstore] --> release
        release[Create github release with RC APK]
    end
```