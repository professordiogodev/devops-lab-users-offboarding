<p align="center"><img src="assets/banner.svg" alt="Users & Groups: Offboarding Friday" width="100%"></p>

| | |
|-|-|
| **Time** | 90 min |
| **Cost** | free |
| **You need** | Your Ubuntu environment (WSL or OrbStack machine) with sudo |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** a developer is leaving today. You first check who can get into a practice server, without changing anything, then you remove the leaver's access with a script, and give a new hire exactly the rights the job needs.

| You start with | You finish with |
|----------------|-----------------|
| a server with three people's accounts and two suspicious extra ones, and a leaver (Maya) who still has every key | Maya locked out, with Maya's work kept and handed over, Tomas onboarded with one sudo right, two reusable scripts, and a green `verify.sh` |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=9450e94b" width="300" alt="Before and after: two accounts of people who left can still log in, then they are locked and their keys removed"></p>

Maya, Clippy's lead developer, leaves today at 17:30, and an auditor is on site for the yearly access review. The CTO wants Maya locked out without breaking anything; the auditor wants evidence. The lab has two acts: in **Act 1** you only look and collect evidence; in **Act 2** you fix things with scripts, and you also onboard Tomas, the new hire.

> [!IMPORTANT]
> **Your mission**
> - **Audit** the server and find every account and permission that is a risk (each one is a numbered *control* with the evidence you must show)
> - **Offboard Maya**: remove every way into the server, keep the work, and hand it to Priya
> - **Onboard Tomas**, the new hire, with only the sudo right the job needs
> - Prove nobody else was harmed

**Words in this story:** *offboarding* is removing a leaver's access; *onboarding* is giving a new hire theirs. An *access review* (or audit) checks who can do what on a server, with evidence. Each *control* (A1, B2...) is one question the auditor wants answered.

**Time:** 90 min | **Cost:** free | **You need:** your Ubuntu environment with `sudo`. This lab creates users on it, so do not run it on a shared machine. `sudo ./teardown.sh` removes everything.

> [!NOTE]
> **New to Linux users?** Read "Before you start" first. In Act 2 you do not write the two scripts from nothing: `offboard.sh` and `onboard.sh` are already in the repository with the first block done as an example and every other block described.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Before you start: where Linux keeps its people

| File | One line per | The fields you need |
|------|--------------|---------------------|
| `/etc/passwd` | account | `name:x:UID:GID:comment:home:shell`. UID 0 is root; humans usually start at 1000 |
| `/etc/shadow` | account (root only) | `name:password-hash:...`. An **empty** second field means "no password needed" |
| `/etc/group` | group | `name:x:GID:member1,member2` |
| `/etc/sudoers.d/*` | sudo rule file | who may run what as root |

Fields are separated by `:`. `awk -F: '{print $1, $3}' /etc/passwd` prints field 1 (the name) and field 3 (the UID) of every line: `-F:` says "split on `:`", `$3` is the third field.

On your own machine, **your own user** also appears in these files (often with UID 1000, and in the group `sudo`). That is normal: it is the person running the lab, not a finding.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Act 1 - The audit (look, do not touch)

### Part 0 - Open the file

Fork this repository, clone your fork inside your Ubuntu environment, then run:

```bash
sudo ./setup.sh
```

It ends with `The server is ready. Friday, 16:45.` Then see what the automated review thinks of the server right now (it will be unhappy, that is the point: `17 check(s) failed, 5 passed`):

```bash
sudo ./verify.sh
```

Do not fix anything from the list yet. An auditor who fixes while looking destroys the evidence.

### Part 1 - Controls A1 to A7: who is on this server?

<p align="center"><img src="assets/gifs/recon.gif?v=31e21f3c" width="640" alt="Terminal recording: a second account with user id 0, an account with an empty password and a passwordless sudo rule for a whole group"></p>

Each control is a question. Finding the command is part of the job: use `man`, `--help`, or ask your AI chat *how* to find something. For each control, write down the command that produced the evidence. You will paste some of them in your submission.

