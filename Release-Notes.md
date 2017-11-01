Welcome to the release notes for this Configuration. Below you will find an overview of all the changes we did for each release. We try to be as detailed as possible and include all bugs we have fixed, features we have added and things that may have changed. If you have questions about a particular release, don't hesitate to contact our support team!

# v0.3.10
**2017-Nov-01**

Updating Flame default paths

# v1.10.13
**2017-Oct-12**

tk-flame, tk-shell and tk-shotgun apps update

# v1.10.12
**2017-Oct-10**

tk-flame, tk-shell and tk-shotgun apps update 

# v1.10.11
**2017-Jun-14**

Fix log file permission and improve version checking

# v1.10.10
**2017-May-18**

Update tk-flame and tk-flame-review

# v1.10.9
**2017-Mar-15**

Removes problematic profiles from png files used as icons.

*Details:*

This will silence libpng warnings from Qt when the png files are loaded as pixmaps. This is a second attempt as this profile stripping, and uses ImageMagick's "mogrify" command to achieve the desired result, which maintains color consistency.

# v1.10.8
**2017-Jan-23**

Updated with latest engines and apps.

# v1.10.7
**2017-Jan-12**

Updated with latest engines and apps.

# v1.10.6
**2016-Dec-06**

Updated with latest engines and apps.

# v1.10.5
**2016-Nov-09**

Updated with latest engines and apps.

# v1.10.4
**2016-Nov-07**

Updated with latest engines and apps.

# v1.10.3
**2016-Oct-03**

Removes tk-3dsmax. That engine is now deprecated. For 3ds Max integration for versions 2015+, the tk-3dsmaxplus engine should be used.

# v1.10.2
**2016-Sep-02**

Due to some recent updates to our bundles, we no longer require multiple versions of the same framework being installed.

# v1.10.1
**2016-Aug-17**

Updated with latest engines and apps.

# v1.10.0
**2016-Aug-12**

Updated with support for flame 2017 and option to skip sg sequence transcode.

# v1.9.0
**2016-Aug-10**

Updated to match v0.16.3 of the default config.

# v1.8.10
**2016-Jun-28**

Updated with latest app and engine versions.

# v1.8.9
**2016-May-11**

Adding Shotgun Panel to all engine

# v1.8.8
**2016-Apr-28**

Updated with latest workfiles2 and flame exporter

# v1.8.7
**2016-Apr-25**

Updated to latest app and engine versions

# v1.8.6
**2016-Apr-19**

Latest tk-3dsmaxplus, tk-houdini, tk-multi-launchapp, and tk-hiero-export.

# v1.8.5
**2016-Apr-04**

Updated .gitignore to include files created during project setup that should not be under revision control.

# v1.8.4
**2016-Mar-31**

Latest publish/loader apps, plus adminui and shotgunutils frameworks.

# v1.8.3
**2016-Mar-29**

Scaled down review submit log from 254k to 9k

# v1.8.2
**2016-Mar-11**

Updates to latest tk-multi-loader2 and tk-3dsmaxplus.

# v1.8.1
**2016-Mar-07**

Updated with the latest apps with metrics support

# v1.8.0
**2016-Mar-02**

Adds the new workfiles 2 app.

# v1.7.1
**2016-Feb-03**

QA fixes for app versions and template errors

# v1.7.0
**2016-Feb-02**

Adds Nuke Studio support and expanded Houdini configs.

*Details:*

All apps, engines, and frameworks updated to latest. New engine configs for use with Nuke Studio, and new Houdini apps and updates added. This update also bumps the required tk-core version to 0.17.0

# v1.6.4
**2016-Jan-15**

Updated to latest approved app and engine versions.

# v1.6.3
**2015-Nov-30**

Updates to accompany houdini engine update

# v1.6.2
**2015-Nov-30**

Updated shotgun panel to include new generic tasks.

# v1.6.1
**2015-Nov-30**

Updated with latest versions of loader, panel and frameworks.

# v1.6.0
**2015-Nov-23**

Flame 2016.1 proxy support, flame on mac and batch mode for shots 

*Details:*

- Introduces an upgraded engine which supports the new proxy settings for flame 2016.1.
- Handles flame in batch mode when launched from a Shot.
- The configuration adds paths for flame on mac
- Added flame launchers to the shell engine
- The configuration bumps the default version to Flame 2016 Ext 1 SP 1
- Config updated to latest versions of apps


# v1.5.2
**2015-Nov-04**

Adds deferred folder creation and bumps Hiero to 9.0 and uses the new tk-nuke engine, plus all associated apps. Bumps tk-core to 0.16.31.

# v1.4.3
**2015-Oct-06**

Updated to support Flame 2016 Extension 1

# v1.4.2
**2015-Oct-06**

Updated to latest flame exporter.

# v1.4.1
**2015-Oct-05**

Updated application paths and batch render templates to work with 2016 Ext 1.

# v1.4.0
**2015-Oct-05**

Updated to the latest app and engine versions with a view to support Flame 2016 Extension 1.

# v1.3.0
**2015-Sep-30**

Updated to latest versions. Aligned with the default config.

# v1.2.2
Updates tk-nuke-writenode version and settings.

# v1.2.1
Updates to Photoshop engine version and settings.

# v1.2.0
Flame publish paths from nuke always written out in Linux format.

*Details:*

Uses the new platform parameter in apply_fields (introduced in core 16.15) to ensure that paths written out into the open clip xml file (as part of the nuke export) are written as linux paths regardless of platform. This ensures that Flame understands them and can process them correctly, even if the nuke session was running on for example windows.


# v1.1.9
Fixed some minor issues inside the Flame defaul config

# v1.1.8
Updated with the latest Flame Exporter release.

*Details:*

# v1.1.7
Updated to use latest Flame app and engine versions.

# v1.1.6
Updated the flame export to the latest version.

# v1.1.5
Tweaked asset render paths for Houdini.

# v1.1.4
Updated to latest version of the flame engine.

# v1.1.3
Updated to latest versions of the flame engine and apps.

# v1.1.2
Updated to the latest flame engine.

# v1.1.1
Addressed some case sensitivity issues with two template definitions.

# v1.1.0
Updated the flame config to match updates in the default config.

# v1.0.1
Minor updates to copy and metadata.

# v1.0.0
Our first official release.



























































































