# Adding your skin to Meters on Demand

How to add your skin to MonD, the Rainmeter Package Manager.

# Required steps

- Your skin must be on GitHub
  - See [How to git](https://github.com/meters-on-demand/mond-api/wiki/How-to-git-and-put-your-skin-on-GitHub) to learn how to upload your skin to GitHub.
- The repository must have either the #rainmeter, #rainmeter-skin or #rmskin topic so the Meters on Demand API can find it.
  - See [Classifying your repository with topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics)
- The GitHub repository must have a release with an .rmskin package in it. See [Managing releases in a repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) to learn how to make and manage releases.
  - You can use the [Meters on Demand cli](https://github.com/meters-on-demand/cli) to create an .rmskin package automatically. See the [Package guide](https://github.com/meters-on-demand/cli/wiki/Package) to learn how to use the `mond package` command.

Once you've made your repo, added the topic and made a release your skin will be added to the Meters on Demand database on average in 12 hours (the API scrapes GitHub once a day). See the optional steps if you want your skin and new releases to be added faster.

## Example of a valid release:

[![release example](https://user-images.githubusercontent.com/93496808/223495488-eab7c989-1d0d-4930-bc07-de038a280f21.png)](https://github.com/reisir/mondtholomew/releases/tag/v1.2.3)

# Optional steps

Things you can do to customize or speed up the process of adding your skin to the Meters on Demand database.

### MonD.inc configuration file

You can include a MonD.inc file in the root of your skin or in the @Resources folder. This file should contain a section called **[MonD]**. MonD.inc is used to customize the data that Meters on Demand saves about your skin.

### MonD.inc example

From the skin [`reisir/mondtholomew`](https://github.com/reisir/mondtholomew). Only contains the options relevant to the Meters on Demand API. The MonD.inc file is also used for packaging with `mond package`.

```ini
[MonD]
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
; If blank, the GitHub repositorys description will be used.
Description=Mond but it work
```

### Setting up a webhook

If you want Meters on Demand to fetch your new releases near instantly, you can set up a GitHub webhook. The webhook will notify the API of new releases and the API will fetch the new information immediately. GitHub usually takes about 1-10 minutes to send the webhook.

Webhook configuration:

| Field         | Value                                    |
| ------------- | ---------------------------------------- |
| Payload URL   | `https://api.rainmeter.skin/webhooks/github` |
| Content type  | application/json                         |
| Which events? | Send me **everything**                   |

Example configuration: 

![example webhook configuration](https://user-images.githubusercontent.com/93496808/223495095-8bbcd8ac-8792-419a-ac4d-abd2866cb222.png)

# Need help? 

Join the [Rainmeter Discord](https://discord.gg/rainmeter) and tag [@reisir](https://github.com/reisir) in the [#help](https://discord.com/channels/148103787259756544/148718731743199233) channel. Do not fucking DM me thank you :3

You may also [email me](mailto:reisirito@gmail.com) but discord will reach me (and a lot of other knowledgeable people) much faster than email.

You can also open an [issue](https://github.com/meters-on-demand/mond-api/issues) here on GitHub but I would prefer those to be reserved for bug reports, feature requests and the like. 

