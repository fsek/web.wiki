### This guide assumes you have the system installed locally. If not, head [here](https://github.com/fsek/web/wiki).


## Complete workflow
These steps describe going from an idea, implementing it and then adding it to the live website.

### 1. Create a new branch: git checkout -b new-branch
This step ensures your changes won't interfere with the main branch of the website. When on your own branch you can change stuff without worrying about accidentally affecting the website.
### 2. Perform some changes
### 3. Prepare to upload changes: git add [FILENAME] [-FLAG]
This command tells git that you are finished editing your files. The FLAG is optional and is useful if you want to add all changed files. If that is the case omit FILENAME and use **A** as flag.
### 4. Group changes and describe them: git commit [-m "message"]
Try to write a descriptive message to ensure changes make sense to any collaborator. If you write only **git commit** git will use a text editor where you can write your commit message. This allows multiline messages which can be useful.
### 5. Head to the master branch to ensure you have the latest version of the website: git checkout master
It's important to get the latest version to check if your changes interfere with any other changes.
### 6. Fetch changes: git pull
Downloads the latest version from GitHub. If no changes were downloaded go to step 11.
### 7. Return to your branch: git checkout [YOUR BRANCH]
### 8. Combine the changes to master with yours: git rebase master
Before adding the changes to the live website it's important to combine them with other changes. Doing this ensures no complication arises when later adding your changes. You will most likely get an "error" message saying your changes could not automatically be merged. If that is not the case then go to step 11.
### 9. Solve conflicts by doing any of the steps below
* Edit each conflicting file and choose the changes you want
### 10. Lös konflikter genom att gå igenom manuellt eller kör kommandot: git checkout XXX – [filnamn]
### XXX = ours för att ta filen från den andra branchen
### XXX = theirs för att ha kvar filen
### 11. Fortsätt med sammanfogningen (om det inte går fortsätt med steg 10): git rebase --continue
### 12. Skicka filer till branchen på remote: git push (-fu om det inte fungerar)
### 13. Gå in på github och skapa en pull request där du beskriver vad du gjort och gör eventuella ändringar som bottar och personer föreslår.
