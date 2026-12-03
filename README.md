# learn-git

learn how to use git on terminal

# Overview of the most used commands 

## start a repo

git init  

git clone <link>  
git checkout <branch_to_checkout_to>  
git fetch --prune  
git pull --prune  


## basic workflow git commands  

git status   
git add .  
git commit -m 'some text explaining this commit'  
git push  
git pull  

## checking remote connection and status

git remote -v  
git branch -vv  

git push -set-upstream origin <branch-name>  

## else 

gitk  # build in git GUI  
git log --format="%h  %ad | %cd | %s" --date=iso  
[git format](https://spinkney.github.io/cheatsheet//git-log-format)  

## merge branches

git merge <feature-x> 
git merge --no-ff <feature-x> # prevent side lopes in git GUI  
git merge --no-ff -X theirs <feature-x>  # force merge with merge conflicts, use the files from the <feature-x>  


# 🚀 Meine Git Start-Routine

1. Den Status prüfen (Der Blick in den Briefkasten)  
`git fetch`  
Lädt die Änderungen vom Server, ohne den eigenen Code zu berühren.  

2. Was hat der Kollege gemacht?  
`git status`  
**Optional:** Zeigt die Commit-Nachrichten des Kollegen  
`git log --oneline main..origin/main`  

3. Änderungen sauber einfügen  
Falls du noch keine eigenen neuen Commits hast: `git pull`  
Falls du schon lokal gearbeitet/committet hast (hält die Historie linear): `git pull --rebase`

# `pull` vs. `fetch`
Kurz gesagt: `git pull` ist ungeduldig, `git fetch` ist vorsichtig.  

Der technische Unterschied  
Man kann es sich wie einen Postdienst vorstellen:  

`git fetch` (Der Blick in den Briefkasten)  
Git schaut beim Server (GitHub) vorbei und fragt: "Gibt es was Neues?". Wenn ja, lädt er die Informationen und neuen Dateien herunter, aber er verändert deine Arbeit nicht. Er legt die neuen Sachen in einen versteckten Bereich (den sogenannten origin/main Pointer). Du kannst dann in Ruhe prüfen, was der Kollege gemacht hat, bevor du es in deinen Code lässt.  

`git pull` (Das Paket sofort aufreißen)  
git pull ist eigentlich eine Kombination aus zwei Befehlen: `git fetch` + `git merge` (oder `rebase`). Er lädt die Daten nicht nur herunter, sondern versucht sofort, sie mit deinem aktuellen Stand zu vermischen.  

# Git Feature Branch Workflow
1. Create a new branch (from main)
```
git checkout main
git pull --prune # make sure main is up-to-date
git checkout -b feature-x
```
👉 You now have a local feature-x branch.

2. Work on the branch
```
# edit files...
git add .
git commit -m "Add my feature"
```
Repeat as needed.

3. Push branch to GitHub (so others see it)
```
git push -u origin feature-x
```
👉 Creates the branch on GitHub and sets up tracking.

4. Merge the branch (after review / PR)
Either via GitHub Pull Request (common in teams).
Or locally:
```
git checkout main
git pull --prune            # update main
git merge feature-x         # merge your work
git merge --no-ff feature-x # to have the side line bending effect in GitKraken
git push                    # update GitHub
```

5. Clean up
a) Delete your local branch (safe if merged):
```
git branch -d feature-x
```
make sure it's deleted on git-hub (remote) as well! Must be done manually online on git-hub or has been done automated during pull request.   

b) Delete the remote branch (if you created it):
```
git fetch --prune
```
✅ After step 5, your repo is tidy again — no clutter, only active branches remain.

⚡ Tip: In GitKraken, these same steps are:
Right-click → Create branch from main
Commit changes visually
Push branch → creates it on GitHub
Merge PR → GitHub cleans up automatically (if you check the “delete branch” box)
Fetch + prune → clears stale remote references

# Throw away recent commits and continue from an older commit

Situation: You are working on `my-branch`, discover that the last commits are bad, and check out an older commit to investigate. You then make new commits from that old commit, leaving you with a **detached HEAD**.

Example:

```text
Before:

A---B---C---D---E       my-branch
        \
         F---G---H       HEAD (detached)
```

You want to completely abandon `D-E` and make `F-G-H` the new history of `my-branch`:

```text
After:

A---B---C---F---G---H   my-branch
                    ^
                   HEAD
```

1. Move the branch to the current HEAD  

While still on the detached HEAD:

```bash
git branch -f my-branch HEAD
```

This moves the `my-branch` pointer to the current commit (`H`).

2. Check out the branch again  

```bash
git switch my-branch
```

You are now normally on `my-branch` again.

3. Check the history  

Optional, but useful:

```bash
git log --oneline --decorate --graph --all -10
```

4. Update GitHub  

If `my-branch` already exists on GitHub, its remote version still points to the old history (`E`). Since we deliberately rewrote the branch:

```bash
git push --force-with-lease
```

`--force-with-lease` is preferred over `--force` because it refuses to overwrite the remote branch if someone else has changed it since your last fetch.

5. Result  

The existing `my-branch` on GitHub is moved to the new history:

```text
A---B---C---F---G---H   my-branch
```

If `my-branch` already has a GitHub Pull Request, the **same PR follows the branch**. No new branch and no new PR are necessary.

6. Important  

Do **not** use this blindly on a branch that other people are actively working on. You are rewriting its history.

For a personal/solo feature branch, this is a clean way to say:

> "Those commits were garbage. Forget them. This is the branch from now on."

