# Quick Start Guide - BoholBusTicketing DLL

## 🚀 Fastest Way to Get the DLL (5 minutes)

### Option 1: Download Pre-Built DLL from GitHub Actions (Easiest)

1. Go to your repository: https://github.com/krizbalendres-creator/BusTicketingCode
2. Click **\"Actions\"** tab
3. Click on the latest successful workflow
4. Scroll to **\"Artifacts\"** section
5. Download **\"BoholBusTicketing-DLL\"** or **\"BoholBusTicketing-Release\"**
6. Extract the ZIP file
7. Use `BoholBusTicketing.dll` in your project ✅

---

### Option 2: Build Locally (10 minutes)

#### Windows PowerShell
```powershell
# 1. Clone or navigate to repository
cd BusTicketingCode

# 2. Restore packages
dotnet restore

# 3. Build Release
dotnet build --configuration Release

# 4. DLL is now at:
# bin/Release/net8.0/BoholBusTicketing.dll
```

#### macOS / Linux Terminal
```bash
# 1. Clone or navigate to repository
cd BusTicketingCode

# 2. Restore packages
dotnet restore

# 3. Build Release
dotnet build --configuration Release

# 4. DLL is now at:
# bin/Release/net8.0/BoholBusTicketing.dll
```

---

### Option 3: Automatic Build (On Every Push)

No action needed! Every time you push code, GitHub Actions automatically:
- ✅ Builds the DLL
- ✅ Creates artifacts
- ✅ Uploads to GitHub Actions

---

## 📁 What Files You Get

After building, you'll have:

| File | Size | Purpose |
|------|------|---------|
| **BoholBusTicketing.dll** | ~500 KB | Main library file |
| BoholBusTicketing.exe | ~150 KB | Executable application |
| BoholBusTicketing.pdb | ~100 KB | Debug symbols (optional) |
| BoholBusTicketing.deps.json | ~45 KB | Dependencies manifest |
| Other .dll files | ~50 MB | Framework dependencies |

---

## 💡 Using the DLL

### In Visual Studio
```csharp
using BusTicketing;
using BusTicketing.Services;
using BusTicketing.Models;

// Use classes from the DLL
var ticketService = new TicketService(...);
```

### In Another Project
1. Copy `BoholBusTicketing.dll` to your project
2. Add reference in `.csproj`:
   ```xml
   <ItemGroup>
       <Reference Include="BoholBusTicketing">
           <HintPath>path/to/BoholBusTicketing.dll</HintPath>
       </Reference>
   </ItemGroup>
   ```

---

## 🔍 View Source Code

All source files are in this repository:

- **Controllers/** - Web request handlers
- **Models/** - Data models (Ticket, Municipality, Barangay)
- **Services/** - Business logic (TicketService, LocationService)
- **Repositories/** - Database access
- **Program.cs** - Application startup

Open in VS Code:
```bash
code .
```

---

## ⚡ Commands Cheat Sheet

| Command | Purpose |
|---------|---------|
| `dotnet restore` | Download dependencies |
| `dotnet build` | Build Debug version |
| `dotnet build --configuration Release` | Build optimized Release |
| `dotnet run` | Run the application |
| `dotnet test` | Run unit tests |
| `dotnet publish` | Create deployment package |
| `dotnet clean` | Remove build artifacts |

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| `.NET 8 not installed` | Download from https://dotnet.microsoft.com/download/dotnet/8.0 |
| `DLL not found` | Check `bin/Release/net8.0/` folder |
| `Build fails` | Run `dotnet clean` then `dotnet restore` |
| `Package restore fails` | Run `dotnet nuget locals all --clear` |

---

## 📚 Full Documentation

- **Build Instructions**: See `BUILD_INSTRUCTIONS.md`
- **Project Overview**: See `README.md`
- **GitHub Actions**: Check `.github/workflows/` folder

---

## ✅ You're Ready!

You now have everything needed to:
- ✅ Build the DLL from source
- ✅ Download pre-built DLLs
- ✅ View and edit source code
- ✅ Use the DLL in other projects

**Happy coding! 🎉**
