# Learning from an SSH Honeypot: A Backdoor Attempt

What does a bot do when it finds an open SSH port? This walkthrough follows one, step by step, using logs from a Cowrie honeypot (on the T-Pot platform) on 11 August 2026.

## What you'll learn

- How to read Cowrie SSH logs
- How attackers try to keep access using SSH keys
- How to turn what you see into defences

## First, what is a honeypot?

A honeypot is a decoy system built to be attacked. **Cowrie** imitates an SSH server: the attacker thinks they have a real shell, while everything they type is recorded.

## Step 1: Spot the connections

One IP, `164[.]90[.]152[.]103`, connected three times:

| Time (local) | Session | Source port | What happened |
|---|---|---|---|
| 15:50:54 | `d490cd3a86d5` | 41284 | Connected, no commands captured |
| 16:01:41 | `9c808fdb4c67` | 44416 | Login attempt and commands |
| 16:01:45 | `e19839bd3391` | 54544 | Connected, no commands captured |

T-Pot tagged the IP as a "Known Attacker" in the United States. An IP location shows where the server is, not who is using it.

**Tip:** group events by session ID and source IP to see the whole story.

## Step 2: Identify the client

```
SSH-2.0-libssh_0.9.6
HASSH: f555226df1963d1d3c09daf865abdc9a
```

The first line is the client banner, which is easy to fake. **HASSH** is a fingerprint of the algorithms the client offers, so it can link connections even when the IP changes. It identifies the software, not a person.

## Step 3: Understand the login

```
first time for 164[.]90[.]152[.]103, need: 5
login attempt: root / test#123   (attempt 5)
```

(Lines simplified.)

This is a neat detail. `need: 5` comes from Cowrie's random-login mode (`AuthRandom`), which lets an attacker in after a chosen number of tries. So the fifth attempt most likely **succeeded on the fake system**, which is why commands followed. It says nothing about that password working on a real server.

## Step 4: Decode the commands

```bash
cd ~; chattr -ia .ssh; lockr -ia .ssh
```

| Part | Meaning |
|---|---|
| `cd ~` | Go to the home directory |
| `chattr -ia .ssh` | Remove the *immutable* and *append-only* attributes |
| `lockr -ia .ssh` | Try the same with `lockr`, which was not present on the honeypot |

```bash
# Attacker command, key shortened. Do not run.
cd ~ && rm -rf .ssh && mkdir .ssh && echo "ssh-rsa AAAA...[cut]... mdrfckr" >> .ssh/authorized_keys && chmod -R go= ~/.ssh && cd ~
```

| Part | Meaning |
|---|---|
| `rm -rf .ssh` | Delete existing SSH settings, including other people's keys |
| `mkdir .ssh` | Create a fresh folder |
| `echo ... >> authorized_keys` | Add the attacker's public key |
| `chmod -R go= ~/.ssh` | Remove group and other permissions, so SSH accepts the file |

**Why it matters:** with their key in `authorized_keys`, the attacker can log in again even after the password is changed.

## Step 5: Did it work?

No real system was affected. The key did not persist, but that is expected inside a honeypot, whose filesystem is emulated. On a real server with root access, these commands could well have succeeded.

The `mdrfckr` key comment is widely reported in public research on automated SSH campaigns, often linked to the "Outlaw" group. One session is not enough to attribute this one.

## Map it to MITRE ATT&CK

| Technique | ID |
|---|---|
| Brute Force: Password Guessing | T1110.001 |
| File and Directory Permissions Modification: Linux | T1222.002 |
| Account Manipulation: SSH Authorized Keys | T1098.004 |

## Defend your own server

In `/etc/ssh/sshd_config` (confirm key login works first, so you don't lock yourself out):

```
PermitRootLogin no
PasswordAuthentication no
```

Also:

- Use `fail2ban` or similar to slow down guessing.
- Search for the known key comment: `sudo grep -r "mdrfckr" /root/.ssh /home/*/.ssh`
- Alert on any change to `authorized_keys`.

## Indicators

| Type | Value |
|---|---|
| IP | `164[.]90[.]152[.]103` |
| HASSH | `f555226df1963d1d3c09daf865abdc9a` |
| Key comment | `mdrfckr` |
| Session artefact SHA-256 | `a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2` |

## Check yourself

1. Why is changing the password not enough after this attack?
2. Why is HASSH useful when the IP changes?
3. Why did the key disappear in the honeypot?

<details>
<summary>Answers</summary>

1. The attacker's key still allows login.
2. It fingerprints the SSH client software, which often stays the same.
3. The filesystem is emulated, so changes do not carry over like on a real server.

</details>
