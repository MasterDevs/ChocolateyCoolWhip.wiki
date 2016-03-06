Since we're going to use ChocolateyCoolWhip to create an AppVeyor build configuration, we'll first need to connect AppVeyor to the [LogStitcher](https://github.com/MasterDevs/LogStitcher) repo.  First make sure you have a (free) account on AppVeyor.  The easiest way is to just sign in with your GitHub credentials. 

Next I'll [add a new project](https://ci.appveyor.com/projects/new) and select my LogStitcher repo and press **Add**.
 
![](images/appveyor-add-project.png)

Now I have a [CI build setup for my project](https://ci.appveyor.com/project/jquintus/logstitcher).  A build will be kicked off whenever I commit to the project.

[[Prev | Installing ChocolateyCoolWhip]] | [[Up | Installing-ChocolateyCoolWhip]] | [[Next | Installing the NuGet Package]]
