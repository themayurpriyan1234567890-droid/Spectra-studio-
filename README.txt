SPECTRA STUDIO - GitHub upload pack (MADE BY MAYUR)

Files in this zip (the whole repository):
  index.html                    the complete app
  icon.png                      your logo (becomes the app icon)
  spectra.keystore              fixed signing key (see below)
  .github/workflows/build.yml   tells GitHub how to build the APK

HOW TO UPLOAD
On a computer: unzip, open your repository on github.com, tap "Add file > Upload files"
and drag in ALL the unzipped items, including the hidden ".github" folder. Commit.

On a phone: GitHub cannot read a zip, so unzip it first (Files app > Extract), then:
  1. Add file > Upload files > choose index.html, icon.png and spectra.keystore > Commit.
     (index.html and icon.png replace the old ones. You can delete the old ic_launcher.png.)
  2. Add file > Create new file. In the name box type:  .github/workflows/build.yml
     Open the build.yml from this pack as text, copy everything, paste it into the big box,
     then Commit. (If the old file exists, open it, edit it with the pencil, replace all text.)
  3. Open the Actions tab. When the run shows a green tick, open it and download
     "SpectraStudio-APK" from the bottom, unzip, install app-debug.apk.

FIRST INSTALL AFTER THIS PACK
Uninstall the old Spectra Studio once (it was signed with a different key) and install this one.
Export your saved settings first (My settings > Export (copy)), because uninstalling erases them.
From now on every new build is signed with spectra.keystore, so new versions install OVER the old
app and keep your projects and saved settings.

The keystore passwords are inside build.yml. They are only for installing your own app on your own
devices. Do not use this key to publish to the Play Store.
