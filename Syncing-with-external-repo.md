Request permission to collaborate to open source webchat - https://github.com/SAPConversationalAI/Webchat.git

Create a new branch on open source webchat. For example –  ‘fb_new_branch’
Clone master branch of internal webchat - https://github.wdf.sap.corp/ML-Leonardo/ML-CAI-webchat

all you have to do is add another remote on the internal webchat repo you have locally, and push on this remote.

1) For adding the remote (need to do it only once)
Let OS-webchat be the name of the remote
```
$ git remote add OS-webchat https://github.com/SAPConversationalAI/Webchat.git
```
2) Fetch the remote webchat contents
```
$ git fetch OS-webchat
```

3) Create a new local branch (test) from a OS-webchat’s remote branch (fb_new_branch):

```
git branch test OS-webchat/fb_new_branch
git checkout test
```

5) merge ML-CAI-Webchat master branch into test branch
```
git merge master
```

6) Update OS-webchat’s remote branch (fb_new_branch) from a local branch (test):

```
git push OS-webchat test:fb_new_branch
```

## Testing 

The above steps would have created a new branch 'fb_new_branch' on the opensource webchat which contains all the changes from internal webchat (ML-CAI-Webchat).

If any changes are required, incorporate them in this branch. (Like deleting the .xmake.cfg and vendor/node-sass. These are not required for opensource webchat)

Clone the opensource webchat repo and switch to the new branch 'fb_new_branch'. Test it using the steps specified in https://github.wdf.sap.corp/ML-Leonardo/ML-CAI-webchat/blob/master/README.md

## Update Change Log file

If any major features are added as part of the update, then increment the version number in package.json.
Also update the changelog.md file so that it reflects the new features which are added as part of the update.

## Create a PR for review

Now the new branch 'fb_new_branch' in the opensource webchat repo contains all the updates. Create a PR from this branch against the master branch to be reviewed.