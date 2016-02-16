Now that I have [LogStitcher](https://github.com/MasterDevs/LogStitcher) ready to go, I'll want to share it.  To do that I add the ChocolateyCoolWhip NuGet package

    > Install-Package ChocolateyCoolWhip

This will add a Chocolatey folder to your project.  Let's take a quick look at it before going into the details.

# Chocolatey Packaging Files

* PrePackage.ps1
* Tokens.json
* package.nuspec

These files are used during the build to prepare and package the Chocolatey package that will be uploaded to Chocolatey.org. *PrePackage.ps1* uses the values in the *Tokens.json* file to update the Chocolatey Installation Scripts with values generated during the build, such as the version number and the download URL for the compiled binaries.

The *package.nuspec* is similar to NuGet's nuspec file.  It defines the metadata for the package, including the package name, release notes, and copyright information.

[[More | Chocolatey-Package-Files]]

# Chocolatey Installation Scripts

* ToolsTemplates\chocolateyInstall.ps1
* ToolsTemplates\chocolateyUninstall.ps1

These files are run by Chocolatey when it installs and uninstalls your application.  *ChocolateyInstall.ps1* points to the GitHub release for your project so Chocolatey knows where to download the binaries.

[[More | Chocolatey-Installation-Scripts]]

# Debugging Scripts

* pack.bat
* install.bat
* uninstall.bat

Ideally you'll never have to think about these files.  They are here to locally build and test your Chocolatey package.  First you'd call *pack.bat* to create a local package.  *Install.bat* will then install that package locally.  Once you're done with your test you can use *uninstall.bat* to remove your package.

[[More | Debugging-Scripts]]

[[Prev | Create an AppVeyor Build]] | [[Up | Installing-ChocolateyCoolWhip]] | [[Next | Chocolatey Package Files]]
