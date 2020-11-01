This page lists some of the work that would need to be done to port ez to other platforms.

== Low Level ==

Low level OS specific functionality is found in _Foundation_ and _Core_.

Platforms specific code paths are always guarded with

```cpp
#if EZ_ENABLED(EZ_PLATFORM_XYZ)
```

Available platform defines are
* `EZ_PLATFORM_WINDOWS`
* `EZ_PLATFORM_WINDOWS_UWP`
* `EZ_PLATFORM_WINDOWS_DESKTOP`
* `EZ_PLATFORM_LINUX`
* `EZ_PLATFORM_OSX`
* `EZ_PLATFORM_IOS`
* `EZ_PLATFORM_ANDROID`

All code paths are implemented for Windows Desktop. Many code paths are not implemented for other platforms. Many such implementations should be straight forward, so starting here to fill the gaps would be a great contribution.

There are unit tests for nearly all these features, which are simply deactivated for most platforms. Look for a test (in the _FoundationTest_ project) and enable it, to get a test case.

