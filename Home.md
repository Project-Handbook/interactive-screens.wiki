Welcome to the interactive-screens wiki!

If there is something missing here is the rest; https://git-scm.com

# Git terminology
## Branch
Parallell version/copy of a code base.

## Commit
Code changes, can involve as many changes to as many files as possible. Try to keep it to a 'minimal' whenever it makes sense.

## Push
Updates remote refs using local refs, while sending objects necessary to complete the given refs.

## Pull
Incorporates changes from a remote repository into the current branch. In its default mode, git pull is shorthand for git fetch followed by git merge FETCH_HEAD.

More precisely, git pull runs git fetch with the given parameters and calls git merge to merge the retrieved branch heads into the current branch. With --rebase, it runs git rebase instead of git merge.

## Checkout
Updates files in the working tree to match the version in the index or the specified tree. If no paths are given, git checkout will also update HEAD to set the specified branch as the current branch.

## Fetch
Fetch branches and/or tags (collectively, "refs") from one or more other repositories, along with the objects necessary to complete their histories. 

## HEAD
This is a confusing part of Git. Skip to keep your sanity. Too late, it's gone. 
The HEAD is basically a pointer to the most recent commit. This pointer can be moved and thus 'rewind' time and commits. This is mostly how you would undo a commit because you committed something weird.

## .gitignore
A file which contains some kind of REGEX hybrid that describes all the files that Git will ignore, hence the name.

## Merge request/Pull request
When you want to 'merge' (read: add) your commits to other branch (probably development) you create a merge/pull request. You then message the team and let everyone check it out. If it passes the tests and there is no conflict it's ready to merge!

If there are conflicts, you need to resolve them. This is typically done with a text editor where you open up the file and choose which part of the conflicting changes you want.

Here is how a conflic will look like;
swift```
HEAD ===> 
func thisIsAFunction(argument: Int) -> Int {
   return 0
}
development =========
func thisIsAFunction(argument: Double) -> Double {
   return 0.0
}```

The HEAD part is where YOUR current head is. The 'development' (or whatever name the remote origin branch is) is the code that exists in the branch that you want to push to.

Resolve = Remove the part that you DO NOT want.

# Typical Git workflows
1. Clone the repository you want; _ git clone [URL TO THE REPO] _
2. Create your new fancy branch; _ git branch [NAME OF YOUR FANCY BRANCH]_
3. Do your fancy changes.
4. ???
5. Add all the files that you want to commit in to a single commit; _git add [FILEPATH TO FILE]_ 
6. Commit; _git commit -m "[YOUR FANCY MESSAGE HERE]"
7. Redo from step 5 untill there are no more changes.
8. Push your changes to your branch in the repo; _git push_
9. Make a merge request, on Github/a GUI app *OR* _git merge [TARGET BRANCH HERE]_ (merges your branch with the target)

# Useful Git commands

# git add --all
Adds all changed files to the current staging area.
