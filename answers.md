## Part 3, Task 1

Commands:
```bash
git init -b main
git config user.name "Muhammad Siddiqui"
git config user.email "muhammadsiddiqui1410@gmail.com"
git config user.name
git config user.email
mkdir scripts screenshots tips
```

Output:
```
Initialized empty Git repository in /mnt/d/8_Semester/Devops/assignement-01/.git/
Muhammad Siddiqui
muhammadsiddiqui1410@gmail.com
```

![Part 3 Task 1](screenshots/part-03-task-01.png)

Explanation:
Maine folder mein `git init -b main` se Git repository banayi jiski default branch `main` hai. Phir `git config` se apna naam aur email set kiya, taake har commit par mera author naam dikhe. Dobara `git config user.name` aur `user.email` chala kar confirm kiya ke dono sahi save hue.

## Part 3, Task 2

Commands:
```bash
touch README.md answers.md
printf '*.log\ntmp/\n.env\n' > .gitignore
printf 'INFO test\n' > server.log
mkdir tmp && echo "temp" > tmp/file.txt
echo "SECRET=123" > .env
git status
git add .
git commit -m "add README, answers and gitignore"
git status
```

Output:
```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        README.md
        answers.md

nothing added to commit but untracked files present (use "git add" to track)

[main (root-commit) 3f3986b] add README, answers and gitignore
 3 files changed, 3 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 answers.md

On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   README.md

no changes added to commit
```

![Part 3 Task 2](screenshots/part-03-task-02.png)

Explanation:
`.gitignore` mein `*.log`, `tmp/` aur `.env` likhe hain, is liye `server.log`, `tmp/file.txt` aur `.env` `git status` mein nahi aaye aur commit mein bhi nahi gaye. Sirf `.gitignore`, `README.md` aur `answers.md` stage hue aur commit hue.


## Part 3, Task 3

Commands:
```bash
echo "# DevOps Assignment 1" >> README.md
git status
git add README.md
git status
git commit -m "Update README with title"
```

![Part 3 Task 3](screenshots/part-03-task-03.png)

Output:
```
In above picture i had just modifythe README.md and then run the command which will provide in assignment and thats the output.

```

Explanation:
1. README.md edit karne ke baad `git status` ne file ko "Changes not staged for commit" mein dikhaya. Yani change abhi sirf **working directory** mein hai, Git ne use commit ke liye select nahi kiya.
2. `git add README.md` ke baad `git status` mein file "Changes to be committed" mein aa gayi. Ab change **staging area** mein hai, yani agle commit mein jayega.
3. `git commit` ke baad change ka snapshot Git ki history mein save ho gaya. Ab change **repository** mein hai, aur `git status` clean dikhata hai.


![Part 3 Task 3](screenshots/part-03-task-03-b.png)
Explanation:
Maine `ssh-keygen -t ed25519` se SSH key pair banaya.
Isse do files bani: `id_ed25519` (private key, ye sirf mere paas rehti hai) aur `id_ed25519.pub` (public key). 
`cat` se public key dikhayi aur usay GitHub ki Settings, SSH keys mein add kiya.
Ab GitHub mujhe is key se pehchanta hai, to push karte waqt password nahi poochta.



## Part 3, Task 4

Commands:
```bash
ssh-keygen -t ed25519 -C "muhammadsiddiqui1410@gmail.com"
cat ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```

Output:
```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/muhammad/.ssh/id_ed25519):
/home/muhammad/.ssh/id_ed25519 already exists.
Overwrite (y/n)? y
Enter passphrase for "/home/muhammad/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/muhammad/.ssh/id_ed25519
Your public key has been saved in /home/muhammad/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:vokk+X0y4YYymJs4Vgb05+gWZml9UTCYx70MtSy68eA muhammadsiddiqui1410@gmail.com
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMeycTTAJTDB2ZHLipmKQddYtL66jrVDC43Hf7HANXYR muhammadsiddiqui1410@gmail.com
Hi Muhammadsiddiqui07! You've successfully authenticated, but GitHub does not provide shell access.
```

[Part 3 Task 4 SSH key](screenshots/part-03-task-03-b.png) 
[Part 3 Task 4 SSH key](screenshots/part-03-task-04.png) 

Commands:
```bash
git remote add origin https://github.com/Muhammadsiddiqui07/DevOps_Assignment-01.git
git push -u origin main
git remote set-url origin git@github.com:Muhammadsiddiqui07/DevOps_Assignment-01.git
git remote -v
git push -u origin main
git log --oneline
```

Output:
```
Username for 'https://github.com': Muhammad Siddiqui
Password for 'https://Muhammad%20Siddiqui@github.com':
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/Muhammadsiddiqui07/DevOps_Assignment-01.git/'
origin  git@github.com:Muhammadsiddiqui07/DevOps_Assignment-01.git (fetch)
origin  git@github.com:Muhammadsiddiqui07/DevOps_Assignment-01.git (push)
Enumerating objects: 20, done.
Counting objects: 100% (20/20), done.
Delta compression using up to 12 threads
Compressing objects: 100% (17/17), done.
Writing objects: 100% (20/20), 1.15 MiB | 5.90 MiB/s, done.
Total 20 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), done.
To github.com:Muhammadsiddiqui07/DevOps_Assignment-01.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
(yahan apna latest git log --oneline ka real output, 4+ commits)
```

Explanation:
SSH key kyun banayi, pehla HTTPS push kyun fail hua, set-url se SSH par kyun badla, aur origin / -u ka matlab


### Part 4, Task 1 

[part4, Task1](screenshots/part-4,%20task1.png)

commands:
```bash
git switch -c add-notes
echo "# Notes" > notes.md
git add notes.md
git commit -m "Add notes.md"
echo "DevOps = Dev + Ops" >> notes.md
git add notes.md
git commit -m "Edit notes.md"
git switch main
git merge add-notes
git branch -d add-notes
git log --oneline --graph
git push
```

Output:
-Switched to a new branch 'add-notes'
-[add-notes 83a4879] Add notes.md
 1 file changed, 1 insertion(+)
 create mode 100644 notes.md
-[add-notes 489802c] Edit notes.md
 1 file changed, 1 insertion(+)
-M       answers.md
Switched to branch 'main'
Your branch is up to date with 'origin/main'
-Updating 2791976..489802c
Fast-forward
 notes.md | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 notes.md
-Deleted branch add-notes (was 489802c).
-* 489802c (HEAD -> main) Edit notes.md
* 83a4879 Add notes.md
* 2791976 (origin/main) Update README with course name
* 9ec901a Add README description
* e5c8c91 Add Part 3 tasks 1-4 answers
* fe1d94e Update README with title
* 3f3986b add README, answers and gitignore
-Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 12 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 565 bytes | 40.00 KiB/s, done.
Total 6 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 1 local object.
To github.com:Muhammadsiddiqui07/DevOps_Assignment-01.git
   2791976..489802c  main -> main

```

Explanation:
main par branch banne ke baad koi naya commit nahi hua tha, isliye Git ne bas main ka pointer aage badha diya, naya merge commit nahi bana
```

### Part 4. Task 2
