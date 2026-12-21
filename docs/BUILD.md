# Building FNaF 3 Redone

The app uses a Wine and Box64 runtime based on [Winlator](https://github.com/brunodev85/winlator-app). Run this command from the repository root.

```
./gradlew :app:assemblePrivatePreview
```

The `privatePreview` build type is non-debuggable and signed with the local debug key. Updates must be signed with the same key as the installed copy.

The display bridge, the `d3d9.dll` the app installs next to the game, is built from [display-bridge](../display-bridge).

[Source and licences](../RELEASE-NOTES.md#source-and-licences)
