# BeatForge for Windows 11

## Build the Windows installer with GitHub Actions

1. Add the `BeatForge_Windows11` folder to the root of your BeatForge repository.
2. Copy `.github/workflows/build-beatforge.yml` from this project into the repository's root `.github/workflows/` folder (create the folders if needed).
3. Commit and push the changes to `main`.
4. Open the repository's **Actions** tab and choose **Build BeatForge for Windows**.
5. If it did not start automatically, choose **Run workflow**.
6. When the run succeeds, open it and download the **BeatForge-Windows11-Installer** artifact.
7. Extract the ZIP and run `BeatForge-Setup-1.0.0.exe`.

## Optional local build

Install Node.js 22+, open a terminal in this folder, and run:

```bash
npm install
npm run dist
```

The installer is created in `dist/`.

This creates a 64-bit Windows installer. The app loads the included game locally in an Electron window. Windows may show SmartScreen because the installer is not code-signed.
