# Revert Commit in git bash
>Note: You must have done more commit before reverting it.

Step 1: Use `git checkout <branch name>` to shift to current branch where you need to revert. 

Step 2: Use `git log` command to view the total commits. Use the list to **select commit id** which you want to revert.

> For example: you can revert the commit back to the previous commit using the previous ID of it.

>Note: Give q to come out of the commit list.

Step 3: Use `git reset --hard [commit_id]`. This will revert you to the desired commit which you prefer. 

Given image shows the commit id.
![commitid](https://user-images.githubusercontent.com/48540014/69212104-671a0a00-0bb4-11ea-884b-f3c81a33713e.PNG)

Step 4: Use `git push -f -u origin [branch name]` for making the commit change in the git hub server.

That's it you can verify the git hub repository for the changes.


