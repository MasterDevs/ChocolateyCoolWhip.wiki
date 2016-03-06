Now that everything is set up I'll want to release LogStitcher.  To do this all I do is go to the [releases page for the repo in GitHub](https://github.com/MasterDevs/LogStitcher/releases) and draft a new release with a tag of `Release_v0.0.1`. ChocolateyCoolWhip will parse the tag looking for a set of three or four numbers separated by periods.  In this case `0.0.1`.  The release title and release notes can be filled in or left blank. 

[[images/github-create-release.png]]
 
Clicking publish release will queue up the [build in AppVeyor](https://ci.appveyor.com/project/jquintus/logstitcher) and before you know it, LogStithcer will be [released to everyone](https://chocolatey.org/packages/LogStitcher.portable).


[[Prev | Finishing up the install]]
