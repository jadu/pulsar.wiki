## Issue

When attempting to switch branches, you may receive the following error:

```
error: Your local changes to the following files would be overwritten by checkout:
       	fonts/_config.fonts.scss
Please, commit your changes or stash them before you can switch branches.
Aborting
```

## Cause

There are changes present within `develop` and `master`, which may prevent older branches from being checked out because they do not have specific Proxima Nova files ignored. These older branches need manually rebasing with `develop` before they can be successfully checked out.

## Solution

From the command line, and any branch, run the following command:

Fetch latest develop to your local develop

```
git fetch origin develop:develop
```

Rebase local develop onto the branch you're not able to checkout (eg: `target-branch`)

```
git rebase develop target-branch
```

You should get a merge conflict:

```
CONFLICT (content): Merge conflict in .gitignore
Failed to merge in the changes.
Patch failed at 0001 Add fonts to gitignore
The copy of the patch that failed is found in:
   /Users/stanton/Localhost/pulsar/.git/rebase-apply/patch
```

Replace your own `.gitignore` with the one from `develop`

```
git checkout --theirs .gitignore; git add .gitignore;
```

Continue the rebase

```
git rebase --continue
```

You should now be able to successfully check out the target branch.
