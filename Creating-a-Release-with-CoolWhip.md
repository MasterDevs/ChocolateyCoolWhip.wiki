Now that everything is set up I'll want to release my amazing CoolWhip.Test package.  To do this all I do is go to the [releases page for the repo in GitHub](https://github.com/MasterDevs/CoolWhip.Test/releases) and draft a new release with a tag of `Release_v0.0.4`. CoolWhip will parse the tag looking for a set of three numbers separated by periods.  In this case `0.0.4`.  The release title and release notes can be filled in or left blank. 

[[images/github-create-release.png]]
 
Clicking publish release will queue up the [build in AppVeyor](https://ci.appveyor.com/project/jquintus/coolwhip-test/build/1.0.9) and before you know it, CoolWhip.Test will be [released to everyone](https://www.nuget.org/packages/MasterDevs.CoolWhip.Test).


[[Prev | Finishing up the install]]
