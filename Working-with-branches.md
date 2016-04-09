When using a new branch, do the following:

* Type `git fetch` (**You'll only need to do this once**)
	* This updates your local repository with the upstream repo on 	<https://github.com/dg253/>.
* Then type `git checkout <branchname>`
	* Example: `git checkout yazeed`
* Now you're inside that branch. You can make pull and make commits without disturbing the `master` branch.
* **Remember:** _always_ `git pull origin <branchname>` before starting your work.
* When you're done working, do another `git pull origin <branchname>` and then push.
	* `git push origin <branchname>` 
* **Note:** You can always check what branch you're on, just in case you forget.
	* `git branch` 
