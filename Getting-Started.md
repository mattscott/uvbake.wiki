# Getting Started

## Requirements

- .NET 8 SDK (`global.json` rolls forward to newer SDKs)
- Windows, Linux or macOS. CI runs on Windows and Linux.

## Build and test

```sh
git clone https://github.com/mattscott/uvbake.git
cd uvbake
dotnet build
dotnet test
```

## Install the CLI as a .NET tool

UVBake is not on NuGet yet, so install it from a local build:

```sh
dotnet pack -c Release -o artifacts
dotnet tool install --global --add-source ./artifacts UVBake.Cli
```

## Next

- [[CLI Reference]]
- [[Library API]]