# Fix .gitignore after commit 
Given the situation that you did ```git add .``` and ```git commit -m 'commit message'``` several times during your normal work flow and suddenly recognize that a lot of build artifacts are commit to (e.g. the debug folder which contains many useless files and do not need to be pushed). 

If you have not pushed the changes already do this  

```bash
git rm -r --cached .
git add .
git commit -m 'clear git cache'
git push
```

# How to check your upstream (this is the key command)
Run:
```bash
git branch -vv
```

You should see something like:

```css
* main  a1b2c3d [origin/main] Commit message
```

That [origin/main] part is crucial.
✅ Present → git push works
❌ Missing → Git doesn’t know where to push

# How to synch Remote and Local in case they have different states
Given the situation that one branch (e.g. main) has commits that are not on your local copy but you also have commits which are not added and commited to remote.  

## Option 1: Der saubere Weg (Stash & Pull)
Diese Methode ist am sichersten, da sie deine aktuellen (ungespeicherten) Änderungen kurzzeitig "parkt", die Änderungen deines Kollegen holt und deine Arbeit dann wieder oben drauf legt. 

Änderungen zwischenparken:

```bash
git stash
```

(Dies räumt dein Arbeitsverzeichnis auf und speichert deine Änderungen in einem temporären Speicher.)

Updates vom Server holen:

```bash
git pull origin main
```

Deine Änderungen zurückholen:

```bash
git stash pop
```

Normal weitermachen:
Jetzt kannst du wie gewohnt git add ., git commit -m "..." und git push ausführen.

## Option 2: Erst Committen, dann Rebase (Best Practice)
Wenn du deine Arbeit lieber direkt dokumentieren willst, bevor du die Sachen vom Kollegen ziehst:

Lokal committen:

```bash
git add .
git commit -m "Mein aktueller Stand"
```

Mit Rebase ziehen:

```bash
git pull --rebase origin main
```

Warum --rebase? Es nimmt deinen neuen Commit, setzt ihn kurz beiseite, holt die Änderungen vom Kollegen und setzt deinen Commit dann ans Ende der Kette. Das hält die Historie sauber und linear.  

Hochladen:

```bash
git push origin main
```

**Tipp:** Nutze Option 1, wenn deine Änderungen noch sehr "unfertig" sind, und Option 2, wenn du eigentlich bereit zum Pushen wärst.

Das einfache `git push` funktioniert auch. Git ist heute sehr schlau vorkonfiguriert ist. In der Standardeinstellung geht Git davon aus, dass dein aktueller Branch (in deinem Fall main) auf den gleichnamigen Branch beim Standard-Server (origin) hochgeladen werden soll. Das Kommando `git push` ist also quasi die Kurzform von `git push origin main`.  

Warum Option 2 (Rebase) so gut ist
Durch den Befehl `git pull --rebase` wird verhindert, dass im Verlauf ein unnötiger „Merge-Commit“ (wie z. B. "Merge branch 'main' of github.com...") entsteht.  

Stattdessen die Historie jetzt so aus, als hättest deine Arbeit erst begonnen, nachdem der Kollege seine Dateien hochgeladen hatte. Das hält den Branch sauber und übersichtlich. 

## 💡 Profi-Tipp
Solltest du mal mitten in einer Arbeit stecken und der `pull` verweigert den Dienst, weil du ungespeicherte Änderungen hast, merk dir das "Parkmanöver":
- `git stash` (Arbeit kurz wegpacken)
- `git pull` (Updates holen)
- `git stash pop` (Arbeit wieder herausholen)

# Personal access token and SSH - key

Since August 2021, GitHub no longer accepts your account password for Git over HTTPS. You need either a personal access token (PAT) or SSH keys.  

## Option 1: Personal access token (quickest)
On GitHub, go to Settings → Developer settings → Personal access tokens → Fine-grained tokens (or "Tokens (classic)").
Create a token with write access to the repo (for a classic token, tick the repo scope). Copy it right away, because GitHub only shows it once.
Run `git` push again. When it asks for a password, paste the token instead of your account password.
To avoid retyping it every time, store it:

```bash
git config --global credential.helper store
```

Do this before the next push, so the token is saved after you enter it. It's saved in plain text in `~/.git-credentials`. For something more secure, install GitHub CLI (`gh auth login`) or Git Credential Manager instead.  

## Option 2: SSH keys (best long-term)
Generate a key:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Press Enter to accept the defaults.

Print the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

On GitHub, go to Settings → SSH and GPG keys → New SSH key and paste it in.  

If neccessary, switch your existing clone from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:LMWB/learn-boundary-scan.git
```

Test the connection with `ssh -T git@github.com`, then run `git push`.  

Also check your identity is set so commits are attributed properly:  

```bash
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

If you have 2FA enabled on GitHub, a token or SSH key is required either way, so one of these two options is the way forward.

## View the content of git config --global

Use the --list flag:

```bash
git config --global --list
```

This prints every setting from your global config file (`~/.gitconfig`), one `key=value` per line, for example `user.name`, `user.email` and `credential.helper`.

A few useful variations:

Show where each setting comes from:

```bash
git config --global --list --show-origin
```
Read a single value:

```bash
git config --global user.email
```

View the raw file directly:

```bash
cat ~/.gitconfig
```
Edit it in your default editor:

```bash
git config --global --edit
```

If you drop `--global` and run `git config --list` inside your repo, you'll see the combined result of system, global and repo-level settings, with repo settings taking priority.  













