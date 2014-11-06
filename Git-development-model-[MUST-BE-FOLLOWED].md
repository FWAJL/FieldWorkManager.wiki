### Intro
Read this before you start any coding: http://nvie.com/posts/a-successful-git-branching-model/

### Steps for a feature branch
To create the feature branch, please follow the work flow below:

- git checkout -b f-{task designation or milestone title}
- do your coding
- git add -A
- git commit -m "Issue#ID" -m "Comment #1" -m "Comment #2" -m ...
On the first push on this branch, you need to run this instead of just git push: 
- git push --set-upstream origin f-{task designation or milestone title}

After that, just do git push and you are good.

If you are working with someone else on that task or milestone, make sure to:
- git pull (retrieve updates if any)