| Control | Question | A command to start with |
|---------|----------|-------------------------|
| A1 | How many human accounts exist (UID 1000 or above)? Who are they? | `awk -F: '$3>=1000 && $3<60000 {print $1, $3}' /etc/passwd` |
| A2 | Who can use `sudo`? There are **two different ways** someone can get it. Find both. | `getent group sudo`, then `ls /etc/sudoers.d/` and `sudo cat` each file |
| A3 | Which accounts are in the group `devs`? In `ops`? | `getent group devs ops` |
| A4 | Is there any account **other than root** that has UID 0? What does that mean? | `awk -F: '$3==0' /etc/passwd` |
| A5 | Is there any account with an **empty password**? | `sudo awk -F: '$2==""{print $1}' /etc/shadow` |
| A6 | What does `passwd -S` print for each human? What do the letters mean? | `sudo passwd -S maya`, then `man passwd` (search `/-S`) |
| A7 | When did Maya last change her password? Does it ever expire? | `sudo chage -l maya` |

For example, A3 prints `devs:x:1000:priya,maya,sam-contractor`: the members are after the last `:`. And A6 prints `maya P 2026-11-30 0 99999 7 -1`: the second field `P` means "has a usable password". What does `NP` mean for `sam-contractor`?

> [!NOTE]
> **Predict** Before you run anything for control A4: how many accounts do you expect to have UID 0? Then check. If the answer is more than one, you just found the most dangerous thing on this server.

> [!NOTE]
> **Think** For control A2: why is `%devs ALL=(ALL) NOPASSWD: ALL` a problem for *every* member of the group, not just Maya? What does `NOPASSWD` change if someone steals a developer's SSH key?

### Part 2 - Controls B1 to B5: where is Maya's footprint?

Deleting her account is not offboarding. Access hides in five places, one control for each. Find the evidence for all five:

1. **B1 Groups:** which privileged groups is she in? (`id maya`)
2. **B2 SSH:** how could she log in without a password from her laptop? Look in her home directory (`sudo ls -la /home/maya/.ssh`).
3. **B3 Cron:** does she have scheduled jobs running on this server? (`sudo crontab -l -u maya`: a line like `*/5 * * * * /home/maya/backup-sync.sh` means "every 5 minutes")
4. **B4 Processes:** is anything running **as Maya** right now? (`pgrep -u maya -a`)
5. **B5 Files:** which files outside her home directory does she own? (`sudo find / -xdev -user maya -not -path '/home/maya*'`; `-xdev` stays on one disk, `2>/dev/null` at the end hides "permission denied" noise)

One of her files is `/srv/clippy/backups`, a directory the whole team writes into. What happens to that directory if you just delete Maya?

> [!NOTE]
> **Think** `restore-db.md` in her home directory explains how to restore the database, and she is the only person who knows. What is the cost of deleting her home directory today?

### Part 3 - Exhibit C: why not just delete the account?

The auditor does not accept "that is how everybody does it". Produce an experiment on a throwaway user:

```bash
sudo useradd -m ghost
id ghost
echo "ghost's private notes" | sudo -u ghost tee /home/ghost/diary.txt
sudo chmod 600 /home/ghost/diary.txt
sudo userdel ghost
```

> [!NOTE]
> **Predict** The account is gone but the home directory (without `-r`) is still there. Who owns `/home/ghost/diary.txt` now? What will `ls -l` show?

Check with `sudo ls -ln /home/ghost` and `sudo find / -xdev -nouser`. Then create a **brand new** user, `stranger`, and compare its UID with ghost's old one:

```bash
sudo useradd -m stranger
id stranger
sudo cat /home/ghost/diary.txt
```

> [!WARNING]
> **Break it** `stranger` is a completely different person, yet something strange just happened. Explain what, in your own words. This is why the rule on a real server is: **lock and expire, do not delete, until you have handed the files over**.

Remove the experiment: `sudo userdel -r stranger; sudo rm -rf /home/ghost`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Interval - 16:50

A message from the CTO lands in the team chat:

> *"Auditor just asked for the remediation evidence together with the findings. She is waiting in the lobby. 40 minutes."*

Your notes are your evidence. Act 2 is where the findings turn into scripts.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Act 2 - Remediation (and the proof)

### Part 4 - Remediation R1: offboard Maya (a script, because there will be a next time)

Open `offboard.sh` with `nano offboard.sh` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). It already has strict mode (`set -euo pipefail`), a `usage` message when the user name is missing (`$1` is the first argument you type after the script name), a variable for the successor, and **block 1 done** (lock, expire, no shell). Fill in the other blocks; each has a tip. At the end the script must:

