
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

