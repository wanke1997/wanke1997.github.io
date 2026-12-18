# wanke1997.github.io

Source of Ke Wan's personal research homepage. It is a plain static site (hand-written HTML/CSS, no build step), so what is in the repo is exactly what gets served.

| Path | Purpose |
|---|---|
| `index.html` | Homepage: bio, profile links (Google Scholar, GitHub, CV), publications |
| `papers/*.html` | One page per paper, with `citation_*` meta tags so Google Scholar can index it; copy `papers/_template.html` to add a new one |
| `assets/` | Portrait and hosted paper PDFs |
| `CV-Ke_Wan.pdf` | CV |
| `sitemap.xml`, `sitemap-papers.xml`, `robots.txt`, `google*.html` | Search engine / Google Search Console files |

## Hosting

This site is published in two places from the same `main` branch:

| Site | How it updates |
|---|---|
| https://wanke1997.github.io/ (primary) | GitHub Pages, automatically on push |
| https://cseweb.ucsd.edu/~kewan/ (mirror) | cron `git pull` on the UCSD VM every 5 min (see below) |

All `canonical` links point to `https://wanke1997.github.io/`, so both sites serve identical files. Do not edit files directly on the VM.

## Deploy to the UCSD VM

No action needed: a cron job on the VM pulls from GitHub every 5 minutes, so the mirror updates within ~5 minutes of a push. Failures (e.g. a non-fast-forward) are appended to `~/.site-autopull.log` on the VM.

To deploy immediately instead (requires the UCSD VPN; SSH port 22 is not reachable from off campus):

```bash
ssh ucsd-webpage 'git -C ~/public_html pull --ff-only'
```

`ucsd-webpage` is an `~/.ssh/config` alias for `kewan@login.eng.ucsd.edu`. The web server serves `~/public_html` directly, so changes are live as soon as the pull finishes.

### Auto-pull cron and self-healing

The crontab lives on the VM's local disk and is wiped when the OS is reinstalled (as happened on 2026-12-07, which also changed the SSH host keys). `~/.bashrc` (on the NFS home, which survives reinstalls) re-installs the job on any login, including non-interactive `ssh ucsd-webpage '<cmd>'`. It only does this on the host that `login.eng.ucsd.edu` resolves to, and prints nothing. `~/.bash_profile` just sources `~/.bashrc`. So after a reinstall, any single SSH login restores auto-deploy; check with `ssh ucsd-webpage 'crontab -l'`.

The installed job:

```cron
*/5 * * * * cd ~/public_html && flock -n /tmp/kewan-site.lock git pull -q --ff-only >> ~/.site-autopull.log 2>&1
```

### One-time setup (only if `~/public_html` needs to be recreated)

The VM's default `umask` is `0027`, which would make checked-out files unreadable by the web server. The hooks below restore world-readable permissions after every pull/checkout and keep `.git` private (it returns 403 over HTTP).

```bash
ssh ucsd-webpage 'bash -s' <<'EOF'
set -e
cd ~
[ -e public_html ] && mv public_html "public_html.bak-$(date +%Y%m%d)"
umask 022
git clone https://github.com/wanke1997/wanke1997.github.io.git public_html
cd public_html
cat > .git/hooks/fix-perms.sh <<'H'
#!/bin/sh
top=$(git rev-parse --show-toplevel) || exit 0
find "$top" -path "$top/.git" -prune -o -exec chmod go+rX {} +
chmod 700 "$top/.git"
H
printf '#!/bin/sh\nexec "$(git rev-parse --git-dir)/hooks/fix-perms.sh"\n' > .git/hooks/post-merge
cp .git/hooks/post-merge .git/hooks/post-checkout
chmod 755 .git/hooks/fix-perms.sh .git/hooks/post-merge .git/hooks/post-checkout
.git/hooks/fix-perms.sh
EOF
```
