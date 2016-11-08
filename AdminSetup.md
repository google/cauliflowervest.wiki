# Introduction

Building Cauliflower Vest requires Apple's OS X 10.7 Lion or later, python 2.7, setuptools, [Bower](http://bower.io/) and other third-party packages.

# Download Cauliflower Vest

Estimated Time: **1 minute**

Cauliflower Vest is available for download via Git:
  * git clone https://github.com/google/cauliflowervest.git

# Download and Install XCode

Estimated Time: **10-60 minutes**

## Download and Install XCode

> Xcode, a free download from Apple, is required to build Cauliflower Vest. Cauliflower Vest requires v4.2 or higher. v4.3 is available here:
  * AppStore: http://itunes.apple.com/us/app/xcode/id497799835?mt=12
  * Manual Download: http://developer.apple.com/tools/xcode/

## Download and Install Command Line Tools

> Starting with 4.3 Apple has removed the Command Line Tools and PackageMaker from Xcode, therefore they now must be installed manually. They're available from the Apple Developer Tools site, which requires a (free) Apple developer account:
  * https://developer.apple.com/downloads/index.action
> Alternatively, the Command Line Tools may be installed within Xcode via  [Xcode -> Preferences -> Downloads](https://developer.apple.com/library/ios/#documentation/DeveloperTools/Conceptual/WhatsNewXcode/Articles/xcode_4_3.html).

## Download and Install PackageMaker

  1. Visit https://developer.apple.com/downloads/index.action
  1. Search for 'packagemaker'
  1. Download Auxiliary Tools for Xcode, which includes PackageMaker
  1. Copy PackageMaker to ` /Applications/ `

# Building and Testing

Note: This section is subject to change in a imminent release.

Estimated Time: **1-5 minutes**

Once untarring Cauliflower Vest, run:

> ` make test `

to build and run tests. Dependency problems will be shaken out in the beginning and should be automatically satisfied.

Your build *will not work* until ` make test ` completes with all tests passing.  When all the tests pass, your Python installation is OK and you can proceed.

## Test Results

Estimated Time: **30 seconds**

It is important that all tests pass before you continue.

When all the tests pass, your Python installation is OK and you can proceed.

See [Testing](Testing) for more details about the testing step.

# Obtain an App Engine instance

Estimated Time: **3-5 minutes**

  1. Download and install the latest App Engine SDK: https://cloud.google.com/appengine/downloads?csw=1
    * If you're on a Mac, this will download a "launcher" bundle; make sure to install the command-line utilities when prompted on the first execution of the .app. If you skipped this and would like to later install the command-line utilities, you can click "GoogleAppEngineLauncher" -> "Make Symlnks..." in the OS X menu bar.
  1. Visit http://appengine.google.com and click **Create Application** to create a new application, taking note of the Application Identifier, appid, you chose.
    * It's highly recommended that you restrict access to your Google Apps domain under **Authentication Options**.
    * It's highly recommended that you keep the default of **High Replication** in **Storage Options**. For increased stability and uptime **do not** change this setting to the Master/Slave option.

# Configuration and App Engine deployment

Estimated Time: **5 minutes**

See the [Configuration](Configuration) wiki page for information about configuring your client and server.

Once complete:

  1. Edit ` src/cauliflowervest/settings.py ` changing ` SUBDOMAIN ` and ` DOMAIN ` to match your App Engine application.
    * The ` create_gae_bundle.sh ` and ` appid_generator.py ` scripts will use these settings to update ` gae_bundle/app.yaml `, for App Engine deployment.
  2. Using the [Google Developer's Console](https://console.developers.google.com/), in the "APIs & auth" / "Credentials" section, create a new Client ID for an installed application.
     * The first time, it will be necessary to configure, at a minimum, an application name and support email into the consent screen for the App Engine app, *before* creating the Client ID.
  3. Edit `src/cauliflowervest/client/settings.py` to fill in `OAUTH_CLIENT_SECRET` with the values generated via the developer's console.
  4. Edit `src/cauliflowervest/settings.py` to fill in `OAUTH_CLIENT_ID` with the values generated via the developer's console.
  5. From the root directory, run ` make server_config ` to setup a source bundle for deployment to your App Engine instance. The bundle will include:
    * Symlinked ` pyasn1 ` and ` keyczar ` dependencies, which were downloaded during building and/or testing.
    * Symlinked Cauliflower Vest source, including your configured ` app.yaml `, base and server ` settings.py ` modules.
  6. Finally, to deploy to App Engine using Google App Engine Launcher or by running: ` appcfg.py update gae_bundle/ `  or simply ` make release `

# Packaging a Deployable Client

Estimated Time: **1 minute**

If you've completed the above, you're ready to package a client for deployment.  Please see [PackagingDeployableClient](PackagingDeployableClient) for more information.
