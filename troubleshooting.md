# Troubleshooting

Most of my time on this project went on errors, not on OpenSSL itself. These are the ones I hit, what caused them, and what I do now.

## File name did not match

I signed the CSR and got `Can't open "ray.test.ext" for reading: No such file or directory`. I had created the extensions file as `app.ray.test.ext` but typed a shorter name in the command. Running `ls` showed the mismatch straight away.

**Now:** I check the real names with `ls` before running a command, and I give the key, CSR, extensions file, and certificate the same base name.

## A space in a file name

I typed `-out ray.test key` instead of `-out ray.test.key`. OpenSSL read `key` as a separate option and complained about an extra option. No key was created, so the next command failed too because the file did not exist.

**Now:** when a command complains about an unexpected option, I look for a stray space or a missing dot.

## A heredoc left open

My prompt turned into `>` and nothing ran. I had started `cat > file <<'EOF'` without ever typing the closing `EOF`, so the shell kept waiting for more input.

**Now:** I paste the whole block including the first and last lines, then check the file with `cat`. Ctrl + C gets me out if I am stuck.

## Pasted text ran as commands

I pasted the contents of a config file straight into the terminal and got `command not found` for lines like `keyUsage` and `subjectAltName`. The shell treated each line as a command, because I had left out the `cat > file <<'EOF'` line and the closing `EOF`.

**Now:** a config file goes inside a heredoc or an editor, never straight into the prompt.

## Strange characters when pasting

A command failed with `^[[200~openssl: command not found`. Those characters were paste markers the terminal had added around my text.

**Now:** I paste with Ctrl + Shift + V in the Ubuntu terminal, or I retype the command.

## Paste inserted old text

In the VM, pasting kept inserting something I had copied earlier instead of what I had just copied on my Mac. Clipboard sharing between the Mac and the VM was not working. I installed the SPICE clipboard agent (`sudo apt install spice-vdagent`), rebooted, and turned on clipboard sharing in the UTM settings.

**Now:** I know clipboard sharing is a path between host and VM, so I would turn it off for an air-gapped build.

## Permission denied under `/etc`

I tried to create files in a folder under `/etc` and got `Permission denied`. The folder belonged to root. Using `sudo` on `openssl ... > file` did not help either, because the `>` redirect is done by my own shell, not by `sudo`.

**Now:** I work in a folder in my home directory so I do not need `sudo`. When I do need to write a root-owned file from a pipeline, I use `| sudo tee file`.

## Files in the wrong place

Some of my files ended up in `~/etc/ssl/...` instead of `/etc/ssl/...`. I had typed a path without the leading `/`, so it was relative to my current folder. I found the real location with `find / -name "cacert.pem" 2>/dev/null`.

**Now:** I use absolute paths that start with `/` or `~/`, and I press Tab to autocomplete so I notice a path that does not exist.

## The passphrase prompt looked frozen

When signing, the terminal stopped at `Enter pass phrase for myCA.key:` and nothing seemed to happen. It was waiting for me. OpenSSL shows nothing at all while a passphrase is typed. A returned prompt with no message meant it had worked, and a "bad decrypt" error would have meant a wrong passphrase.

**Now:** I treat a silent prompt as "waiting for input" before assuming something is broken.

## Shutdown and reboot were refused

`poweroff` and `reboot` failed with "Operation inhibited" because the desktop session held a shutdown lock. I used `systemctl poweroff -i` and `systemctl reboot -i`, or the UTM power button.

## The VM booted into the Ubuntu installer

After a reboot, the VM showed the Ubuntu installer instead of my desktop. The installer ISO was still attached as a virtual CD and booted first. I chose "Boot from next volume" and my files were all there. I then removed the ISO in the UTM settings.

## Mistyped history command

`history tail -80` failed with `numeric argument required`. I had left out the pipe.

**Now:** I write it as `history | tail -80`.

## On the Mac side: hidden files

When I moved my repo files into place, `.gitignore` would not show up in Finder and could not be dragged. Files that start with a dot are hidden on macOS. One copy had also been saved as `.gitignore 2`, which Git does not read. I fixed it in Terminal with `mv ".gitignore 2" .gitignore` and checked with `ls -a`.

**Now:** I use Terminal for hidden files and check that `git status` does not list any key or certificate files before I commit.

## Habits I took from this

- Check file names with `ls` before every command that uses them.
- Use absolute paths.
- Work as a normal user in my home folder.
- Assume a silent prompt is waiting for me.
- Keep notes as I go, because rebuilding the steps afterwards is much harder.
