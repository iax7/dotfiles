# SSH Configuration

## Arch

### gnome

for ssh-agent autoload key on login you need:

```bash
sudo pacman -S gcr-4
systemctl --user enable --now gcr-ssh-agent.socket
```

## MacOS

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```
