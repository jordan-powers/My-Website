---
layout: post
title:  "NAS Backup using Restic"
date:   2026-11-24 11:30:00 -08:00
categories:
---

## Introduction

In my previous post [Backing up our Nas to B2]({% post_url 2022-10-02-nas-b2-backup %}), I explained how I set up a b2
backup for my WD My Cloud EX2 Ultra nas. While this has been working fine, I recently started using [restic](https://restic.readthedocs.io/en/latest/index.html)
to backup my personal computer and home server, and I wanted to bring this backup solution into alignment.

Using restic offers several advantages over the raw rclone approach I have been using. First, if a file is changed,
restic computes the difference and only needs to upload and save the difference. Second, restic offers native file
history, so even if a file is deleted it can still be recovered. Finally, restic repositories are automatically
compressed. I don't expect this to save a huge amount of storage (after all, I am mostly backing up mp4s and jpegs which
are already compressed), but b2 charges by the GB so I'd like to be as efficient as possible.

## Steps

### Step 1: Backblaze
Log in to the backblaze portal and create a new bucket to hold the backups. Then create a new application key for
restic, following the steps in the [Backblaze documentation](https://restic.readthedocs.io/en/latest/index.html).

Note: make sure to configure the lifecycle settings on the new bucket to "Keep only the last version of the file".
Otherwise, files deleted by restic will still hang around using up disk quota. Refer to the restic documentation at:
<https://restic.readthedocs.io/en/latest/030_preparing_a_new_repo.html#backblaze-b2>.

### Step 2: Binaries

Download the linux arm binaries for restic and resticprofile.

```bash
mkdir -p /mnt/HD/HD_a2/Nas_Prog/restic
cd /mnt/HD/HD_a2/Nas_Prog/restic

wget --no-check-certificate https://github.com/creativeprojects/resticprofile/releases/download/v0.35.0/resticprofile_0.35.0_linux_armv7.tar.gz
tar xvf resticprofile_0.35.0_linux_armv7.tar.gz resticprofile
rm resticprofile_0.35.0_linux_armv7.tar.gz

wget --no-check-certificate https://github.com/restic/restic/releases/download/v0.20.0/restic_0.20.0_linux_arm.bz2
bzip2 -d restic_0.20.0_linux_arm.bz2
rm restic_0.20.0_linux_arm.bz2
```

### Step 3: Config

Create a credentials file containing your b2 key from step 1.
```bash
cat << 'EOF' > /mnt/HD/HD_a2/Nas_Prog/restic/credentials
[default]
aws_access_key_id = XXXX
aws_secret_access_key = YYYY
EOF
chmod 600 /mnt/HD/HD_a2/Nas_Prog/restic/credentials
```

Create a password file containing the password for the repository.
```bash
./resticprofile generate --random-key > /mnt/HD/HD_a2/Nas_Prog/restic/password.txt
chmod 600 /mnt/HD/HD_a2/Nas_Prog/restic/password.txt
```

Make sure to also back up that generated password somewhere secure. I created an entry in my password manager.
If you loose that password, the backup cannot be recovered.

Setup the repository.
```bash
cd /mnt/HD/HD_a2/Nas_Prog/restic
AWS_SHARED_CREDENTIALS_FILE="./credentials" ./restic -r s3:s3.us-west-004.backblazeb2.com/powersnet-restic --password-file ./password.txt init
```


Restic uses a fair bit of temp storage during backup, but the filesystems holding the default tmpdir and cache
locations don't have much space available. The solution is to use a directory on the main nas disk for the temp storage.
```bash
mkdir -p /mnt/HD/HD_a2/Public/sync/restic/tmp
mkdir -p /mnt/HD/HD_a2/Public/sync/restic/cache
```

Create a resticprofile configuration. I put mine at `/mnt/HD/HD_a2/Public/sync/profiles.yml`.

```yaml
global:
  restic-binary: "/mnt/HD/HD_a2/Nas_Prog/restic/restic"

default:
  env:
    AWS_SHARED_CREDENTIALS_FILE: "/mnt/HD/HD_a2/Nas_Prog/restic/credentials"
    TMPDIR: "/mnt/HD/HD_a2/Public/sync/restic/tmp"
    RESTIC_CACHE_DIR: "/mnt/HD/HD_a2/Public/sync/restic/cache"
  repository: "s3:s3.us-west-004.backblazeb2.com/powersnet-restic"
  password-file: "/mnt/HD/HD_a2/Nas_Prog/restic/password.txt"

  backup:
    source:
      - "/mnt/HD/HD_a2/Public/Shared Pictures"
      - "/mnt/HD/HD_a2/Public/Shared Videos"
    exclude:
      - "/mnt/HD/HD_a2/Public/Shared Videos/Plex"

  forget:
    keep-daily: 60
    keep-monthly: 60
    prune: true
```

### Step 4: First Backup

This one will probably take a while, so let's run it before we set up the cron job.

Start with a dry-run.
```bash
cd /mnt/HD/HD_a2/Public/sync/
/mnt/HD/HD_a2/Nas_Prog/restic/resticprofile -c ./profiles.yml --dry-run backup --verbose
```

Assuming all is well, start the backup. Use nohup so that the process continues even if your ssh session disconnects.
```bash
cd /mnt/HD/HD_a2/Public/sync/
RESTIC_PROGRESS_FPS=0.016666 nohup /mnt/HD/HD_a2/Nas_Prog/restic/resticprofile -c ./profiles.yml backup --verbose 2>&1 > ./restic-backup.log
```

Monitor the progress in another terminal.
```bash
cd /mnt/HD/HD_a2/Public/sync/
tail -f restic-backup.log
```

### Step 5: Setup Scheduled Backups

We'll use the same trick from the previous backup instructions to configure a persistent cron task. Modify the file
`/usr/local/config/config.xml` and add an entry with the following:

```xml
<crond>
    <list>
        <count>7</count>
        <!-- ... -->
        <name id="9">restic_backup</name>
    </list>
    <!-- ... -->
    <restic_backup>
        <item id="1">
            <count>1</count>
            <method>3</method>
            <1>0</1>
            <2>1</2>
            <3>*</3>
            <4>*</4>
            <5>*</5>
            <run>/mnt/HD/HD_a2/Nas_Prog/restic/resticprofile --no-ansi -c /mnt/HD/HD_a2/Public/sync/profiles.yml run-schedule backup@default 2&gt;&amp;1 &gt;&gt; /mnt/HD/HD_a2/Public/sync/restic-backup.log</run>
        </item>
    </restic_backup>
</crond>
```

### Step 6: Verify backup from another PC

Log into B2 and create another application key with access to the restic bucket. Save it to a credentials file at
`%UserProfile%\.aws\credentials`.

```
[b2]
aws_access_key_id = XXXX
aws_secret_access_key = YYYY
```

From the command line, log into the bucket and list snapshots. When prompted, paste in repository password
(contents of `password.txt` from step 3).

```powershell
$Env:AWS_PROFILE = "b2"
restic -r "s3:s3.us-west-004.backblazeb2.com/powersnet-restic" snapshots
```

List files in the latest snapshot.

```powershell
$Env:AWS_PROFILE = "b2"
restic -r "s3:s3.us-west-004.backblazeb2.com/powersnet-restic" ls latest > files.txt
```

Restore a file from the latest snapshot.

```powershell
$Env:AWS_PROFILE = "b2"
restic -r "s3:s3.us-west-004.backblazeb2.com/powersnet-restic" restore "latest:/mnt/HD/HD_a2/Public" --target \Users\jordan\Desktop\restic-restore --include "Shared Videos/1999/1.99-12-03_22-42-39.00.mp4"
```
