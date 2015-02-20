We can find the livejournal data here on mercury: `/var/local/destress/lj-annex/data/events`

It's managed with git annex. This means you can make a git clone of the /var/local/destress/lj-annex (which is also a "regular" git repo). You can do this by providing this remote: `<yourname>@mercury...:/var/local/destress/lj-annex`. Once that's done, if you want to use git annex, type `git annex init <name>` in your clone, the name will be a unique identifier that is scoped only to that clone. Git annex will automatically grab data from any remote it has access to. All you do when you want a specific file is `git annex get <filename>`. More info [here](https://git-annex.branchable.com/).

