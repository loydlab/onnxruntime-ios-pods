# onnxruntime-ios-pods

CocoaPods archives for ONNX Runtime on iOS, rebuilt from official Microsoft sources
because `download.onnxruntime.ai` (the only source in the trunk podspecs) stopped serving
files in November 2026.

## 1.28.0

| Archive | SHA-256 | Built from |
|---|---|---|
| `pod-archive-onnxruntime-c-1.28.0.zip` | `8bbb37fc534f4555831ff07a6168e0df0a5eee517b6229b1e3e82362f8e51d96` | `runtimes/ios/native/onnxruntime.xcframework.zip` and `LICENSE` from NuGet `Microsoft.ML.OnnxRuntime` 1.28.0 (package SHA-512 `2X2D0DH6dEzWfath6I3uzItsPBGxqYlRsPz3OFK7S9Tfk10McWdKGegNjT8KmOAtkSno3yTF9eo43mDvn9salw==`, matches the nuget.org catalog). `Headers/` is copied from the framework's own headers. |
| `pod-archive-onnxruntime-objc-1.28.0.zip` | `a05ef7c22e99ff5801ed61fa4b56f08b211d21d61adba8125a39ca0d9aeca21c` | `objectivec/` files listed in the trunk `onnxruntime-objc` 1.28.0 podspec and `LICENSE`, from the `v1.28.0` tag of microsoft/onnxruntime. |

## 1.22.0

| Archive | SHA-256 | Built from |
|---|---|---|
| `pod-archive-onnxruntime-c-1.22.0.zip` | `c77d53209b1e83317bdb7db7b89b2dcdbab4095a9602d6af6896b2118ead1794` | The original `download.onnxruntime.ai` pod archive contents, repacked from a CocoaPods cache populated before the host went down (podspec checksum `7f778680e961…` in Podfile.lock). |
| `pod-archive-onnxruntime-objc-1.22.0.zip` | `dfee8bf4f424c90537e178af301c35eb57711046ef0082dbc6d023223179c09c` | Same, original archive contents (podspec checksum `83d28b87525b…`). Sources match the `v1.22.0` tag of microsoft/onnxruntime. |

Note: the NuGet 1.22.0 iOS binary is a separate Microsoft build and is not byte-identical to the pod
binary (the pod build carries 25 extra KleidiAI int4 matmul kernel symbols; the public ORT API is the same).
That is why 1.22.0 uses the original pod contents. No original 1.28.0 pod archive was recoverable,
so 1.28.0 is built from NuGet.

Layout matches the original archives: `onnxruntime.xcframework/`, `Headers/`, `LICENSE` for the C pod;
`objectivec/`, `LICENSE` for the Objective-C pod. The iOS slices are static libraries (iOS 15.1+).
The NuGet xcframework ships Mac Catalyst instead of macOS slices, so these archives are for iOS only.

ONNX Runtime is MIT licensed by Microsoft; see `LICENSE` inside each archive.
