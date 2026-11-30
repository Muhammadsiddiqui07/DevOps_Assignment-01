### Part 1, Task 1
Problem 1: Dev aur Ops ke beech wall (silos). Developers feature jaldi banate hain, Ops tab deploy karta hai jab marzi, aur release toot jaye to ek doosre ko blame karte hain.
Fix: DevOps mein dono teams ek shared responsibility lete hain ("you build it, you run it"), saath planning aur monitoring karte hain, blame ki jagah blameless culture.

Problem 2: Bohat badi, kam frequent releases (3 mahine mein ek). Ek baar mein bohat saare changes jate hain, isliye risk zyada hota hai, bug dhoondna mushkil, aur feature users tak der se pohanchta hai.
Fix: CI/CD pipeline se automated build, test aur deploy, taake chhote changes roz ya hafte mein release hon. Chhota change = kam risk, jaldi feedback, aasan rollback.

### Part 1, Task 2
1   Plan	GitHub Issues
2	Code	Git / VS Code
3	Build	npm / Maven (ya GitHub Actions)
4	Test	Jest / Selenium
5	Release	GitHub Actions
6	Deploy	Docker / Ansible
7	Operate	systemd / Kubernetes
8	Monitor	Prometheus / Grafana

### Part 1, Task 3
Culture: team mein blameless retrospective rakho, har sprint ke baad bina kisi ko blame kiye seekho.
Automation: GitHub Actions se har push par automatic test chalao.
Lean: kaam chhote tasks mein todo, GitHub Projects board par WIP limit rakho.
Measurement: commits, build time aur failed builds track karo (deployment frequency gino).
Sharing: README aur wiki mein setup steps likho, aur code review mein knowledge share karo.

### Part 1, Task 4

(a) DORA metrics:

Speed: Deployment Frequency, Lead Time for Changes
Stability: Change Failure Rate, Time to Restore Service (MTTR)

(b) Three Ways:

Automated test jo push ko minutes mein fail kare: Feedback
Outage ke baad blameless review: Continual learning
Roz chhote changes release karna: Flow


### Part 2,Task 1
Commands:
```bash
mkdir -p ~/assignment/linux/data/reports ~/assignment/linux/data/archive
ls -R ~/assignment/linux
```
Output:
/home/muhammad/assignment/linux:
data

/home/muhammad/assignment/linux/data:
archive  reports

/home/muhammad/assignment/linux/data/archive:

/home/muhammad/assignment/linux/data/reports:

Explanation:
mkdir -p zaroorat ke hisaab se saari parent directories (assignment, linux, data) bhi saath bana deta hai, aur agar pehle se maujood hon to error nahi deta. ls -R poora directory tree recursively dikhata hai


### Part 2, Task 2
[screenshot](screenshots/part2,%20task2.png)
commands:
```bash
cd ~/assignment/linux
touch report.txt run.sh
chmod 640 report.txt
chmod 754 run.sh
ls -l
```

Output:
total 4
drwxr-xr-x 4 muhammad muhammad 4096 Nov 30 17:16 data
-rw-r----- 1 muhammad muhammad    0 Nov 30 17:18 report.txt
-rwxr-xr-- 1 muhammad muhammad    0 Nov 30 17:18 run.sh
muhammad@SuperHydra97:~/assignment/linux$

Explanation:
Simple create report.txt and bash file or run.sh and give permission through chmod


### Part 2, Task 3

Commands:
```bash
cd ~/assignment/linux
printf 'INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n' > server.log
grep ERROR server.log | wc -l
grep WARN server.log | wc -l
grep ERROR server.log | grep disk
```
Output:
muhammad@SuperHydra97:~/assignment/linux$ printf 'INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n' > server.log
muhammad@SuperHydra97:~/assignment/linux$ grep ERROR server.log | wc -l
5
muhammad@SuperHydra97:~/assignment/linux$ grep WARN server.log | wc -l
2
muhammad@SuperHydra97:~/assignment/linux$ grep ERROR server.log | grep disk
ERROR disk full
ERROR disk full
ERROR disk full
muhammad@SuperHydra97:~/assignment/linux$

