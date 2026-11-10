# Building

Building MixScrims from source.

---

## Requirements

| | |
|---|---|
| **.NET SDK** | 10.0.x |
| **SwiftlyS2** | Restored automatically from NuGet |
| **Git** | For cloning |

---

## Clone

```bash
git clone https://github.com/shmitzas/MixScrims.git
cd MixScrims
```

---

## Build

```bash
dotnet restore MixScrims/MixScrims.csproj
dotnet publish MixScrims/MixScrims.csproj -c Release
```

This builds the contract first, then writes a ready-to-deploy archive:

```
MixScrims/build/MixScrims-v<version>.zip
```

Install it as in [Installation](Installation#steps).

---

## Layout

```
MixScrims.Contract/      The shared interface other plugins build against
MixScrims/               The plugin
  csgo_configs/          The phase cfg files, packed as cfg/mixscrims/
  resources/
    exports/             MixScrims.Contract.dll, for other plugins to reference
    translations/        en.jsonc, lt.jsonc, pt-BR.jsonc, zh-CN.jsonc
  src/
docs/
  testing-guide.md       The manual test plan
```

---

## Contributing

Repository conventions — the state-machine architecture, versioning and the changelog, and the engineering rules behind the API — live with the code, in [`.github/copilot-instructions.md`](https://github.com/shmitzas/MixScrims/blob/main/.github/copilot-instructions.md). Test a build against [`docs/testing-guide.md`](https://github.com/shmitzas/MixScrims/blob/main/docs/testing-guide.md).
