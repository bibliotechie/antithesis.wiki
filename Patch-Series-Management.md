The Antithesis server is managed as a downstream set of modifications to the upstream [Amusewiki server](https://github.com/melmothx/amusewiki). This means that rather than being a true fork with our own independent commit history, we maintain the project as a series of patches that we apply to the latest release of Amusewiki when it comes out.

There are two ways these patches are managed: git commits, and pull requests. We try to keep all patches as git commits applied to the end of the upstream release branch. For a commit to be included in this series, it must be added via a pull request. We maintain the connection between the actual commits and their respective pull requests by always using a merge commit that gives the pull request number (and name).

When a new upstream release happens, we rebase the current patch series onto it. This can be done using the following commands, which use an upgrade from Amusewiki 2.452 to Amusewiki 2.453 (and remote names "upstream" and "origin") as an example:
```
git checkout master
git pull upstream master
git checkout -b antithesis-2.453 antithesis-2.452
git rebase --preserve-merges v_2.453
git push -u origin antithesis-2.453
```
At least for now, this will usually apply cleanly. In the event it doesn't apply cleanly, a merge change should only be made to address the conflict if it is simple and obvious to do so. Otherwise, the commits of that PR should be skipped, and a new PR filed (one that potentially cherry picks commits from the original PR).