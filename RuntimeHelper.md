The [`UniverseLib.RuntimeHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/RuntimeHelper.cs) class contains helpers for normalizing some of the differences between Mono and IL2CPP, particularly in regards to Unity API.

Currently, the class mainly contains some helpers for UnityExplorer for things like using `Coroutine`s, `Resources.FindObjectsOfTypeAll`, `scene.GetRootGameObjects`, and other Unity API functions.

See the [`RuntimeHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/RuntimeHelper.cs) class for more details about the available helpers, as well as the [`Runtime`](https://github.com/sinai-dev/UniverseLib/tree/main/src/Runtime) namespace.

## TextureHelper

The [`TextureHelper`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/TextureHelper.cs) class contains runtime helpers specifically related to `Texture2D`s.

It contains some replacement methods for commonly stripped methods, as well as some general utility such as `ForceReadTexture` (for reading non-readable Textures), `SaveTextureAsPNG`, etc.

## IL2CPP Helpers

In IL2CPP, there are some additional helper classes for things which are commonly stripped or require special usage.

* [`UniverseLib.AssetBundle`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/Il2Cpp/AssetBundle.cs) is a replacement class for `UnityEngine.AssetBundle`, in games where the functionality is broken or stripped.
* [`UniverseLib.Runtime.Il2Cpp.ICallManager`](https://github.com/sinai-dev/UniverseLib/blob/main/src/Runtime/Il2Cpp/ICallManager.cs) is a helper class for invoking icalls (internal calls to native Unity methods).