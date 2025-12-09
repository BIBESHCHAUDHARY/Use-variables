# How to Run the Projects

## Option 1: Blazor WebAssembly Project (ProfileDemo) - Easiest

This project is already running! Just open your browser and go to:
- **http://localhost:5166**

### To run it manually:

```bash
cd ProfileDemo
dotnet run
```

Then open your browser to `http://localhost:5166`

---

## Option 2: .NET MAUI Blazor Hybrid Project (StudentProfileApp)

### For Mac Catalyst (Recommended on macOS):

**Prerequisites:**
1. Install Xcode from the Mac App Store
2. Configure Xcode:
   ```bash
   sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
   ```

**Then run:**
```bash
cd StudentProfileApp
dotnet build -f net9.0-maccatalyst
dotnet run -f net9.0-maccatalyst
```

### For Android:

**Prerequisites:**
1. Install Android SDK (via Android Studio or command line)
2. Set up Android emulator or connect a device

**Then run:**
```bash
cd StudentProfileApp
dotnet build -f net9.0-android
dotnet run -f net9.0-android
```

### For iOS:

**Prerequisites:**
1. Install Xcode from the Mac App Store
2. Configure Xcode (same as Mac Catalyst)

**Then run:**
```bash
cd StudentProfileApp
dotnet build -f net9.0-ios
dotnet run -f net9.0-ios
```

---

## Quick Start (Right Now)

The Blazor WebAssembly project is **already running**! Just:
1. Open your web browser
2. Navigate to: **http://localhost:5166**
3. You'll see your Profile component with:
   - Student Name: Bibesh Chaudhary
   - Course Name: .Bit Degree
   - Batch Year: 2025

---

## Stop the Running Server

If you need to stop the currently running server:
- Press `Ctrl+C` in the terminal where it's running
- Or find the process and kill it:
  ```bash
  pkill -f "blazor-devserver"
  ```

