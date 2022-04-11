### After you have cloned a repository locally, you may want to set up a branch upstream.
_You would want to do this if you wanted to pull and push changes without having to specify the target branch._
* You type the following $ git push --set -upstream origin "new-branch-name"
* Then you can type $ git push -u origin "branch-name"
* Once you have set up the upstream branch, you can use the push and pull commands and Git will know your target branch.