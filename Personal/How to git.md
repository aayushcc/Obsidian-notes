ssh -T git@github.com   To test the ssh connection ( for arch I have a passphrase stored in bitwarden)

ssh-keygen -lf thePublicKeyFile.pub     -> this output should match one of the ssh key hash value shown in ssh page in my github settings

## add ssh agent
eval (ssh-agent -c) -> starts a temporary ssh agent
ssh-add ~/.ssh/github-personal   -> the file should be my personal key




Push:
cd ~/Documents/Obsidian-notes
git status                   # See what changed
git add . # For all | git add notes/ai.md          # Stage that one file
git commit -m "Updated AI notes"   # Save the change
git push                     # Upload to GitHub

Pull:
Simply go to the folder and pull
android: 
1. cd ~/storage/emulated/0/Obsidian-notes
2. gut pull

Clone (using SSH, only the current version):
git clone --depth 1 https://github.com/user/repo.git

