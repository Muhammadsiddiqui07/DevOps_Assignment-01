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


## Part 3, Task 4

commands:
```bash
ssh-keygen -t ed25519 -C "muhammadsiddiqui1410@gmail.com"
```
Output:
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
The key's randomart image is:
+--[ED25519 256]--+
|      +o+.       |
| .   o +oo.      |
|. .   ..+o.      |
| . . ....o       |
|  . *+  S        |
|   X.+=o.        |
|  Bo+Eo+..       |
|.oo+o+.o=o.      |
|o.+. oo.++       |
+----[SHA256]-----+

```

command:
```bash
cat ~/.ssh/id_ed25519.pub
```
Output:
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMeycTTAJTDB2ZHLipmKQddYtL66jrVDC43Hf7HANXYR muhammadsiddiqui1410@gmail.com

```
command:
```bash
 ssh -T git@github.com
```
Output:
Hi Muhammadsiddiqui07! You've successfully authenticated, but GitHub does not provide shell access.

Command:
```bash
git log --oneline
```
Output:
fe1d94e (HEAD -> main) Update README with title
3f3986b add README, answers and gitignore

```

![Part 3 Task 3](screenshots/part-03-task-03-b.png)
Explanation:
Maine `ssh-keygen -t ed25519` se SSH key pair banaya.
Isse do files bani: `id_ed25519` (private key, ye sirf mere paas rehti hai) aur `id_ed25519.pub` (public key). 
`cat` se public key dikhayi aur usay GitHub ki Settings, SSH keys mein add kiya.
Ab GitHub mujhe is key se pehchanta hai, to push karte waqt password nahi poochta.
