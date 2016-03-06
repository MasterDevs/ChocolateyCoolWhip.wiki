To illustrate how to use ChocolateyCoolWhip we can look at a small project I've created that uses it.  [LogStitcher](https://github.com/MasterDevs/LogStitcher) will combine multiple log files into a single file, interweaving lines so that they are in chronological order.

# Quick Start

The basic steps to installing ChocolateyCoolWhip are

1. [Create an AppVeyor build for your project](Create-an-AppVeyor-Build)
2. [Install the NuGet package `> Install-Package ChocolateyCoolWhip`](Installing-the-NuGet-Package)
2. [Update the following fields in the nuspec](Chocolatey-Package-Files#nuspec)
	1. Summary
	2. Description
	3. Tags 
3. [Update auth tokens in the AppVeyor.yml](AppVeyor.yml)
	2. [GitHub auth token](Create a GitHub Auth Token)
	2. [Chocolatey auth token](Create Chocolatey API_KEY)

[[Prev | Home]] | [[Up | Installing-ChocolateyCoolWhip]] | [[Next | Create an AppVeyor Build]]