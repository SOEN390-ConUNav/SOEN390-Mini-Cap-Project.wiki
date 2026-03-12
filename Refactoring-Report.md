# Overview

Most of the refactoring that occurred were based on [Refactoring Guru's catalog of refactoring techniques](https://refactoring.guru/refactoring/catalog). An important note, many of the refactoring solutions suggested were centered around class hierarchy, which is prevalent in languages such as Java, but less relevant in a TypeScript(React Native) heavy stack as it favors composition and functionality. Hence, many of our refactoring activities revolve around functions modifications.

## Sprint 3


## Sprint 4

### Template design pattern refactoring

* To extract duplicated logic from the event popup and building popup into the new popup template class. 
* Dead code from the common styling was removed from the specialized classes and common attributes were pulled up to the template class. 
* Common functions were moved to the template class and a paramterized function was added to make use of render functions for the specialized content rendering.

| Refactoring type | Commit |
|:-----------|:------------:|
|Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R1-R151|
|Pull up field | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-2dde527e23649a2e7a1ffc554a658b3ddfe4a4579a47d359ddae6905fec79910L8|
|Pull up field|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L10|
|Remove dead code | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L147|
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L146-L186|
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L201-L208|
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-2dde527e23649a2e7a1ffc554a658b3ddfe4a4579a47d359ddae6905fec79910L99-L158|
|Parametrized function|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R50-R89|
|Move function|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R25-R48|

### Singleton design pattern refactoring
                                                                                                                                                                
  To reduce duplicated caching logic and ensure a single source of truth, we introduced a dedicated cacheService singleton that centralizes in-memory and       
  persistent cache operations, then integrated it into SearchPanel, searchHistory, and shuttleScheduleCache.                                                    
| Refactoring type | Commit diff |
|:-----------|:------------:|
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-3b1f0d2c08568cdb4603fe9d45c925ef85a223ddc686339e45888739b8d3a363R1-R111 |
| Encapsulate Variable | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-3b1f0d2c08568cdb4603fe9d45c925ef85a223ddc686339e45888739b8d3a363R9-R10 |
| Move Function | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-a50e1840809bfac12137653c52140feae0089a95866b093b8a6d0efcd0fcfb12R24-R37 |
| Move Function | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-75aaf971fb6c52696a45a42dd5e3252b94b53eb1364831ac8a5d8f0c4bdfd980R13-R32 |
| Replace Temp with Query | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-573ab199931fba8a2307e5c9f63c393a06464087e7d6b1789974e29f4c3b7a21R86-R101 |                                                                                                                                           

### Other refactors

| Refactoring type | Commit |
|:-----------|:------------:|
|Replace parameters with method call|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/b7edd6f9715c434d768880a2d44caba2a4be96ae
|Extract logic|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/fbbd3266406cbefab02d2bcd1bcfbdf23ddcb3e0|
