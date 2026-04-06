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

## Sprint 5

| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/017d0e72c0209d5eaee7254428c0b5df3f7adfa9#diff-63da822c0c93f9e5e8231991fcfe0e596d1156cf869d329159735fc6d51888c3R23 | Extracted `SettingsScreenScaffold` into `mobile/src/components/settings/SettingsScreenScaffold.tsx` to centralize the shared settings screen shell used by screens like `mobile/src/app/settings/about.tsx` and `mobile/src/app/settings/accessibility.tsx`. |
| Move Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/017d0e72c0209d5eaee7254428c0b5df3f7adfa9#diff-63da822c0c93f9e5e8231991fcfe0e596d1156cf869d329159735fc6d51888c3R17 | Moved the back-navigation row and scroll container composition out of individual settings screens (for example, `mobile/src/app/settings/about.tsx`, `mobile/src/app/settings/terms.tsx`) into `SettingsScreenScaffold`. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/017d0e72c0209d5eaee7254428c0b5df3f7adfa9#diff-1d915fb2a2ea4a6c1652823d7b273643a471a0d7ec44714227c9ceb6e6958d70R133 | Extracted `useAccessibleTypography` in `mobile/src/hooks/useAccessibilitySettings.ts` to centralize font scaling and weight logic consumed by `mobile/src/app/settings/accessibility.tsx`. |
| Extract Variable | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/017d0e72c0209d5eaee7254428c0b5df3f7adfa9 | Replaced the inline font size option list in `mobile/src/app/settings/accessibility.tsx` with shared `FONT_SIZE_OPTIONS` from `mobile/src/hooks/useAccessibilitySettings.ts`. |
| Extract Variable | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/017d0e72c0209d5eaee7254428c0b5df3f7adfa9#diff-1d915fb2a2ea4a6c1652823d7b273643a471a0d7ec44714227c9ceb6e6958d70R134 | Replaced the inline font weight option list in `mobile/src/app/settings/accessibility.tsx` with shared `FONT_WEIGHT_OPTIONS` from `mobile/src/hooks/useAccessibilitySettings.ts`. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/4c7ba0be99816899f414603b80f4f0afd6d4f36e#diff-abf75589b93f40ab8bc66e37e6fb5df704546b612c5d4a0511acf699973d3ff7R337 | Extracted `getPreferredStartFloor` in `mobile/src/utils/eventIndoorNavigation.ts` to isolate entrance-floor selection logic. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/4c7ba0be99816899f414603b80f4f0afd6d4f36e#diff-abf75589b93f40ab8bc66e37e6fb5df704546b612c5d4a0511acf699973d3ff7R349 | Extracted `resolveStartRoomForFloor` in `mobile/src/utils/eventIndoorNavigation.ts` to centralize start-room resolution per floor. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/b54306a2cf08f6fe9b8755d4b4b49f4e6f9d6563#diff-89fa26ea496a742ed0aac055f28d571b4f88561f2c8c0ccad3e3e2dd0e57a877R861 | Extracted `splitRoomsAndPois` in `mobile/src/app/indoor-navigation.tsx` to build separate room and POI marker datasets. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/b54306a2cf08f6fe9b8755d4b4b49f4e6f9d6563#diff-b73d6e3b3524941803596fa38080afec00da69a332501507c825daac7925b5caR18 | Extracted `inferPoiType` in `mobile/src/utils/floorPlanPoiUtils.ts` to encapsulate POI type inference from room IDs. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/b54306a2cf08f6fe9b8755d4b4b49f4e6f9d6563#diff-b73d6e3b3524941803596fa38080afec00da69a332501507c825daac7925b5caR32 | Extracted `getDisplayNameFromRoomId` in `mobile/src/utils/floorPlanPoiUtils.ts` to encapsulate room label formatting for markers. |

## Sprint 6

### Remove Dead Code from NavigationInfoTop and NavigationInfoTopExt Components

| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
| Remove Dead Code | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/681873845b0d76e752b6788de4d0715e8533dd75#diff-9e61e15ba30b1d7fd5140c189b9dbd680e384f62R10 | Removed unused `NavigationInfoTop` from `mobile/src/components/navigation-info/NavigationInfoTop.tsx`. |
| Remove Dead Code | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/cd41174396606c02d31323005fde07791baf1c33#diff-a60c817190bcaa9f7c26052013f9ac7438175da2R12 | Removed unused `NavigationInfoTopExt` from `mobile/src/components/navigation-info/NavigationInfoTopExt.tsx`. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/2b9d994036530ece789a9a8ec0d42544901d8fa7#diff-4d39142e39ecd408e660614ea21f84770b9c105eR14 | Extracted `ModalHeader` into `mobile/src/components/ModalHeader.tsx` to centralize modal header layout (title + close action). |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/97b114d36e2aaa33bd422627e1b3e7d4ab68e02c#diff-8185f5391900e05ef8dd034bff2e85fa0fd2e865R199 | Reused `ModalHeader` in `mobile/src/components/SearchPanel.tsx` for the main Search modal header to replace inline header markup. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/97b114d36e2aaa33bd422627e1b3e7d4ab68e02c#diff-8185f5391900e05ef8dd034bff2e85fa0fd2e865R361 | Reused `ModalHeader` in `mobile/src/components/SearchPanel.tsx` for the distance filter modal header to avoid duplicated layout. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/d3130eddb52a4e72596de3b24b2c1981f65fb2fa#diff-2332ff0eedcc057b5f383c7838e902b88392aeaeR16 | Extracted `PoiDetailsContent` into `mobile/src/components/PoiDetailsContent.tsx` to isolate POI detail rendering. |
| Extract Method | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/13eb0f721afa12093050b2dcbca1d3b8f79fd99b#diff-54e41839cbddd831e1d163b370e1a7daea4efd44R41 | Extracted `resolveCoordinates` in `mobile/src/components/SearchPanel.tsx` to centralize coordinate selection logic. |
| Replace Magic Number with Symbolic Constant | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/038c7f89d65c0ffda815c7f7c1efe051a58cb9d4#diff-f364e656d8f7b393f37dcf4f6c441e4cb9f214faR1 | Replaced inline place type literals with `PLACE_TYPES` in `mobile/src/constants/placeTypes.ts`. |

### Composite design pattern refactoring (Settings module)

To reduce duplicated UI logic across settings screens, we introduced a composite-style settings component library under `mobile/src/components/settings/`, then replaced repeated row/card markup in settings screens with these reusable building blocks.

| Refactoring type | Commit | Comments |
|:-----------|:------------:|:------------:|
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-5ff51ed64ef3d2be81d89369639ba64e049b8052R16 | Extracted `SettingsCard` into `mobile/src/components/settings/SettingsCard.tsx` to standardize card layout used across settings pages. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-ab38a4b3e9106292be9e404bb4d46f9415d9f3beR29 | Extracted `SettingsSwitchRow` into `mobile/src/components/settings/SettingsSwitchRow.tsx` to reuse switch rows in screens like `mobile/src/app/settings/notifications.tsx` and `mobile/src/app/settings/navigation.tsx`. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-3475622c21d86e90e98e823dd9ff5d14aa44adc8R11 | Extracted `SettingsSectionLabel` into `mobile/src/components/settings/SettingsSectionLabel.tsx` to reuse section headers across settings screens. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-b9f0cc0bed885af2d4bfcbb57de1d7c5cfcb46c0R19 | Extracted `SettingsRowHeader` into `mobile/src/components/settings/SettingsRowHeader.tsx` to standardize heading rows within settings cards. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-7d16fcd76dc2f7edd3f94df9b2a7a311f8a25a71R24 | Extracted `SettingsLinkRow` into `mobile/src/components/settings/SettingsLinkRow.tsx` for consistent link-row behavior and styling. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-f60a182e4ca9cc08b9a127da0b36bfcaa1529bbcR51 | Extracted legal text building blocks into `mobile/src/components/settings/SettingsLegalText.tsx` to reuse paragraph/bullet/title styles. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-677d158ed3018e9f4ac5a18789f50fd87df5bd03R19 | Extracted `SettingsStepCard` into `mobile/src/components/settings/SettingsStepCard.tsx` to reuse multi-step instruction cards. |
| Extract Class | https://github.com/SOEN390-ConUNav/SOEN390-Mini-Cap-Project/commit/db657e417ebf52c57f59991369ecccd9a8d2a607#diff-33dc5703322da70cfe4acf5a6d8fb7907d56545bR12 | Extracted `SettingsIconCircle` into `mobile/src/components/settings/SettingsIconCircle.tsx` to reuse icon badge styling in settings cards. |



