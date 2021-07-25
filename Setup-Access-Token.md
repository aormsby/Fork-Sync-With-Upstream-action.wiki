I think Github's docs on Personal Access Tokens (PAT) can be a bit obtuse, so I'm going to show you how to set up a PAT to use this action with a private upstream repo.

1. So you have two repos - the `target` (that you want to update) and the `upstream` (where updates are coming from).
2. The upstream repo is private. It requires authentication to get data from it.
3. From an account with token creation rights on upstream repo, create a new PAT. Give it whatever permissions you see fit. (At least read from repos.)
4. Copy the new PAT after it's created. Hold on to it for a minute.
5. In the target repo - where your action workflow is running - open Settings -> Secrets.
6. Click `New Repository Secret` (top right corner)
7. Paste your PAT into the box.
8. Name your token something clear - like `MY_TOKEN_FOR_UPSTREAM_SYNC`. Save
9. In your workflow where you've added the action as a step include the input `upstream_repo_access_token: ${{ MY_TOKEN_FOR_UPSTREAM_SYNC }}`
10. Done.

**DO NOT** set `upstream_repo_access_token: ${{ secrets.GITHUB_TOKEN}}`! That's a special environment variable from Github for the action runner. That should **always** be set as `target_repo_token: ${{ secrets.GITHUB_TOKEN }}`.