# Introduction

8VIM now has an (almost) automated testing/releasing process.

```mermaid
graph TD
   
    PR -- If there is code changes --> checks[Running checks]
    subgraph id["#nbsp;"]
    checks -. Non blocking check .-> CodeQL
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
        apk[Create APK for 7 days]
    end    

    codecov -- Update PR with a coverage comment --> PR
    apk  -. Update PR comments with the APK link .-> PR

    end
```