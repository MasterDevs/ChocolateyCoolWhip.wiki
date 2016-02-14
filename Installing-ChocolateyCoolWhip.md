To illustrate how to use ChocolateyCoolWhip we can look at a small project I've created a that uses it.  [LogStitcher](https://github.com/MasterDevs/LogStitcher) will combine multiple log files into a single file, interweaving lines so that they are in chronological order.

# Installing ChocolateyCoolWhip

The basic steps to installing ChocolateyCoolWhip are

1. Create an AppVeyor build for my project
2. Install the nuget package
	2. Double check the nuspec
	3. Edit the AppVeyor.yml
		2. Update your Chocolatey auth token
		2. Update your GitHub auth token

[[Prev | Home]] | [[Next | Create an AppVeyor Build]]