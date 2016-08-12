* http://robertheaton.com/2015/10/26/why-and-how-to-make-smaller-pull-requests/
* http://blogs.atlassian.com/2016/07/written-unwritten-guide-pull-requests/
* https://slack.engineering/on-empathy-pull-requests-979e4257d158#.e4suwzwee

* make PRs smaller
* make PRs focused
* write useful descriptions, commit messages
* help reviewers by providing additional info, context; link materials

> Good pull requests are an act of empathy, for both the author and reviewer.

### Smaller pull requests

> Your reviewer can actually understand the change you are proposing and suggest meaningful design alternatives. You can respond to them, ship, and start on the next chunk.

### Stacked pull requests

* http://graysonkoonce.com/stacked-pull-requests-keeping-github-diffs-small/
* integration branch in upstream, PR from that (merge to master)
* stack other branches/PRs on top of integration branches
* can be reviewed separately
* changes can be rebased onto dependent branches (rebasing is sometimes frustrating)
* in the end, merge all from back to front, then merge first branch to master

Example:
* branch1 based on master
* branch2 based on branch1