| API | Functionality | Crashing | Issues |
|-----|---------------|----------|--------|
| Account authentication | :warning: Partial | :heavy_check_mark: No | Major regressions in 0.2.7.17455, fixed in [4713797edc](https://github.com/microg/GmsCore/commit/4713797edc21e3f3b2a26194056f63b307e67ef6) (0.2.8.17785) |
| Analytics | ✝️ Not intended | :heavy_check_mark: No | | 
| Auto | :x: None | :heavy_check_mark: No | It may works if the official Android Auto apk is installed as privileged application |
| Cast | :warning: Partial | :warning: Maybe | Minor issues |
| Drive | :heavy_check_mark: Full | :warning: Maybe | |
| Exposure notifications | :heavy_check_mark: Full | :heavy_check_mark:  No | [🦠 Exposure Notifications](https://github.com/microg/GmsCore/labels/%F0%9F%A6%A0%20Exposure%20Notifications) |
| Face detection | :warning: Partial | :heavy_check_mark: No | |
| FIDO2/U2F | :white_check_mark: Mostly | :heavy_check_mark: No | [#849](https://github.com/microg/GmsCore/issues/849), currently FIDO/FIDO2 security keys can be connected only via USB or NFC |
| Firebase analytics | ✝️ Not intended | :warning: Maybe | |
| Firebase auth | :warning: Partial | :heavy_check_mark: No | [#1198](https://github.com/microg/GmsCore/issues/1198),[#1281](https://github.com/microg/GmsCore/issues/1281) **Supported methods**: Anonymous login, Email/Password login, Phone login, Custom-Token login **Not supported methods**: GoogleSignIn, FirebaseUI |
| Firebase cloud messaging | :heavy_check_mark: Full | :heavy_check_mark: No | |
| Fitness | :x: None | :heavy_check_mark: No | [#2600](https://github.com/microg/GmsCore/pull/2600) [#2760](https://github.com/microg/GmsCore/pull/2760) |
| [Fonts](https://developer.android.com/guide/topics/ui/look-and-feel/downloadable-fonts#via-android-studio) | :x: None | :heavy_check_mark: No | [#797](https://github.com/microg/GmsCore/issues/797), Not implemented |
| Fused locations | :heavy_check_mark: Full | :heavy_check_mark: No | |
| Games | :warning: Partial | :warning: Maybe | [#163](https://github.com/microg/GmsCore/issues/163) |
| Geofencing | :x: None | :warning: Maybe | |
| [In-app updates](https://developer.android.com/guide/playcore/in-app-updates) | :x: None | :heavy_check_mark: No | [#2759](https://github.com/microg/GmsCore/issues/2759) | |
| Maps API version 1 | :heavy_check_mark:  Full | :heavy_check_mark:  No | |
| Maps API version 2 (Mapbox) | :white_check_mark: Mostly | :heavy_check_mark: No | Minor glitches |
| Maps API version 2 (Vtm) | :warning:  Partially | :warning: Probably | Many unimplemented APIs. **Use Mapbox build**! |
| Mobile ads | ✝️ Not intended | :heavy_check_mark: No | | 
| Nearby | :x: None | :warning: Maybe | |
| Play asset delivery | :white_check_mark: Mostly | :heavy_check_mark: No | |
| Play Integrity / SafetyNet | :white_check_mark: Mostly | :heavy_check_mark: No | |
| SMS retriever | :white_check_mark: Mostly | :heavy_check_mark: No | |
| Split install service | :warning: Partial | :warning: Maybe | |
| Vision | :warning: Partial | :warning: Maybe | Only Barcode scanning. [#395](https://github.com/microg/GmsCore/issues/395), [#670](https://github.com/microg/GmsCore/issues/670) |
| Wearable | :x: None | :warning: Maybe | [#4](https://github.com/microg/GmsCore/issues/4), Missing most APIs |