### Part 2, Task 4
Commands:
```bash
sleep 600 &
ps aux | grep "sleep 600"
kill <PID>
sleep 600 &
ps aux | grep "sleep 600"
kill -9 <PID>
ps aux | grep "sleep 600"
```

Output:
[screenshot](screenshots/part2.%20task4.png)

Explanation:
yaha 2 tarha ke process kill perform hoye ha ak normal kill or ak forcefull kill jisko -9 se dakha ja sakta ha.


### Part 2, Task 5
commands:
```bash
whoami
groups
sudo apt update
```

Output:
[screenshot](screenshots/part2,%20task5.png)

Explanation:
sudo har command ke liye alag se admin ijazat deta hai, aur command log hoti hai. Root login rehne par har galti (jaise galat rm) poore system par asar kar sakti hai, aur kisi ko pata bhi nahi chalta kisne kya kiya. Isliye single commands ke liye sudo safer hai.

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

[part4, task2](screenshots/part%204,%20task%202.png)

Commands:
```bash
echo "Hello from main" > greeting.txt
git add greeting.txt
git commit -m "Add greeting.txt"
git switch -c branch-a
echo "Hello from A" > greeting.txt
git commit -am "Change greeting to A"
git switch main
git switch -c branch-b
echo "Hello from B" > greeting.txt
git commit -am "Change greeting to B"
git switch main
git merge branch-a
git merge branch-b
cat greeting.txt
```

Output:
```
<<<<<<< HEAD
Hello from A
=======
Hello from B
>>>>>>> branch-b

```
Explanation:
branch-a aur branch-b ne ek hi file ki ek hi line ko alag alag tarah badla. Git ko nahi pata ke kaunsa greeting sahi hai, ya dono chahiye, ya kuch aur. Ye faisla insaan ko karna padta hai, isliye Git ne merge rok kar markers laga diye.

Solved Merged Conflict:
[solved conflict](screenshots/part4,%20task-2-a.png)

Explanation:
Simpley overwrite the conflict text and kept both the content and add space and split into different lines


### Part 4, Task 3
Commands:
```bash
cd ~
git clone git@github.com:Muhammadsiddiqui07/<partner-repo-name>.git
cd <partner-repo-name>
git switch -c add-muhammad-tip
mkdir tips
printf 'Tip 1: hello \nTip 2: Hi \nTip 3: Good night\n' > tips/muhammad.md
git add tips/muhammad.md
git commit -m "Add DevOps tips from Muhammad"
git push -u origin add-muhammad-tip
```

Explanation:
Explanation:
Is task mein ek partner ke sath pull request workflow karna tha. Mere paas is waqt partner available nahi tha, isliye maine sirf commands likhe hain aur unka maqsad samjha hai:

1. **Fork:** partner ki repo ko apne account mein copy karna, taake main original repo mein seedha change na karun.
2. **Clone:** apne fork ko local machine par laana (`git clone`).
3. **Branch:** `git switch -c add-muhammad-tip` se alag branch banayi, taake main branch safe rahe aur change alag track ho.
4. **Commit aur push:** `tips/muhammad.md` mein 3 DevOps tips likh kar commit kiya aur `git push -u origin add-muhammad-tip` se apne fork par bheja.
5. **Pull Request:** GitHub par fork ki branch se partner ki repo mein PR kholi, clear title aur description ke sath. PR ka matlab hai partner se kehna ke "mere changes review karke apni repo mein merge kar do".
6. **Review:** partner ki PR ke "Files changed" tab mein kisi specific line par comment kiya, ek aur comment kiya, phir Approve ya Request changes choose kiya. Approve par "Merge pull request" se changes main branch mein chale jate hain.

Note: partner na milne ki wajah se ye task live perform nahi hua, isliye PR links submit nahi kar saka. Ye baat maine instructor ko bhi bata di hai.

## Part 4, Task 4

Commands:
```bash
echo "Part 6 notes: scripts and cron" >> notes.md
git add notes.md
git commit -m "Add Part 6 notes. Closes #1"
git push
```

