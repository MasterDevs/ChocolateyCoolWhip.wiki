CoolWhip is a NuGet package aimed at making and deploying other NuGet packages easier.  

Once you've installed CoolWhip into your project it will create a [nuspec](https://docs.nuget.org/create/nuspec-reference) file and [AppVeyor](http://www.appveyor.com/) configuration file.  These will work together to package your project and automatically upload it to [NuGet.org](C:\Users\Josh.DOTALIGN\Desktop\NuGet.org). 

Once setup, all you need to do to update your package on NuGet.org is create a release in GitHub.  CoolWhip will pull the version information directly from the release name and kick off a build in AppVeyor.  You have complete control over versioning your application.

[[Next | Installing CoolWhip]]