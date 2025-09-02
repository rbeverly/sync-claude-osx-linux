# Claude Code OSX-Linux Session Sync

Simple script to sync /home/user/ to /Users/user for compatibility between OSX and linux. I use it for Claude Code project files, but you can adapt it for other things. Also, edit for whatever your username is/are, or make it fancy as needed. This is quick and simple, and specific to a particular lab setup, and made for my own reference, but I made it public because it might be useful to you, whoever you are ;)

## Files Included

- `claude-sync-links` - The sync script that creates symlinks
- `com.rab.claude-sync.plist` - The launchd configuration for automatic syncing
- `README.md` - This documentation

Considerations:

You need to make /home map to /Users on OSX (I'm on Sequoia as of this writing), and that's a small project in itself. Here are the steps. It does NOT require disabling System Integrity Protection (SIP) or making the read-only system volume writable. Don't go down that path... you can't come back from it, because once you re-enable SIP the unmodified snapshot will just boot. Meaning, you would have to leave SIP disabled forever (fine if you want to get randomly rooted, but a bad idea otherwise). Right, steps!

## Step 1: Create /home firmlink to /Users using synthetic.conf

macOS uses synthetic firmlinks to create root-level directories that point to other locations. This survives SIP and read-only system volumes.

1. `sudo vim /etc/auto_master`
Comment the line for /home ... it probably looks like:
`/home                   auto_home       -nobrowse,hidefromfinder`
so change it to:
`#/home                   auto_home       -nobrowse,hidefromfinder`
This prevents a conflicting configuration where the link is created by network services and used to mount network user directories (which is probably not a feature you're using).

2. Create `/etc/synthetic.conf` with the mapping (note: it's a TAB between home and Users, not spaces):
```bash
sudo bash -c 'printf "home\tUsers\n" > /etc/synthetic.conf'
```

2. Verify the file looks correct:
```bash
cat /etc/synthetic.conf
# Should show: home    Users
```

4. **Reboot your Mac** - synthetic.conf is only processed at boot time.

5. After reboot, verify it worked:
```bash
ls -la /home/
# Should show your user directory
cd /home/$USER
pwd
# Should show /home/yourusername
```

## Step 2: Install the symlink sync script

This script creates symlinks from `-Users-username-*` directories to `-home-username-*` directories in Claude's project folder.

1. Create the script directory if it doesn't exist:
```bash
mkdir -p ~/bin
```

2. Copy the included script to your bin directory:
```bash
cp claude-sync-links ~/bin/
chmod +x ~/bin/claude-sync-links
```

3. **IMPORTANT**: Edit the script to use your username instead of 'rab':
```bash
# Edit the script and replace all instances of 'rab' with your username
vim ~/bin/claude-sync-links
# Or use sed to do it automatically (replace 'yourusername' with your actual username):
sed -i '' 's/-home-rab-/-home-yourusername-/g; s/-Users-rab-/-Users-yourusername-/g' ~/bin/claude-sync-links
```

4. Test it:
```bash
~/bin/claude-sync-links
```

## Step 3: Set up automatic syncing with launchd

macOS uses launchd for scheduling tasks (like systemd on Linux).

1. Copy the included plist file to LaunchAgents:
```bash
cp com.rab.claude-sync.plist ~/Library/LaunchAgents/
```

2. **IMPORTANT**: Edit the plist file to use your home directory:
```bash
# Edit the file and replace /Users/rab with your home directory
vim ~/Library/LaunchAgents/com.rab.claude-sync.plist
# Or use sed to do it automatically:
sed -i '' "s|/Users/rab|$HOME|g" ~/Library/LaunchAgents/com.rab.claude-sync.plist
```

3. Load the service (only needs to be done once):
```bash
launchctl load ~/Library/LaunchAgents/com.rab.claude-sync.plist
```

4. Verify it's running:
```bash
launchctl list | grep claude-sync
```

The service will now:
- Run every 5 minutes
- Start automatically when you log in
- Create symlinks for any new `-home-username-*` directories

## How it works

1. Linux creates Claude project directories like: `~/.claude/projects/-home-rab-Dropbox-code-myproject/`
2. macOS creates them like: `~/.claude/projects/-Users-rab-Dropbox-code-myproject/`
3. The sync script creates symlinks so both paths work on macOS
4. Now `claude --resume` works regardless of which OS created the session

## Troubleshooting

- If `/home` doesn't exist after reboot, check `/etc/synthetic.conf` has a TAB (not spaces) between `home` and `Users`
- If the service isn't running, check: `launchctl list | grep claude`
- To stop the service: `launchctl unload ~/Library/LaunchAgents/com.rab.claude-sync.plist`
- To manually run the sync: `~/bin/claude-sync-links`
- Check for errors in the script by running it manually - it will print warnings for any issues
