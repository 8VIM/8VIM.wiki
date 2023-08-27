# Introduction

8VIM now has an (almost) automated testing/releasing process.

```mermaid
flowchart TD
   PR -- If there is code changes --> checks[Running checks]
   checks -. Non-blocking check .-> CodeQL
   checks -- If there is a change in a layout/schema --> layout[Layout validation]
   checks -- If there is a code change --> tests[Lint/unit tests/coverage]
   tests --> codecov[Upload the coverage] -. Update PR with a coverage comment .-> PR
   layout -- Runned without failure --> build{Build debug app}
   codecov -- Runned without failure --> build
   build --> artefact[Debug APK artifact for 7 days]
   artefact -. Update PR comments with the APK link .-> PR
```