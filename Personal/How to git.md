ssh -T git@github.com   To test the ssh connection ( for arch I have a passphrase stored in bitwarden)

ssh-keygen -lf thePublicKeyFile.pub     -> this output should match one of the ssh key hash value shown in ssh page in my github settings

## add ssh agent
eval (ssh-agent -c) -> starts a temporary ssh agent
ssh-add ~/.ssh/github-personal   -> the file should be my personal key

## make it permanent

systemctl --user enable --now ssh-agent.service

check if its running: systemctl --user status ssh-agent.service


mkdir -p ~/.config/fish/conf.d
nano ~/.config/fish/conf.d/ssh-agent.fish

and add 

----
# Use the systemd-managed SSH agent
if not set -q SSH_CONNECTION
    set -gx SSH_AUTH_SOCK "$XDG_RUNTIME_DIR/ssh-agent.socket"
end

--------
to apply the config:
source ~/.config/fish/conf.d/ssh-agent.fish

Check : echo $SSH_AUTH_SOCK 
	it op should be like: /run/user/1000/ssh-agent.socket

Load key:
ssh-add ~/.ssh/github-personal
verify: ssh-add -l

## **Automatically add the key when first used**

nano ~/.ssh/config
add this: AddKeysToAgent yes
but add it under a topic/section

![[Pasted image 20261203114504.png]]


try:
ssh -T git@github.com
git push
these shouldnt ask for passphrase anymore




# Push:
cd ~/Documents/Obsidian-notes
git status                   # See what changed
git add . # For all | git add notes/ai.md          # Stage that one file
git commit -m "Updated AI notes"   # Save the change
git push                     # Upload to GitHub

# Pull:
Simply go to the folder and pull
android: 
1. cd ~/storage/emulated/0/Obsidian-notes
2. gut pull

Clone (using SSH, only the current version):
git clone --depth 1 https://github.com/user/repo.git

