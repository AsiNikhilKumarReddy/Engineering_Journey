
To Configure Git Configurations : 

1. git config --global user.name "user_name" ( Need to use same username  when you create github account)
2. git config --global user.email "email@gmail.com" ( Need to use same email_id when you create github account)
3. git config --global --list ( To show the git configured username and email_id details) 


git status ( mainly used to show the status of the files either tracked , untracked)

when you use above command, if you find modified files that means git Git detected the change. The change has not been moved to the staged area yet.

If you find untracked files then that means, Git has discovered a new folder and Git has not yet started tracking it.

git diff file_name ( This tell the changes what we done recently by comparing with the previous version.)

fatal: unable to execute pager: less  ( Git is trying to display the output by using a program called less (a pager), but it cannot start it correctly. )  

1. git --no-pager diff README.md  ( Temporary solution ) or
2. git config --global pager.diff false ( Permanent solution )


git add README.md ( Git moved the file from the working directory to the staging area. <modified:   README.md> green colour (staged) )

git restore --staged <file>  ( if you want to unstage the file again then use this command )  after this command red colour ( unstaged )

PS C:\Users\User\OneDrive\Documents\Engineering_Journey> git log --oneline
error: cannot spawn less: Function not implemented
fatal: unable to execute pager 'less'

git --no-pager log --oneline

git branch ( To show current branch you are loacted in with * )
git branch feature_git_learning ( To create new branch )
git switch feature_git_learning ( To switch to different branch )

