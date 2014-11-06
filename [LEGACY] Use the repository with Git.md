--------------------------------
### Pushing update to repository
--------------------------------
Always push the updates on the Development branch and notify me (j.litzler@fieldworkassistant.net) when you do.
Provide the details of the updates and a detailed test plan.
Helpers to push updates:

### Git helpers
To setup the application, you need to do:
- git clone https://github.com/FWAJL/FieldWorkAssistantMVC.git
- cd FieldWorkAssistantMVC
- git checkout Development (select the Development branch to work on)
- git branch

On the last command, you should see:

Development (with a * prefixing)
master

By the following command, you should see that you have the latest code:
- git status

Before doing any work, make sure to do:
- git pull

Sometimes, it'll ask to add a commet after merge and will open the VM Editor in Terminal. To exit it, just do:
- :wq then Enter.

To push updates, use the following in order:

- git status
- git add -A 
- git status 
- git commit -m "[Name of the GitHub issue]" -m "Issue#[IssueId]" -m "Some additional message if you need" (be as explicit as possible, the last part is not mandatory but appreciated)
- git push (login required) 
- git tag v[Major].[Minor].[NewPush] (*see note below) 
- git push --tags (login required)

*NB: Read this first: http://semver.org/
Every push you do in a day (recommended to push your working code at least once a day to avoid conflicts), please increment the PATCH number (last digit in version number). We then discuss when to increment the Minor and Major values.

Setting your branch to exactly match the remote branch can be done in two steps:

- git fetch origin
- git reset --hard origin/master

If you want to save your current branch's state before doing this (just in case), you can do:

- git commit -a -m "Saving my work, just in case"
- git branch my-saved-work

See here for more info: http://stackoverflow.com/questions/1628088/how-to-reset-my-local-repository-to-be-just-like-the-remote-repository-head

### Branching
When you are working on a task or several tasks of the same milestone, you need to create a branch for the work you'll do.
It will create a mirror of the DEV branch on which you'll do changes.

git switch