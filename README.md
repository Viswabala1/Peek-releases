# Peek releases

Downloads and update files for **Peek**, the calico desk cat for Mac and Windows.

The app's code lives in a private repository. This public one only holds the finished builds, so Peek can check for updates without a password.

## Install

Download the latest version from **Releases** (on the right):

- **Mac with Apple Silicon (M1 and later):** `Peek-mac-apple-silicon.zip`
- **Mac with Intel:** `Peek-mac-intel.zip`
- **Windows:** `Peek-windows.zip`

On a Mac, move Peek to Applications, then run this once in Terminal (the app isn't signed yet):

```
xattr -cr /Applications/Peek.app && codesign --force --deep --sign - /Applications/Peek.app
```
