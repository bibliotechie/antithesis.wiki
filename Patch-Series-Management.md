The Antithesis server is managed as a downstream set of modifications to the upstream [Amusewiki server](https://github.com/melmothx/amusewiki). This means that rather than being a true fork with our own independent commit history, we maintain the project as a series of patches that we apply to the latest release of Amusewiki when it comes out.

There are two ways these patches are managed: git commits, and pull requests. We try to keep all patches as git commits applied to the end of the upstream [release tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging), on our own branch forked from that release (e.g., for Amusewiki 2.452, we have a branch, with all the patches we applied to that release, named `antithesis-2.452`, which is forked from the `v_2.453` Amusewiki tag). For a commit to be included in this series, it must be added via a pull request, which will contain a set of related commits. We maintain the connection between the actual commits and their respective pull requests by always using a merge commit that gives the pull request number (and name). This means that even a PR with a single commit will be applied as two commits: the commit itself, and the merge commit for that PR.

When a new upstream release happens, we [rebase](https://git-scm.com/book/en/v2/Git-Branching-Rebasing) the current patch series onto it. This can be done by using the following commands, which use an upgrade from Amusewiki 2.452 to Amusewiki 2.453 (and remote names "upstream" and "origin") as an example:
```
# update our local copy of master, and fetch new release tags
git checkout master && git pull upstream master && git fetch upstream
# create a 2.453 branch, forked from our 2.452 branch
git checkout -b antithesis-2.453 antithesis-2.452
# rebase patches and merges onto the upstream v_2.453 release tag
git rebase --preserve-merges v_2.453
# push our new branch to this git repo
git push -u origin antithesis-2.453
```
At least for now, this will usually apply cleanly. In the event it doesn't apply cleanly, a merge change should only be made to address the conflict if it is simple and obvious to do so. Otherwise, the commits of that PR should be skipped, and a new PR filed (one that potentially cherry picks commits from the original PR). Additionally, if there are lots of commits on the same code from separate PRs, it will sometimes make sense to refactor and combine them into a single PR, which should reference the original PRs it is combining (e.g., a PR to add a feature and a PR to fix a bug in that feature should be combined at the next release).