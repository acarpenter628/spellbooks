FF without checkout:
 - git fetch <remote> <remote_branch>:<local_branch>
 - FF to a remote branch:  git fetch origin develop:develop
 - FF to a local branch:  git fetch . feature:main
    - Updates main to feature

Worktree:
   git worktree add [path] [branch]

Undo:
- Undo the last commit and discard the changes completely:
   - git reset --hard HEAD~1
- Undo the last commit (remove it from your history), but keep the changes from that commit in the working copy
   - git reset HEAD~1 
- Reset to remote:
   - git reset --hard origin/<branch-name>
- History preserving, undo a previous commit
   - git revert -n <sha>

Log:
- git log [optional branch name] [optional file/path]
Tags:
- See all:
   - git tag --merged <branch_name> --sort=-creatordate
- Only most recent:
   - git describe --tags


Diff:
- See the diffs in a commit:
   - git show <sha>
      - For merge:
      - git show --first-parent <commit-hash>
- git diff --staged
   - diff staged vs repo
- git diff stash@{1}
   - diff stash vs working copy
- different branch/sha:
   - diff [branch/sha] -- [file/path]
- Ignore whitespace
   - git diff -w
- exclude certain filetypes / folders
   - git diff -- ':!*.out' ':!*/folder/*'
- only show changes in this branch (like a PR)
   - git diff --merge-base <main-branch>


rebase:
- Move my PR:
   - git rebase --onto origin/[new_base] [old_base]
      - -i to pick which commits I want to pull in, useful if I've merged in someone else's that's then fallen off

Merging:
- git merge --squash <branchname>
   - pull branch into staging area
   - does stage, but doesn't commit
- git merge --no-commit <branchname>
   - Merge without committing.
- Cherry pick without committing :
   - git cherry-pick -n <HASH>
- Pull changes if you're already mid merge (in conflicted state):
   - git checkout --theirs .
   - or git checkout --ours .

Stash:
- restore stashed modification but do not remove from stash list
   - git stash apply n	
      - (n specifies stash number, default is 0 which is most recent stash)
- remove stashed state from stash list but don't apply
   - git stash drop n	
- clear stash list
   - git stash clear	


Remove unversioned files:  
- git clean -fd
   - -n for dry run
   - -i for interactive
      - Not 100% sure how this works, I thought i was creating a list to clean, but maybe it was to save?

Remove from repo without deleting:
- File:  git rm -f --cached  folder/derp.txt
- Folder:  git rm -f -r --cached  folder/subfolder/


Branch with sorting: (I think I put one of these in my gitconfig?)
- git branch -v --sort=-committerdate  # DESC
- git branch -v --sort=committerdate  # ASC
