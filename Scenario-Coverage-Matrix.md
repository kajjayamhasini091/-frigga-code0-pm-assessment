# Scenario Coverage Matrix — Code0 QA Assessment

| Scenario Area (Assessment Requirement) | Covered Test Case IDs | Total Cases | Pass | Fail | Blocked | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Installation & Onboarding | TC001, TC002, TC003, TC004, TC005 | 5 | 5 | 0 | 0 | All 5 installation/config checks Passed |
| Repository Understanding | TC006, TC007, TC008, TC009, TC010 | 5 | 4 | 1 | 0 | TC007 Fail (Git Tree search bar persists on Graph tab) |
| File & Function Investigation | TC011, TC013, TC014 | 3 | 3 | 0 | 0 | All 3 file/function & slash command tests Passed |
| Cross-File & Module Investigation | TC012, TC015 | 2 | 2 | 0 | 0 | TC012 & TC015 Passed |
| Dependency & Relationship Investigation | TC016, TC017, TC018, TC019 | 4 | 4 | 0 | 0 | All 4 dependency tests Passed (noted req.query omission in TC017) |
| Repeated & Follow-Up Questions / Consistency | TC015, TC020, TC021, TC022 | 4 | 3 | 1 | 0 | TC015, TC020, TC021 Passed; TC022 Failed (BUG-002) |
| Error Handling & Recovery / Usability | TC023, TC024, TC025 | 3 | 3 | 0 | 0 | All 3 error handling & session recovery tests Passed |
| **Total Unique Test Cases** | **TC001–TC025** | **25** | **23** | **2** | **0** | 25/25 executed (23 Pass, 2 Fail, 0 Pending) |
