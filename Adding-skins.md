# Adding your skin to MonD

How to add your skin to MonD, the Rainmeter Package Manager.

# 0. GitHub

Your skin must be on GitHub. MonD uses GitHubs APIs to fetch information about your skin and its releases. If you've never used `git` or GitHub before, here's [GitHub's official guide](https://docs.github.com/en/get-started/quickstart/hello-world). Once you know how to make a repository and publish it on GitHub, you should make your skins root directory (#ROOTCONFIGPATH#) a git repository and publish it on GitHub. 

# 1. MonD.inc

You must include a MonD.inc file in your skins @Resources folder. This file should contain a section called **[MonD]** and an option called **SkinName** with the name of your skins folder as the value. Only _**SkinName** is required_. Everything else is optional.

## Minimal MonD.inc file:

The file must contain [MonD] and SkinName with the name of your skins folder. It must be the name of the actual FOLDER under #SKINSPATH#. See the [full example file](#full-mondinc-file-example) for an automated way to write the right value. Only the SkinName is required.

You can also provide a PreviewImage value with an url to the preview image of your skin. 

```ini
[MonD]
; The name of the skin folder. Used for detecting if the skin is installed.
; !! REQUIRED !!
SkinName=Meters on Demand
; The preview image of your skin.
; Should ideally be the GitHub social preview image or at least have the same dimensions (1280×640)
PreviewImage=https://repository-images.githubusercontent.com/601636170/25834e41-d86e-4f2a-809c-441ab80c2a8a
```

# 2. Making a release

You must [create a release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release) and add your .rmskin package as a release asset. Otherwise MonD will not accept the repository into the database. If you already have a release with an .rmskin package, you do not need to make a new one.

Example release:

![release example](https://user-images.githubusercontent.com/93496808/223495488-eab7c989-1d0d-4930-bc07-de038a280f21.png)

# 3. Setting up the webhook

To let MonD know you want to add your skin, set up a [webhook](https://docs.github.com/en/webhooks-and-events/webhooks/creating-webhooks#setting-up-a-webhook) from your repository settings. It should send all events (or just the "Release" event) to `https://mond.amv.tools/webhooks/github` **as JSON**.

## Webhook configuration: 

Payload URL: `https://mond.amv.tools/webhooks/github`

Content Type: `application/json`

Which events?: `Send me everything.`

![example webhook configuration](https://user-images.githubusercontent.com/93496808/223495095-8bbcd8ac-8792-419a-ac4d-abd2866cb222.png)

Once your create the webhook, GitHub will ping the MonD API, and your skin will be added. Confirm your skin was added from the "Recent Deliveries" tab of the webhook. If there's an error, fix the underlying issue (usually a missing mond.inc or .rmskin file), remove the webhook and create a new one.

After setting up your webhook and confirming it didn't error, your skin is added to the MonD database and users will be able to install your skin and update it automatically through the MonD Rainmeter Skin. The webhook will automatically tell MonD to update your skins information when you make new releases on GitHub.

# Notes

- Make sure you include an .rmskin package when you're making releases. If you don't include an .rmskin, MonD will not update your release.
- If you change the .rmskin package in your latest release (to fix some bugs or whatever, we've all been there), make sure it has the same name as the previous .rmskin package. You might have to delete the old .rmskin asset first, then add the new one.

# Full MonD.inc file example

From the skin `reisir/mondtholomew`

`#@#MonD.inc`:

```ini
[MonD]
; REQUIRED! The name of the skin folder. Used for detecting if the skin is installed.
; You can use [!WriteKeyValue "MonD" "SkinName" "[#ROOTCONFIG]" "#@#mond.inc"] to write it automatically.
SkinName=Mondtholomew
; The preview image of your skin.
; Should ideally be the GitHub social preview image or at least have the same dimensions (1280×640)
PreviewImage=https://repository-images.githubusercontent.com/523792040/c634e70f-884a-4412-863a-d66cd4e2f80f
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
UpdateDivider=1
IfMatch=#ROOTCONFIG#
IfMatchAction=[!DisableMeasure "MonD"]
IfNotMatchAction=[!WriteKeyValue "MonD" "String" "[#ROOTCONFIG]" "#@#Mond.inc"][!WriteKeyValue "MonD" "SkinName" "[#ROOTCONFIG]" "#@#Mond.inc"][!Refresh]
```

The main skin file:

```ini
[Rainmeter]
@IncludeMonD=#@#MonD.inc
```
