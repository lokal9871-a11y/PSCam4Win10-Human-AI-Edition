# PSCam4Win10 – Human & AI Edition
## Windows 10 x64 preview, based on PSCam4Win 4.1.0

Unofficial community adaptation by **Marek & Viki (AI-assisted development)**.
Original project and author: BumbleTree/PSCam4Windows (GPL-2.0):
https://github.com/BumbleTree/PSCam4Windows/tree/v4.1.0

### Ready-to-run build
PSCam4Win10Preview.exe is the same executable tested on Windows 10 x64.
SHA-256: FD1F4B4E50B292F6410A2346B68D413B4E7F2FEBAB8D308F0DF8BE2872FBAC16
The executable is not Authenticode-signed. No installer is required once
the camera's image interface has the correct driver.

Experimental local camera preview and settings application. Preserves
the original tray/UI and starts capture only when preview is requested.
This does NOT register a system-wide webcam or support the Windows 11
virtual-camera API on Windows 10. Only PS3 Eye (VID 1415, PID 2000) has
been tested by the project user. No claims are made about PS2 EyeToy,
PS4 Camera, other Windows versions or third-party video apps.

Verified on Windows 10 x64: original PSCam4Win WinUSB driver on MI_00,
Microsoft USB audio driver on MI_01, both started after reboot. The user
reported that the application and microphone work. The native microphone
is independent; this program does not record microphone audio. Test the
microphone level and camera preview concurrently on your own hardware.

### Driver prerequisites
The image interface MI_00 must have the original PSCam4Win WinUSB driver.
The audio interface MI_01 must keep Microsoft's USB Audio class driver.
Never assign WinUSB to the whole composite device or to MI_01.
Optional upstream INF/CAT/CER in optional-original-PS3Eye-driver are
unchanged files from the original release. This release installs nothing
automatically and does not change Windows certificate stores.
The upstream catalog uses a self-signed certificate. Trusting that
certificate in Windows is a system-wide security decision, not a
requirement that this application silently performs. Review the upstream
documentation and signature before electing to install any driver; do not
disable signature enforcement, Secure Boot or other security features.
If your image driver is not installed, seek administrator assistance.
The Windows 11 installer itself is not suitable for Windows 10.
Original developer documentation:
https://github.com/BumbleTree/PSCam4Windows/blob/v4.1.0/README-TECHNICAL.md

### Source and license
GPL-2.0; see source/LICENSE and source/THIRD_PARTY_NOTICES.txt.
The corresponding modified application source, build scripts, vendored
libraries and version-matched third-party source archives are included.
The original PS3EYEDriver source and credits are preserved. libusb
1.0.27 (LGPL-2.1-or-later) and libjpeg-turbo 3.1.4 licenses remain intact.
Build source/build.bat with Visual Studio C++ Build Tools, x64, Windows SDK.
The user can rebuild/relink against a modified compatible libusb with the
original build steps in source/third_party/libusb/README.md.
The test-preview.bat script runs hardware-free tests after a build.
The source is provided as-is, with no warranty. No affiliation or
endorsement by Sony, Microsoft, BumbleTree, or OpenAI is implied.

Release verification: a clean rebuild from the corresponding source succeeded; 15 isolated IPC tests and 9 UI tests passed. The distributed EXE is the original user-tested binary, not a byte-identical rebuild (linker timestamps differ).
