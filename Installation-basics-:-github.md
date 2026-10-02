Simple Step-by-Step Protocol to Set Up Git with an SSH Key

Step 1: Install Git (Installed by default in Ubuntu)
If using Windows:
1. Download Git for Windows : https://git-scm.com/download/win
2. Run the installer with default options (Git Bash is recommended).

Step 2: Set Your Git Identity
Open Terminal or Git Bash and configure your name and email:
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
If using a non personal PC, connect with the Lab’s account:
username : MobsLab and email : [mobsteammembers@gmail.com](mailto:mobsteammembers@gmail.com)
If using a personal account, you should connect to the lab’s account, send an invitation to join the repository to your account and add you account to the collaborators list

Step 3: Generate an SSH Key
In Terminal or Git Bash:
ssh-keygen -t ed25519 -C "your.email@example.com"
- Press Enter to accept the default file location (/c/Users/YourName/.ssh/id_ed25519)
- Enter a passphrase (optional but recommended)
This will create two files:
- id_ed25519 (your private key — keep this safe!)
- id_ed25519.pub (your public key)


 Step 4: Add Your SSH Key to the SSH Agent
Start the agent:
eval "$(ssh-agent -s)"
Add your key:
ssh-add ~/.ssh/id_ed25519

Step 5: Add Your SSH Key to GitHub (or GitLab, etc.)
1. Run this line to copy your public key:
clip < ~/.ssh/id_ed25519.pub
2. Go to https://github.com/settings/keys
3. Click "New SSH key"
4. Paste your key, give it a name, and save.

Step 6: Test the SSH Connection
In Terminal or Git Bash:
ssh -T git@github.com
You should see something like:
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.

Step 7: Clone the PrgGithub repo
git clone –recurse-submodules=yes [git@github.com](mailto:git@github.com):MobsLab/PrgGithub.git
git submodule update --init --recursive 
All done!