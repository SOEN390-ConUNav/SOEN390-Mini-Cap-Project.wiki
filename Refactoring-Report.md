# Overview

Most of the refactoring that occurred were based on [Refactoring Guru's catalog of refactoring techniques](https://refactoring.guru/refactoring/catalog). An important note, many of the refactoring solutions suggested were centered around class hierarchy, which is prevalent in languages such as Java, but less relevant in a TypeScript(React Native) heavy stack as it favors composition and functionality. Hence, many of our refactoring activities revolve around functions modifications.

## Sprint 3
| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
|Replace Magic Literal | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/125/changes/BASE..ca461b24a7f530e6d265b3ca4508187711dd00b6#diff-4f0a5720e8582966ee4412853c3607bea88a10dfd47fb2c9fb8beb541452fb7dR25-R45 | Replaced the hardcoded magical value `settings-outline` by introducing an identifier, `testID` |
|Consolidate Conditional Expression | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/125/changes/BASE..accd3ee28cbabd96e2b64172e83dfe0819880ce3#diff-02ee58e1a6461a3e352a111db489c1fb29d817c072805a38f8c1c3b1f082f126R208-R224 | Combine the checks into one single conditional check |
| Substitute Algorithm | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/124/changes/BASE..2696f477a2fa6c5d14c40bf3154da64e56e532a3#diff-2a9d7a8e57cf01b91ce9de2ef9ad10b0772b97a7d66ed65ae9bbb282f6e00f67R55-R57 | The older version does not account for word boundaries, using a `Regular Expression`, this can be done effectively |
|Remove Dead Code / Duplicate | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/124/changes/BASE..2696f477a2fa6c5d14c40bf3154da64e56e532a3#diff-e5f8273e469cc525c93b045a63a6272165e766ea0d533b50b9a99c01315df2d4R26-R27 | Merged two duplicate variables that were doing the same thing |
|Replace Primitive with Object | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/124/changes/BASE..2696f477a2fa6c5d14c40bf3154da64e56e532a3#diff-02ee58e1a6461a3e352a111db489c1fb29d817c072805a38f8c1c3b1f082f126R102-R107 | Redundant primitives that all belong to the same logical entity `EventDetailsPopUp` |
|Replace Primitive with Object | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/104/changes/BASE..9d749f3acc114dfbc28c1158065e43435a033d87#diff-14f6606f46bc7870ed7470d7d5883cfe38b3f5fd81d82846dda59723d3ca30a9R21 | Replace `Map` primitive with a DTO called `ShuttleScheduleResponse` to clearly define the structure and easier to extend in the future |
|Move Field | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/117/changes/BASE..6b528f2c08dd4d92a1e2546628c8a2c30771b3c9#diff-02ee58e1a6461a3e352a111db489c1fb29d817c072805a38f8c1c3b1f082f126R91-R96 | Move the relevant code to its relevant file, thus from `index.ts` to the type files |

## Sprint 4

### Template design pattern refactoring

* To extract duplicated logic from the event popup and building popup into the new popup template class. 
* Dead code from the common styling was removed from the specialized classes and common attributes were pulled up to the template class. 
* Common functions were moved to the template class and a paramterized function was added to make use of render functions for the specialized content rendering.

| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
|Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R1-R151| creation of `PopupTemplate` in mobile/src/components/PopupTemplate.tsx class |
|Pull up field | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-2dde527e23649a2e7a1ffc554a658b3ddfe4a4579a47d359ddae6905fec79910L8| Brought `Burgundy` attribute within the `PoopupTemplate` class and imported it within child class `EditEventDetail`| 
|Pull up field|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L10| Brought `Burgundy` attribute within the `PoopupTemplate` class and imported it within child class `BuildingPopup`|
|Remove dead code | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L147| This part of the code is no longer under the responsibility of `BuildingPopup`, instead it is used within `PopupTemplate`|
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L146-L186| This part of the code is no longer under the responsibility of  `BuildingPopup`, instead it is used within `PopupTemplate` | 
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-30c63d6a4a3cc27e794a7855fb8587daf91636e41cce70b555b52726babac5c5L201-L208| This part of the code is no longer under the responsibility of  `BuildingPopup`, instead it is used within `PopupTemplate` | 
|Remove dead code|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-2dde527e23649a2e7a1ffc554a658b3ddfe4a4579a47d359ddae6905fec79910L99-L158| This part of the code is no longer under the responsibility of  `EventDetailsPopup`, instead it is used within `PopupTemplate` |
|Parametrized function|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R50-R89| Added parameters to give more styling parameters to children of `PopupTemplate` |
|Move function|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/pull/140/changes/d7657acb77917cbc1b164e744b1b145cce59c88e#diff-cb36bef4cfd6bbdafb8dbf4e74547a7067555c8b1c891c44551a79f1d8428a58R25-R48| Gave reusablle functionality to `PopupTemplate` class |

### Singleton design pattern refactoring
                                                                                                                                                                
  To reduce duplicated caching logic and ensure a single source of truth, we introduced a dedicated cacheService singleton that centralizes in-memory and       
  persistent cache operations, then integrated it into SearchPanel, searchHistory, and shuttleScheduleCache.                                                    
| Refactoring type | Commit diff | Comments |
|:-----------|:------------:|:------------:| 
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-3b1f0d2c08568cdb4603fe9d45c925ef85a223ddc686339e45888739b8d3a363R1-R111 | Created singleton's `cacheService` class |
| Encapsulate Variable | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-3b1f0d2c08568cdb4603fe9d45c925ef85a223ddc686339e45888739b8d3a363R9-R10 | To follow the singleton's design pattern, we make sure to privatize the instance of the `cacheService` class (it won't be instantiated) |
| Move Function | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-a50e1840809bfac12137653c52140feae0089a95866b093b8a6d0efcd0fcfb12R24-R37 | Use the `cacheService` singleton in place of inline defined functions for more readability and separation of concern |
| Move Function | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-75aaf971fb6c52696a45a42dd5e3252b94b53eb1364831ac8a5d8f0c4bdfd980R13-R32 | Use the `cacheService` singleton in place of inline defined functions for more readability and separation of concern |
| Replace Temp with Query | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/73d1c6d8e3f249b90586e378bad119b8e31da086#diff-573ab199931fba8a2307e5c9f63c393a06464087e7d6b1789974e29f4c3b7a21R86-R101 | Use the `cacheService` singleton in place of variable holding the cache |                                                                                                                                          

### Other refactors

| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
|Replace parameters with method call|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/b7edd6f9715c434d768880a2d44caba2a4be96ae| Separation of concern from the component `SearchPanel` with the hook functionality |
|Extract logic|https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/fbbd3266406cbefab02d2bcd1bcfbdf23ddcb3e0| Kept unique logic of `NearbyPlaceItems` within unique reusable component |
