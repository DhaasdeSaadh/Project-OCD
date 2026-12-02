# Project-OCD
What we're making: FreshFolder  FreshFolder is a free, open-source Windows program that cleans up duplicate photos and videos on your laptop. It runs offline, and none of your files leave your computer.
The problem it solves

Over time you end up with the same picture or video saved several times: copied to another folder, downloaded twice, sent through WhatsApp (which shrinks and recompresses it), or renamed. The file names differ, so you can't spot them by name, and they waste storage. FreshFolder finds them by looking at the contents, then keeps the best copy and puts the rest somewhere safe for you to review.

What you do as the user
Open the app and choose the folder to scan.
Choose an output location where the duplicates will be placed.
Choose how many copies to keep per picture or video (1, 2, 5, whatever you want).
Choose how similar files must be to count as duplicates (Exact, Strict, Balanced, Loose).
Press Start scan and watch the progress bar.
The app switches to a review screen listing every duplicate it moved.
Select files one by one, or use Select all, then Delete selected or Restore selected.
How it finds duplicates
Photos: each photo is shrunk to a tiny grayscale version, and the app records a 256-bit "fingerprint" of how brightness changes across it. Two photos with nearly the same fingerprint look the same, even if one is resized, recompressed, or saved under a different name or format. The app counts how many bits differ between fingerprints, and the strictness setting decides how many differences are allowed.
Videos: the app grabs 5 frames from each video (at 10%, 30%, 50%, 70% and 90% of the way through) and fingerprints each one. Two videos match if the frame fingerprints are close and their lengths are within 3%.
Grouping: matching files are linked into a group. If A matches B and B matches C, all three form one group.

This is a classic perceptual-hashing method, not a trained AI model. It is fast, needs no downloads and runs fine on a laptop. An AI-based mode could be added later to catch the same scene shot from different angles.

How it picks the best copy

Within each group, files are ranked by quality and the top N are kept:

Photos: highest resolution first, then lossless formats (PNG, TIFF, BMP) over JPG, then larger file size.
Videos: highest resolution first, then higher bitrate (quality per second), then larger file size.
What happens to the duplicates
The extras are moved, not copied, into a FreshFolder Bin folder inside your output location, with one sub-folder per duplicate group.
A small record file (manifest.json) remembers where each file came from, which is how Restore puts it back.
Nothing is permanently deleted until you press Delete selected and confirm.
The review screen shows a preview, the file size and the resolution of each duplicate, and which copy was kept.
How it's built
Language: Python.
Window: Tkinter, which comes with Python.
Libraries: Pillow and NumPy for images, OpenCV for videos, and pillow-heif for iPhone HEIC photos.
Logo: a white "F" on a blue square, drawn by code and used for the window and the installer.
Installer: PyInstaller turns the app into a normal Windows program, and Inno Setup wraps it in a setup wizard. The wizard adds a Start Menu entry, an optional desktop shortcut and an uninstaller.
Licence: MIT, so anyone can use, change and share it.
What's in the zip (FDedupe.zip)
core.py: scanning, matching, ranking, bin, restore and delete
app.py: the window and buttons
logo.py and make_icon.py: the F logo and icon
installer.iss and build_windows.bat: build the setup wizard on your laptop
.github/workflows/build.yml: lets GitHub build the installer for you in the cloud
requirements.txt, README.md, LICENSE
Where it stands
Tested: the duplicate-finding, best-copy choice, bin, restore and delete logic. In my test it correctly grouped a PNG, a JPG copy and a resized copy, and kept the PNG.
Not tested: the app window, video matching, and the Windows installer build. I couldn't run these here.
Not done yet: the final FreshFolder-Setup.exe. It has to be built on Windows, either on your laptop with build_windows.bat or in the cloud with the GitHub workflow.
Limits: it's built for Windows. "Loose" strictness may group burst shots of the same scene. Videos are compared by sampled frames, so two different videos with very similar scenes could occasionally be confused.

If you tell me which part matters most to you (accuracy, speed, or the look of the window), I can improve that next.
