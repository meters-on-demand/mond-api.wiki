# Adding skins

Include a `MonD.inc` (CAsE sEnSItiVe) file in your skins `@Resources` directory and push it to GitHub. The file should contain a section called `[MonD]` and an option called `SkinName` with the name of your skins folder. See the example file at the bottom. Only `[MonD] SkinName` is required. Everything else is optional.

Set up a webhook from your repository settings. It should post all events to `https://mond.amv.tools/webhooks/github` as JSON.

Once your webhook is created and pings the API, your skin will be added. The webhook will also automatically tell MonD to update your skins information when you make new releases.

- Make sure you include an .rmskin package when you're making releases. If you don't include an .rmskin, MonD will not update your release.
- If you change the .rmskin package in your latest release (to fix some bugs or whatever, we've all been there), make sure it has the same name as the previous .rmskin package. Otherwise make a new release.
- If you do not add the `MonD.inc` file, MonD will assume the webhook request wasn't set up by you, and reject it.

# Minimal MonD.inc file example

Replace `Meters on Demand` with the name of your skins folder. This is not the same as the "Name" of your skin. It must be the name of the actual FOLDER under `#SKINSPATH#`

```ini
[MonD]
SkinName="Meters on Demand"
```

# Full MonD.inc file example

From the skin `reisir/mondtholomew`

`#@#MonD.inc`:

```ini
[MonD]
; REQUIRED! The name of the skin folder. Used for detecting if the skin is installed.
; You can use [!WriteKeyValue "MonD" "SkinName" "[#ROOTCONFIG]" "#@#mond.inc"] to write it automatically.
SkinName=Mondtholomew
; The name you want to be credited as.
; If blank, GitHub username will be used.
Author=Reisir
; The url to an image displayed as your profile picture. Should be square and not massive.
; If blank, GitHub profile picture will be used.
ProfilePicture=https://avatars.githubusercontent.com/u/93496808
; The description of your skin.
Description=Mond but it work

; Optional measure that writes SkinName automatically
Measure=String
IfMatch=#ROOTCONFIG#
IfMatchAction=[!DisableMeasure "MonD"]
IfNotMatchAction=[!WriteKeyValue "MonD" "String" "[#ROOTCONFIG]" "#@#Mond.inc"][!WriteKeyValue "MonD" "SkinName" "[#ROOTCONFIG]" "#@#Mond.inc"][!Refresh]

```

The main skin file:

```ini
[Rainmeter]
@IncludeMonD=#@#MonD.inc
```
