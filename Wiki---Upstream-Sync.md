# Features

## New in v3

**Important:** Some input variable names were changed for v3 to improve clarity. Please see the [input change]() table for reference.

Implementation of some features may have changed between v2/v3, but the action includes all features from v2. Additionally, v3 brings the following functionality --

### Test Mode

Setting the input var `test_mode: true` enables a set of input tests designed to help with your action setup. The tests will run instead of the action, and they will verify the following things:

- Does the `target_sync_branch` exist in the target repo?
- Does the `upstream_sync_repo` exist?
- Does the `upstream_sync_branch` exist in the upstream repo?
- Are you authorized to access the upstream repo?
    - If private, does `upstream_repo_access_token` provide access?
- Are git user/email/pull configuration successful? And do they correctly reset?

If you have any failed tests, your action input values are likely incorrect or something is missing in your setup. Running test mode before deployment can help avoid several issues. See [setup notes]() for help configuring the action.

Suggestions for more tests are welcome! Please [open an issue](https://github.com/aormsby/Fork-Sync-With-Upstream-action/issues) to share your ideas.

## v2.4

- Keep a single branch up to date with the latest commits from a branch on a remote repo
- Include a token to sync commits from a private upstream repo (HTTPS auth only)
- Custom configuration for git command options throughout the process - checkout, pull, push, log, etc.
- Custom settings options for git config - user, email, and pull settings - used during the action and reset when the step is complete

After v2.4, no further work will be done for v2. All future updates will be for v3 and higher.

# Configuration

## Input Variables (v3)

### Core Use

| Name                       |     Required?      | Default | Example                                  |
| -------------------------- | :----------------: | ------- | ---------------------------------------- |
| target_sync_branch         | :white_check_mark: |         | 'master', 'main', 'my-branch'            |
| target_repo_token          | :white_check_mark: |         | ${{ secrets.GITHUB_TOKEN }}              |
| upstream_repo_access_token |                    |         | ${{ secrets.NAME_OF_TOKEN }}             |
| upstream_sync_repo         | :white_check_mark: |         | 'aormsby/Fork-Sync-With-Upstream-action' |
| upstream_sync_branch       | :white_check_mark: |         | 'master', 'main', 'my-branch'            |
| test_mode                  |                    | false   | true / false                             |

**Important:** `target_repo_token` must always be passed with `${{ secrets.GITHUB_TOKEN }}` as its value. See [setup notes]() below for details.

### Advanced Use

| Name                        | Required? | Default                     | Example                    |
| --------------------------- | :-------: | --------------------------- | -------------------------- |
| target_branch_checkout_args |           |                             | '--recurse-submodules'     |
| git_log_format_args         |           | '--pretty=oneline'          | '--graph --pretty=oneline' |
| upstream_pull_args          |           |                             | '--ff-only --tags'         |
| target_branch_push_args     |           |                             | '--force'                  |
| git_config_user             |           | 'GH Action - Upstream Sync' |                            |
| git_config_email            |           | 'action@github.com'         |                            |
| git_config_pull_rebase      |           | 'false'                     |                            |

## Input Change Table (v2 -> v3)

| v2                     | v3                          |
| ---------------------- | --------------------------- |
| github_token           | upstream_repo_access_token  |
| upstream_repository    | upstream_sync_repo          |
| upstream_branch        | upstream_sync_branch        |
| target_branch          | target_sync_branch          |
| git_checkout_args      | target_branch_checkout_args |
| git_push_args          | target_branch_push_args     |
| git_fetch_args         | **\<removed\>**             |
| git_pull_args          | upstream_pull_args          |
| git_user               | git_config_user             |
| git_email              | git_config_email            |
| git_pull_rebase_config | git_config_pull_rebase      |

## Output Variables

| Name            | Output     | Description |
| --------------- | ---------- | ----------- |
| has_new_commits | true/false | Outputs true if new commits were found in the remote repo, false if target repo already has the latest updates. |

The syntax for checking outputs in workflows is very specific. If you have syntax, your output checks won't work as expected. Please note the different ways to access and compare output values in these samples--

```yaml
    - name: New commits found
      if: steps.sync.outputs.has_new_commits == 'true'
      run: echo "New commits were found to sync."
    
    - name: No new commits
      if: steps.sync.outputs.has_new_commits == 'false'
      run: echo "There were no new commits."
      
    - name: Show value of 'has_new_commits'
      run: echo ${{ steps.sync.outputs.has_new_commits }}
```

New outputs can be added on request. Please [open an issue](https://github.com/aormsby/Fork-Sync-With-Upstream-action/issues) describing your needs, and we can work out a good solution.

## Setup Notes

Most of the sync action setup is pretty straightforward, but there have been some issues raised in the past that I wanted to address - especially syncing between private repos. These notes cover working with the Github checkout action, setup for public and private repos, and examples of using the advanced input vars for specific sync situations.

### Public & Private Upstream Repos

In my [sample workflow](), I use Github's [actions/checkout]() action as the first step in order to quickly check out the target repo. Unless you have a custom checkout step in place, it's pretty likely you'll be using this same action.

If your upstream repo is **public**, you can use a rather simple setup for checkout.

```yaml
- name: Checkout target repo
  uses: actions/checkout@v2
  with:
    ref:  my-target-branch
```

Setting the `ref` input to the same value your `target_sync_branch` will check out that branch at its head, and you can be confident you have the right branch checked out for your work. The sync action still tries to check out the branch, but you're already on it. No trouble.

Now, let's say you want the checkout step to check out a different branch because your workflow includes work beyond just the upstream sync. For example, you set `ref: main` and later `target_sync_branch: my-target-branch`. Well, the sync action will try to check out your target branch and fail. Why?? Because the checkout action didn't pull the refs to your target branch!

We can solve this by adding `fetch-depth: 0` to the checkout step beneath the ref. Instead of checking out only the head of the specified branch, this will fetch all history for all branches and tags, which includes the target branch you want.

> **Caution:** Fetching all history is probably slow and undesirable for very large repos. Use this option wisely.

As long as your upstream repos are public, this is all you need to know about checkout.

**For private upstream repos** you'll need to **modify checkout** and **include a private repo token*. Not knowing to modify the checkout step is a big blocker for many users successfully syncing with private repos, mostly because the docs for checkout options aren't as clear as they could be.

The problem comes from the `persist-credentials` option. It's set to true by default - which is normally fine - but it's a problem for the sync action. The URL for the upstream repo is set using the auth token passed into `upstream_repo_access_token`, and you would expect that to give you access. But because the checkout step persists the target repo's auth token throughout the workflow, the action runner tries to use it for _everything_, which means upstream access always fails.

To fix this, you have to set `persist-credentials: false` in the checkout step.

```yaml
  with:
    ref:  my-target-branch
    persist-credentials: false
```

> Setting this input also works when using public repos, but it's not strictly necessary.

Now that you've done this, your target repo credentials won't persist after checkout. If you were wondering why the sync action requires you to set `target_repo_token: ${{ secrets.GITHUB_TOKEN }}`, this is why! When the action pushes the synced commits later, it needs authorization to do it. So I made it a requirement to avoid confusion.

> **Pro Tip:** The new Test Mode in v3 will help you verify that your setup is correct! If there are any issues in the checkout or sync action configurations, the tests will suggest which input values to check to solve the problem. Super useful!

### Scenarios for Advanced Input

Some of you have specific syncing needs that aren't covered by default settings, so here's a running list of option configs to help figure things out. These are things that other devs have asked about previously, and if you know of any other great configurations for specific use cases, please share them!

#### When you want to sync with an active working branch

This sync action will not handle merging commit conflicts for you. That's your mess to figure out. However, you _can_ do basic conflict selection between 'theirs' or 'ours' using the `git_pull_args` input. Be careful with the results.

To overwrite and keep the upstream repo commits => `git_pull_args: '-s recursive -XTheirs'`
To overwrite and keep the target repo commits => `git_pull_args: '-s recursive -XOurs'`

#### When your target and upstream branches don't share a common ancestor

This will allow divergent histories to be merged, but results may not be as expected. Your mileage may vary here.

Set => `git_pull_args: '--allow-unrelated-histories'`

## Possible Upcoming Features

- **SSH Auth:** The action currently uses HTTPS auth. It would be a bit of work to figure out adding SSH, but if there's a need for it then I'm open to it. Discuss in issue #xxx.
- **Local Mode:** It could be handy to run this action locally on your machine. It's probably close to functional. already, but I'm unsure what special considerations must be made. Discuss in issue #xxx.
