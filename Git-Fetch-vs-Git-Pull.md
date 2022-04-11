## When you are getting files from your remote repository you can fetch, pull, or clone.
_The only time you would clone is if you did not already have a local repository._

### Git Fetch
* Using the command $ git fetch "remote" will download all the code from the repository
* Using the command $ git fetch "remote" "branch" will download only the code from that branch.
* Git fetch does not merge the code to your local repository.
* It merely shows you the new code in the remote repository
* To merge the code, you would have to use the command $ git merge origin/main.

### Git Pull
* When you use the command $ git pull "remote", you are basically completing both commands git fetch and git merge.
* Pulling a remote branch will merge it into your local branch without any additional commands.