Output:
[output-ss](screenshots/part%204,%20task%204.png)

Issue link: https://github.com/Muhammadsiddiqui07/DevOps_Assignment-01/issues/1


### Part 5, Task 1

Commands:
```bash   
systemctl status apache2 --no-pager
sudo systemctl stop apache2
systemctl status apache2 --no-pager
systemctl is-active apache2
sudo systemctl start apache2
systemctl is-active apache2
sudo systemctl enable apache2
systemctl is-enabled apache2
sudo journalctl -u apache2 --since today --no-pager
```

Output:
[screenshot](screenshots/part5,%20task1.png)

Explanation:
Maine `apache2` install kiya, lekin pehli baar start karne par wo fail ho gaya, kyunke port 80 par pehle se `nginx` chal raha tha (`ss -tulpn | grep ':80 '` se pata chala). Maine `nginx` ko stop aur disable kiya, phir `apache2` start kiya aur status `active (running)` aaya.

Phir maine `systemctl stop apache2` se service band ki, aur `systemctl status` aur `systemctl is-active` se prove kiya ke wo `inactive` hai. Dobara `systemctl start apache2` se chalayi aur `is-active` mein `active` aaya. `systemctl enable apache2` ke baad `systemctl is-enabled apache2` ne `enabled` dikhaya, yani ab ye boot par khud start hogi. Aakhri mein `journalctl -u apache2 --since today` se sirf aaj ke log entries dekhe.

`systemctl start` aur `systemctl enable` mein farq: `start` service ko abhi chalata hai, lekin reboot ke baad wo dobara band ho sakti hai. `enable` service ko boot par automatic start hone ke liye set karta hai, lekin use usi waqt start nahi karta.


### Part 5, Task 2
commands:
```bash
export APP_ENV=staging
echo $APP_ENV
printenv APP_ENV
```

Output:
[screenshot](screenshots/part%205,%20Tasl%202.png)

Explanation:
`export APP_ENV=staging` se maine ek environment variable banaya. `echo $APP_ENV` aur `printenv APP_ENV` dono ne `staging` dikhaya, yani variable us terminal mein set hai. Jab maine naya terminal khola to wahan `echo $APP_ENV` ne khali line di aur `printenv APP_ENV` ne kuch print nahi kiya, kyunke `export` se variable sirf usi shell session (aur uske child processes) mein rehta hai, naya terminal alag shell hai jo ye variable inherit nahi karta. Variable ko permanent banane ke liye `~/.bashrc` file mein `export APP_ENV=staging` likhna hoga, phir `source ~/.bashrc` chalana hoga.


### Part 5, Task 3
Commands:
```bash
sudo apt install openssh-server -y
sudo systemctl start ssh
hostname -I
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_lab -C "lab-key"
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub muhammad@localhost
ssh -i ~/.ssh/id_ed25519_lab muhammad@localhost
exit
echo "hello" > ~/hello-from-muhammad.txt
scp -i ~/.ssh/id_ed25519_lab ~/hello-from-muhammad.txt muhammad@localhost:~/
cat ~/.ssh/authorized_keys
```

Output:
[screenshot](screenshots/part5,%20task%203.png)
[screenshot](screenshots/part%205,%20task%203-a.png)

Explanation:
id_ed25519_lab (bina .pub) private key hai aur sirf mere paas rehni chahiye. Agar koi aur le le to wo mere naam se un sab machines mein login kar sakta hai jahan meri public key lagi hai. Public key share karna safe hai.Partner available nahi tha, isliye maine ssh localhost use kiya


### Part 6, Task 1

Commands:
```bash
sudo systemctl start apache2
nano sys_report.sh
#yaha se bash file ki script ha 
#!/bin/bash
HOST=$(hostname)
TODAY=$(date +%Y-%m-%d)
echo "Hostname: $HOST"
echo "Date: $TODAY"
echo "User: $(whoami)"
echo "Disk usage of /:"
df -h /

chmod +x sys_report.sh
./sys_report.sh
```

Output:
[screenshot](screenshots/part6,%20task1.png)