- **Lock** the password, **expire** the account and set the shell to `/usr/sbin/nologin`
- **Kill** every process she owns
- **Remove** her cron jobs
- **Empty** her SSH `authorized_keys`
- **Remove** her from `sudo`, `devs` and `ops`
- **Archive** her home directory to `/var/backups/maya-home.tar.gz`, so her knowledge survives
- **Reassign** her files under `/srv/clippy` to **Priya**
- NOT delete the account

Work one block at a time, and test after each:

```bash
sudo ./offboard.sh maya
sudo ./verify.sh
```

> [!TIP]
> **Stuck?**
>
> | You see | It means | Do this |
> |---------|----------|---------|
> | `usage: sudo ./offboard.sh USER` | you forgot the name | `sudo ./offboard.sh maya` |
> | the script stops right after `pkill` or `crontab` with no message | nothing to kill or no crontab, so the command "failed" and `set -e` stopped the script | add `\|\| true` at the end of that line, as the tip says |
> | `gpasswd: user 'maya' is not a member of 'sudo'` on a second run | she was already removed the first time | fine; add `\|\| true` if you want the script to run twice cleanly |
> | `Permission denied` | you ran it without `sudo` | `sudo ./offboard.sh maya` |

Look each command up (`man usermod`, `man gpasswd`) before you rely on it.

Then deal with the accounts nobody remembered (controls A4 and A5). Decide what to do with the extra UID 0 account and with `sam-contractor` (the empty password). Put those fixes in the same script, or in a second one, and **write one sentence in your submission about why** you chose to delete or to lock each.

> [!TIP]
> **Checkpoint** Test it: `sudo su - maya` should now refuse to give you a shell, and `sudo ./verify.sh` should show the "Maya has left" and "accounts nobody remembered" sections green.

### Part 5 - Remediation R2: onboard Tomas, with the least sudo possible

Tomas starts Monday. He needs to restart the app when it hangs, and nothing else.

Open `onboard.sh`. Block 1 (create the account) is done. It must:

- Creates `tomas` with a home directory and `bash`, in the group `devs`
- Sets a temporary password and **forces a change at first login**
- Gives him sudo for **exactly one command**: `systemctl restart clippy`, without a password prompt, and nothing else
- Removes the old `%devs ... NOPASSWD: ALL` rule

Rules for sudo files:

1. Put your rule in its own file in `/etc/sudoers.d/` (mode `0440`), never edit `/etc/sudoers` directly.
2. Always validate **before** installing: `visudo -cf yourfile`.

> [!WARNING]
> **Break it** Write a draft with a typo (for example `NOPASWD:`) and run `visudo -cf` on it. Read the error. Now think about what would happen if you had put that typo straight into `/etc/sudoers.d/` with a normal editor, and then lost your only root session.

Prove it:

```bash
sudo ./onboard.sh
sudo -l -U tomas
```

The last lines of `sudo -l -U tomas` must list exactly one command:

```text
User tomas may run the following commands on lab-machine:
    (root) NOPASSWD: /usr/bin/systemctl restart clippy
```

### Part 6 - Prove it: nobody else was harmed

<p align="center"><img src="assets/gifs/verify.gif?v=264d0dfa" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 22 of 22"></p>

```bash
sudo ./verify.sh
```

Each line starts with `PASS` or `FAIL`, grouped by section, and says what must be true (for example `FAIL  ...and nothing else (no ALL)` means Tomas can still run more than one command). Every check must pass: the last line must be **ALL CHECKS PASSED (22/22)**. `verify.sh` also checks that Priya still has her groups and her account, because offboarding that locks out the team is a worse day than the leak you were preventing.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=b241aa3a" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 14 of 14"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `sudo ./teardown.sh`. It removes every account, group, sudo rule, cron job and file the lab created (including Maya's archive).
2. If you created `ghost` and `stranger` for the experiment and still have them, `teardown.sh` removes those too.

Then run the proof:

```bash
sudo ./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `offboard.sh` and `onboard.sh`: your two scripts, committed to the repo

**Questions to answer**

1. Why lock Maya's account instead of deleting it? Describe what you saw in the `ghost` experiment (the UID reuse) and why it is a security problem.
2. Maya had access in five different places (groups, SSH, cron, a running process, files). List all five and the command you used to find or fix each.
3. Paste the output of `sudo ./verify.sh` after running your scripts. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `sudo ./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
