# Adding your skin to MonD

How to add your skin to MonD, the Rainmeter Package Manager.

# 1. MonD.inc

You must include a `MonD.inc` file in your skins `@Resources` folder. This file should contain a section called `[MonD]` and an option called `SkinName` with the name of your skins folder as the value. See the example files at the bottom. Only `SkinName` is required. Everything else is optional.

## Minimal MonD.inc file example

Replace `Meters on Demand` with the name of your skins folder. This is not the same as the "Name" of your skin. It must be the name of the actual FOLDER under `#SKINSPATH#`. See the full example file at the bottom for instructions on how to write it automatically.

```ini
[MonD]
SkinName="Meters on Demand"
```

# 2. Making a release

You must make a release on GitHub and add your .rmskin package as a release asset. Otherwise MonD will not accept the repository into the database. If you already have a release with an .rmskin package, you do not need to make a new one.

![release example](https://user-images.githubusercontent.com/93496808/223495488-eab7c989-1d0d-4930-bc07-de038a280f21.png)

# 3. Setting up the webhook

To let MonD know you want to add your skin, set up a webhook from your repository settings. It should send all events (or just the "Release" event) to `https://mond.amv.tools/webhooks/github` **as JSON**.

![example webhook configuration](https://user-images.githubusercontent.com/93496808/223495095-8bbcd8ac-8792-419a-ac4d-abd2866cb222.png)

Once your create the webhook, GitHub will ping the MonD API, and your skin will be added.

The webhook will also automatically tell MonD to update your skins information when you make new releases.

After setting up your webhook, confirming it didn't error, your skin is added to the MonD database and users will be able to install your skin and update it automatically through the MonD Rainmeter Skin.

# Notes

- Make sure you include an .rmskin package when you're making releases. If you don't include an .rmskin, MonD will not update your release.
- If you change the .rmskin package in your latest release (to fix some bugs or whatever, we've all been there), make sure it has the same name as the previous .rmskin package. You might have to delete the old .rmskin asset first, then add the new one.
- If your repository does not have the `MonD.inc` file in `@Resources`, MonD will assume the webhook request wasn't set up by you, and reject your skin.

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