Explanation:
phale sudo se systemctl start apache2 kia or phie bash file ain script likhi requirement jo th or phir usko chmod +x se executable banaya then output agaya jo screenshot main ha 

### Part 6, Task 2

Commands:
```bash
chmod +x backup_linux.sh
ls -l backup_linux.sh
./backup_linux.sh
echo $?
ls ~/assignment/backups
tar -tzf ~/assignment/backups/linux-*.tar.gz
chmod +x backup_linux.sh
ls -l backup_linux.sh
./backup_linux.sh
echo $?
ls ~/assignment/backups
tar -tzf ~/assignment/backups/linux-*.tar.gz
mv ~/assignment/linux ~/assignment/linux_old
./backup_linux.sh
echo $?
mv ~/assignment/linux_old ~/assignment/linux

#yaha se bash script ka code ha 
#!/bin/bash
SRC="$HOME/assignment/linux"
DEST="$HOME/assignment/backups"
STAMP=$(date +%Y-%m-%d-%H%M)

if [ ! -d "$SRC" ]; then
    echo "Error: source folder $SRC does not exist"
    exit 1
fi

mkdir -p "$DEST"
tar -czf "$DEST/linux-$STAMP.tar.gz" -C "$HOME/assignment" linux
echo "Backup created: $DEST/linux-$STAMP.tar.gz"
```

output:
[screenshot-1](screenshots/part%206,%20task%202.png)
[screenshot-2](screenshots/part6,%20task2-a.png)

Explanation:
script pehle check karti hai ke source folder maujood hai ya nahi (-d), nahi to error print karke exit 1 karti hai. mkdir -p backup folder banata hai agar missing ho, aur tar -czf timestamp wali compressed archive banata hai.


### Part 6, Task 3
Commands:
```bash
nano site_check.sh
chmod +x site_check.sh
ls -l site_check.sh
sudo systemctl start apache2
systemctl is-active apache2
./site_check.sh
echo $?
sudo systemctl stop apache2
systemctl is-active apache2
./site_check.sh
echo $?
# yaha se bash file ka code ha 
#!/bin/bash
CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)

if [ "$CODE" = "200" ]; then
    echo "OK"
else
    echo "FAIL $CODE"
    exit 1
fi
```

Output:
[screenshot](screenshots/part%206,%20task%203.png)

Explanation:
curl sirf status code nikalta hai, if check karta hai ke code 200 hai ya nahi, 200 par OK print hota hai, warna FAIL aur code print karke exit 1 hota hai taake cron ya koi aur tool failure pehchan sake.


### Part 6, Task 4

Commands:
```bash
sudo service cron start
service cron status
sudo systemctl start apache2
systemctl is-active apache2
crontab -l | tail -n 2
mkdir -p ~/assignment
crontab -e
# ye line end main add krdi thi
*/2 * * * * /mnt/d/8_Semester/Devops/assignement-01/scripts/site_check.sh >> /home/muhammad/assignment/cron.log 2>&1
crontab -l
tail -n 5 ~/assignment/cron.log
```

Output:
[screenshot](screenshots/part%206,%20task%204.png)

Explanation:
Maine `crontab -e` se ek cron job lagayi jo `site_check.sh` ko har 2 minute baad chalati hai (`*/2` ka matlab minute field mein har 2 minute). Command ke aakhir mein `>>` output ko `cron.log` ke end mein append karta hai, purani lines delete nahi hoti. `2>&1` errors (stderr) ko bhi usi file mein bhej deta hai, taake agar script fail ho to wo bhi log mein dikhe. Script aur log dono ka absolute path isliye diya kyunke cron ka environment chhota hota hai aur wahan `~` ya relative path par bharosa nahi kar sakte. Kuch minute ruk kar `tail` se dekha to log mein `OK` ki lines aayin, yaani cron ne script kam az kam 2 baar chalayi. Time fields ka format `minute hour day-of-month month day-of-week` hai: `30 14 * * *` roz 14:30 par chalta hai, aur `0 6 * * 1-5` Monday (1) se Friday (5) tak 06:00 par chalta hai.