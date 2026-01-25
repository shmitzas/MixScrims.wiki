### Build from Source

1. **Clone Repository**
   ```bash
   git clone https://github.com/Shmitzas/MixScrims-SwiftlyS2.git
   cd MixScrims-SwiftlyS2
   ```

2. **Build Project**
   ```bash
   dotnet build -c Release
   ```

3. **Publish Plugin**
   ```bash
   dotnet publish -c Release
   ```

4. **Output**
   - Built files located in `build/publish/`
   - Zip package created automatically for distribution

### Development

- Open solution in Visual Studio 2022, Rider, or VS Code
- Ensure .NET 10 SDK installed
- C# 13.0 features supported
