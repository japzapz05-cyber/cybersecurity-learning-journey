# Lessons 1-5 Notes

## Lesson 1 - Linux files and folders
Commands: `pwd`, `ls -la`, `mkdir`, `cd`, `echo > note.txt`, `echo >> note.txt`, `cat note.txt`.
- `pwd` shows where I am; it does not move me.
- `cd` moves. `cd ~` goes home. `cd ..` goes to parent.
- `ls -l` long details, `-a` all including hidden files.
- `>` replaces file content. `>>` adds to the end.

## Lesson 2 - Copy, move, permissions, grep, pipes
Commands: `cp`, `mv`, `whoami`, `id`, `chmod 600 note.txt`, `grep`, pipe `|`, safe delete `rm -i`.
- `-rw-------` means only owner can read/write.
- `grep` is case-sensitive by default.
- Pipe sends output of left command into right command.
- French AZERTY pipe key: AltGr + 6.

## Lesson 3 - Networking basics
Commands: `ip addr`, `ping -c 3 127.0.0.1`, `ip route`, `cat /etc/resolv.conf`, `getent hosts example.com`, `ss -tlnp`.
- `127.0.0.1` is localhost / loopback: my own computer.
- `ip addr` shows interfaces and my IP addresses.
- `ip route` shows routes and gateway.
- Gateway is the door out of my local network.
- DNS transforms a name into an IP address.
- Ports: 53 DNS, 22 SSH, 80 HTTP, 443 HTTPS.
- Private IP is not public internet IP. Ping success does not prove a website works.

## Lesson 4 - HTTP basics
Commands: `curl -I https://example.com`, `curl -s https://example.com | head`.
- `curl -I` gets headers only. `curl -s` is silent and gets body.
- GET gets page. HEAD gets headers only.
- 200 success, 404 not found, 500 server error.
- HTTPS port 443 secure. HTTP port 80 not secure.
- Headers are information about the page. Body is page content.

## Lesson 5 - Git basics
- Git saves file history locally. GitHub is a website to share Git projects.
- `git --version`, `mkdir chief-git`, `cd chief-git`, `git init`, `ls -la`, `git status`.
- `.git` hidden folder is Git history database.
- No commits yet means no saved history snapshot yet.
- Flow: edit -> `git status` -> `git diff` -> `git add` -> `git commit` -> `git log --oneline`.
- `git init` creates project once. `git add` stages files for next snapshot. `git commit` saves local snapshot.
- Untracked means Git sees file but does not track it yet. Modified red means changed not staged. Green staged means ready to commit.
- Commit is local, not GitHub yet. `git push` sends commits to GitHub, `git pull` gets commits from GitHub.
- First practice commits: Add README, Add learning note. Working tree clean.
