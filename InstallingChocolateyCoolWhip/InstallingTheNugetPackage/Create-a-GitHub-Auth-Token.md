GitHub has some [easy instructions](https://help.github.com/articles/creating-an-access-token-for-command-line-use/) for creating an auth token.  

1.	Go to the [Personal access tokens page](https://github.com/settings/tokens) 
2.	Click [Generate new token](https://github.com/settings/tokens/new)
3.	Give the token a memorable name like AppVeyor ChocolateyCoolWhip Test Publish
4.	Make sure the default scopes (**repo**, **public_repo**, **gist**, and **user**) are selected
[[images/github-create-auth-token.png]]
5.	Make sure you copy the new token (it's the value in the green box).  This will be the only time you'll be able to see it.  If you lose it you can always regenerate it by clicking "edit"
[[images/github-copy-auth-token.png]]

[[Prev | AppVeyor.yml]] | [[Up | Installing the NuGet Package]] | [[Next | Create NuGet API_KEY]]
