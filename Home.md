Welcome to the RaidCore wiki!

As we are many to develop this AddOn, few common rules and tips have been set to improve us relations.

# Git #

If you don't known GIT tool, and you have some time, you have the official documentation which is http://git-scm.com/doc

Or, if you have already worked with CVS or SVN, an important feature in git is the command **rebase**.
With old tools, when 2 persons who work together need to merge their work. The **merge** could means some conflicts more or less difficult to resolve.

- With **merge** command, you will resolve all conflicts in same time with the HEAD of both branch.

- With **rebase** command, you will resolve conflicts commit after commit, and as your commits are smaller than your branch, Git could probably resolve it itself. In other words, with git rebase, conflict is smaller and easier to resolve.
  Another advantage of **rebase** command is to have a linear history, which is useful to find which commit have created the regression by dichotomy.

So with linux, or with a "git Bash" under windows. You can use this commands:
```zsh
git stash # only if have some work not committed
git fetch # Refresh you local database
git rebase origin/master master # Resynchronize your local tag
git rebase master YOUR_BRANCH # Follow git instructions

# when you have a conflit:
#  - resolve it with your editor
#  - git add your_file_resolved
#  - git rebase --continue

# At the end, when the rebase is done.
git stash pop
```
About git rebase : http://git-scm.com/docs/git-rebase

# Coding style #

An example is better than a long discour, so:

```lua
--[[
-- Header of my lua file (example). 
--]]

-- MY is beautiful constant.
local MY_CONSTANT = "Avatus"

function MyClass:IsEnable(myGreatArray, enable)
  if enable then
    for _, entry in next, myGreatArray do
      local sName = entry.name
      if MY_CONSTANT == sName then
        Print("Hello World")
      end
    end
  end
end
```

In this project:
 - Tabulation are used,
 - Avoid to jump 2 empty lines,
 - Function and class have their first letter of words in upper case,
 - Variables have the first word in lower case and all others words with the first letter in upper case.