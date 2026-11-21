# DotNetRuntimeSDK

Single SDK repository for both managed runtimes the UnrealSharp plugin hosts:

| backend | dotnet/runtime line | payloads | host |
| --- | --- | --- | --- |
| Mono | `v10.0.14` (10.0.x servicing) | Win64/x64, Mac/{x64,arm64}, Linux/x64, Android/arm64, IOS/arm64, IOSSimulator/arm64 | CSMonoRuntime (embedding API) |
| CoreCLR | `v11.0.0-rc.3...` (11 until GA) | Android/arm64, IOS/arm64, IOSSimulator/arm64 | raw `coreclr_initialize` (mobile), hostfxr (desktop) |

`DotNetRuntime.version` is the single source of truth (`MONO_SOURCE_TAG`,
`SOURCE_TAG` = CoreCLR, `BUILD_SUBSET`, TFMs). One line moves a backend to a new
source; CI and the build scripts all read it.

## Consumers

The plugin mounts this repo as `Source/ThirdParty/DotNetRuntimeSDK/` (submodule).
`DotNetRuntimeSDK.Build.cs` resolves the backend per target (layered ini keys
`DotNetRuntime` / `DotNetRuntimeEditor`) and selects include paths, libraries and
staging accordingly. Payloads are git-ignored.

Android crypto has two required parts from the same runtime build:
`libSystem.Security.Cryptography.Native.Android.so` and its helper `.jar`.
The APL stages the JAR as a Java dependency, keeps its JNI classes when shrinking,
and loads the native library with `System.loadLibrary` before managed startup so
the JVM invokes `JNI_OnLoad`. P/Invoke's native loader alone does not initialize
the crypto PAL's JavaVM state; a first SHA/TLS call can then crash natively.
Mono stores the JAR in its `runtime/` payload. CoreCLR's copy script now does the
same; older CoreCLR payloads must be refreshed before Android builds.

## Production

- CI: `.github/workflows/build-all.yml` - 10 concurrent legs (mono 7 + coreclr 3),
  independently dispatchable per leg; artifacts upload `Mono/<Platform>/<arch>/` and
  `CoreCLR/<Platform>/<arch>/`. `package-release.yml` zips them into a GitHub Release.
- Local: `BuildMonoSDK.sh <dotnet-runtime-src> <platform> [Debug|Release] [arch]`,
  `BuildCoreClrSDK.sh <dotnet-runtime-src> <platform> [Debug|Release] [arch]`.
- Fetch: `FetchRuntimeSDK.sh --tag <release-tag> <platform>` (CoreCLR payloads; mono
  assets follow the same release once package-release runs for them).

## Provenance

Every payload dir carries `VERSION.txt` stamped by the copy script:
source repo, branch, commit, platform, `Runtime: <version> (<tfm>)`, build type and
subsets. `DotNetRuntimeSDK.Build.cs` verifies the CoreCLR payload major against the
version file at build time.
