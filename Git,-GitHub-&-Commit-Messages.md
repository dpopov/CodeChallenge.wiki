# Setup

The first thing you want to do is to check out Onsite from GitHub.

`git clone git@github.com:dpopov/CodeChallenge.git`

We work with a [git-flow](http://nvie.com/posts/a-successful-git-branching-model/)-ish kind of branching system, we never commit directly to either **master** or **development**.

* **master** - the branch that reflects the current shipping state
* **development** - the branch for the next big thing™️
* **bugfix branches** - are branched from master
* **feature branches** - are branched from development

For guidance on how to name your branches, take a look at our [[Branch Naming Convention]].

As soon as you have pushed your branch, open a new *Pull Request* on GitHub, give it a descriptive title (e.g. "Add Support for magical new feature"), assign the label *Work In Progress* and fill out the pull request template. Pull Requests should be created as early as possible and not at the end, when the branch is already ready. That way it is easier to follow the process and give feedback.

# Commits & Commit Messages

Commits act as documentation, commit as often as possible and as little code as possible. Every change should go in its own commit.

Commit Messages should describe the change in *Present Tense* and be descriptive. Always take in mind that commit messages should be understandable even years from now, without any additional context.

Examples for useful commit messages:
* *Add failing Unit Tests for new magical feature*
