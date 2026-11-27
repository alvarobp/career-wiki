# Quality Assurance

Created By: Álvaro Bautista Pino
Last Edited: December 10, 2023 1:19 AM

[How to do QA ✅](https://refactoring.fm/p/how-to-do-qa)

**Idea watching the video from 👆🏻**

When starting a product/company, before market fit, invest on white-box testing (unit and integration tests) do black-box testing (end2end critial paths/regression tests) manually by maintaining the list of critical paths to test on a spreadsheet or similar. Once passed market-fit and/or the impact of a bug on a critical path is crucial then automate black-box tests. QA Journey [https://refactoring.fm/i/139225587/qa-journey](https://refactoring.fm/i/139225587/qa-journey)

[Goodhart's Law](https://lawsofsoftwareengineering.com/laws/goodharts-law/)

When a measure becomes a target, it ceases to be a good measure. Make code coverage percentage the target and developers write trivial unit tests that assert nothing meaningful while the integration tests that matter get skipped. Measure a QA team by test cases executed and they run lots of easy tests, hit the number, and miss the critical bugs. Use these metrics as indicators, combine several of them, and judge them in context rather than chasing any single one.