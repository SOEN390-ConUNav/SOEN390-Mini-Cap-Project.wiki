## Release 1
<img width="85%" height="auto" alt="image" src="https://github.com/user-attachments/assets/9c6805c7-41b2-4a95-b529-b4b5f9ccd808" />

size, duplication, documentation, complexity, technical debt, security , and 
### Metrics
The project was around 3.9 thousand lines of code, with 0 security issues and 0% duplication. The test coverage is at 50.3%.
Maintainability and reliability are the places where we have the most issues. for Maintainability we have around a day of technical debt and 75 code smells. for Reliability we have C of overall Rating the main issues could be summarized as losing precision for floats, and springboot annotations and field injections,
Cyclomatic complexity is at 403 and cognitive complexity is at 220. we have around 1.8% of comments


## Release 2
### Sprint 3
<img width="85%" height="auto" alt="image" src="https://github.com/user-attachments/assets/5f704200-588d-4334-b81a-f345e2ebd9ac" />

### Metrics
The project has reached 9.2 thousand lines of code, with 0 security issues, with this increase in lines of code we only have 0.2% duplication. The test coverage has risen to 84.6%.
Maintainability and reliability are the places where we have the most issues. for Maintainability we have around a day of technical debt and 75 code smells. Reliability is still at a C of overall Rating with 3 bugs, as for maintainability debt has risen to 0.4%, around 2 days and 139 code smells. This will need to be taken care of before the next release.
Cyclomatic complexity is at 1251 and cognitive complexity is at 774. we have around 1.8% of comments. 
Overall, test coverage has increased steadily to a higher standard, however debt is also increasing and needs to be taken care of.

### Sprint 4
<img width="90%" height="auto" alt="image" src="https://github.com/user-attachments/assets/4bd62ed5-e170-4cc6-927d-91872c68a295" />

### Metrics
- **Lines of Code:** ~13,000 (≈ +4,000 since last sprint)
- **Security Issues:** 0 - maintaining a high security standard
- **Duplication:** 0.2% - very low, nothing concerning
- **Test Coverage:** 88.1% - about a **4% increase** from the previous sprint
- **Maintainability:** Rating **A** - technical debt reduced from **24h → <3h**, only **27 code smells** remaining
- **Reliability:** **0 bugs**, rating improved from **C → A**
- **Cognitive Complexity:** 1185
- **Cyclomatic Complexity:** 1918

Overall, we addressed a significant amount of technical debt this sprint. The improvement in metrics is notable given that the codebase also increased substantially in size. The rise in complexity metrics is expected as the project grows, and pull requests are now held to stricter quality standards before approval.
Some of the issues were adressed in these commits:
| Commits |
|:-----------|
| https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/158/changes/6d177497546e79ebeb1dd8b34c74feb35c67c613|
|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/158/changes/eb8e9a211601770a71713bbd12dac1e419e000cc |
|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/158/changes/a87687cc57d5970102fdd809592f9772df698a87 |
|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/158/changes/47d5822e9944c4f8c27127d7df25d7d6edd5d956 |
|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/157/changes/7a7c920c5fa8d7fc077186b54a1e7cb11b79c2d0 |

## Release 3
### Sprint 5
<img width="90%" height="auto" alt="image" src="https://github.com/user-attachments/assets/b807679a-e531-4699-aa4e-91aefb846183" />

### Metrics
- **Lines of Code:** ~17,000 (≈ +4,000 since last sprint)
- **Security Issues:** 0 - maintaining a high security standard
- **Duplication:** 0.7% - slight increase from last sprint, expected with the addition of more features.
- **Test Coverage:** 89.1% - about a **1% increase** from the previous sprint
- **Maintainability:** Rating **A** - fixed all the open issues
- **Reliability:** Rating **A**
- **Cognitive Complexity:** 1433
- **Cyclomatic Complexity:** 2406

The maintainability issues were mostly addressed in this [PR](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201)

| Commits |
|:-----------|
|[Rename Field](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/2ac8526d2afacfdb4e0230a8ae1f52855f745ca6)|
|[Replace generic with specific exception](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/450736691106c545d9ae28bec2b2dc5b1b0a56e5)|
|[Extract method](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/6944dcff728da9e7c3b664f4bd0567bf102809cb)|
|[Extract method for tab icon rendering](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/c268daa3843f70645a13ee9298963917581c27a6)|
|[Replace primitive type with type code](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/75d029dbe709d6a04389c8364ccd04f9d59acb74)|
|[Extract error message helper](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/f1087a67847c5e0f5338294cd20890760cc7113c)|
|[dead code removal](https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/201/changes/13609b09600ec8f223e12bd6d274e104e15c9b24)|

### Sprint 6
<img width="90%" height="auto" alt="image" src="https://github.com/user-attachments/assets/e2bca785-129d-473c-8c65-2b5145dfb7fa" />

### Metrics
- **Lines of Code:** ~19,000 (≈ +2,000 since last sprint)
- **Security Issues:** 0 - maintaining a high security standard
- **Duplication:** 0.3% - decrease from previous sprint as we added more code without adding new duplication
- **Test Coverage:** 88.8% - very slight decrease from sprint 5, still great standard.
- **Maintainability:** Rating **A** - no new issues were introduced.
- **Reliability:** Rating **A**
- **Cognitive Complexity:** 1613
- **Cyclomatic Complexity:** 2707

No issues were resolved in this sprint. The remaining issues were taken care of in sprint 5, and there were no new issues introduced in sprint 6.
