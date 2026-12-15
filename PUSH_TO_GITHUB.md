# Import the full Android source

The repository is bootstrapped with the Android CI workflow. The complete project source must be copied into this clone before an APK build can succeed.

## Termux

Install the tools:

```bash
pkg update -y
pkg install git gh unzip -y
termux-setup-storage
```

Authenticate through the browser; do not paste a personal access token into chat:

```bash
gh auth login
# Select GitHub.com → HTTPS → Login with a web browser
gh auth setup-git
```

Download `prismal-player-github-ready.zip` to Android Downloads, then run:

```bash
cd ~
mkdir -p prismal-import
unzip -o ~/storage/downloads/prismal-player-github-ready.zip -d prismal-import
gh repo clone tanveer0420937373/prismal-player
cp -a ~/prismal-import/. ~/prismal-player/
cd ~/prismal-player
git add -A
git status --short
git commit -m "chore: import Prismal Player Android source"
git push origin main
```

If your ZIP is stored elsewhere, change the `unzip` source path. Check `git status` before committing. Never commit keystores, passwords, tokens, or local SDK files.

After the push, open **Actions → Android CI**. Download the `prismal-player-debug-apk` and `prismal-player-release-apk` artifacts from the successful run. The release APK is unsigned unless the four signing secrets are configured.

To publish a versioned release after a successful build:

```bash
git tag v1.0.0
git push origin v1.0.0
```

For signing, add `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD` under **Settings → Secrets and variables → Actions**. Keep the keystore and all passwords private.
