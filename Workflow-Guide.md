This guide is meant as a simple introduction to the git workflow of the Revolv repository. It assumes a familiarity with git and GitHub.

# Branching Strategy
The image below will serve as a guideline for how we will conduct work in the repository. Most of the work will be in the develop branch. All pulls between branches will be facilitated through pull requests to allow for suitable code review. Once the pull request is reviewed, we will squash (combine all commits into one) and then merge the changes.
![](https://i.stack.imgur.com/tjJCt.png)
# Feature Branch Naming
The naming strategy will be as follows: `name/feature/short-desc`

`name` represents a your identifier as a contributor within the system. For example, `gqo` is the identifier I will use. This should be as short as possible while remaining unique. Remain consistent.

`feature` represents the part of the system you're working on. Examples of this include: `messagequeue`, `agentdomain`, `pointofsaleclient`, etc. Again, try to remain consistent. I suggest using the names of the directories as a guideline.

`short-desc` represents the what of your changes to said `feature`. I prefer long but unambiguous to short and mysterious. Words should be separated by hyphens - not spaces or underscores.

An example of this system would be `gqo/mysqldriver/possessing-and-marrying-functionality` where in I (`gqo`), am working on the `mysqldriver` storage feature, and, specifically, I'm working on extending the `possessing-and-marrying-functionality` of said feature.
# Labeling Strategy
I have blatantly ripped off the label strategy featured in [this](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63) article. 