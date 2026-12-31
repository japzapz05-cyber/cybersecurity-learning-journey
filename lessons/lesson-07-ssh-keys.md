# Lesson 7 - SSH Keys Practice

- SSH is secure remote login, port 22. Key pair proves identity without sending private key.
- Public key `.pub` is padlock to share with GitHub/server. Private key with no extension stays secret.
- Create Ed25519 key: `ssh-keygen -t ed25519 -C "comment"`.
- `~` means home folder. French AZERTY tilde: AltGr + 2, then Space.
- Permissions: `.ssh` folder 700, private key 600, public key 644.
- Passphrase locks private key file. Forgotten passphrase cannot be recovered: delete old pair, remove public key from GitHub, create and add new pair. This rotation was practised.
- Add public key to GitHub as Authentication Key. Whole line must start `ssh-ed25519 `.
- Test: `ssh -T git@github.com`. Success message says authenticated, GitHub does not provide shell access.
- Host fingerprint question protects against fake server / man-in-the-middle. Verify first time, type full `yes`. Sudden fingerprint change later means stop and investigate.
- Trap: `y` can confirm `rm -i`, SSH host trust requires full `yes`.
