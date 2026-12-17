https://killercoda.com/pawelpiwosz/course/gitFundamentals/git-01-installation



root@ubuntu:~$ subo apt update
Command 'subo' not found, did you mean:
  command 'sumo' from deb sumo (1.18.0+dfsg-3build2)
  command 'sudo' from deb sudo (1.9.15p5-3ubuntu5.24.04.2)
  command 'sudo' from deb sudo-ldap (1.9.15p5-3ubuntu5.24.04.2)
  command 'subs' from deb libsubtitles-perl (1.04-3)
Try: apt install <deb name>
root@ubuntu:~$ subo apt install git-y
Command 'subo' not found, did you mean:
  command 'subs' from deb libsubtitles-perl (1.04-3)
  command 'sudo' from deb sudo (1.9.15p5-3ubuntu5.24.04.2)
  command 'sudo' from deb sudo-ldap (1.9.15p5-3ubuntu5.24.04.2)
  command 'sumo' from deb sumo (1.18.0+dfsg-3build2)
Try: apt install <deb name>
root@ubuntu:~$ dpkg -l grep git
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version             Architecture Description
+++-==============-===================-============-===================================================
ii  git            1:2.43.0-1ubuntu7.5 amd64        fast, scalable, distributed revision control system
ii  grep           3.11-4build1        amd64        GNU grep, egrep and fgrep
root@ubuntu:~$ apt list git -a
Listing... Done
git/noble-updates,noble-security,now 1:2.43.0-1ubuntu7.5 amd64 [installed,automatic]
git/noble 1:2.43.0-1ubuntu7 amd64

root@ubuntu:~$ apt-cache pkgnames git
git-daemon-run
git-email
git-flow
git-annex-remote-rclone
git-mediawiki
git-restore-mtime
gitmagic
git
git-annex
gitinspector
git-credential-oauth
git-reintegrate
git-autofixup
gitlab-cli
git-merge-changelog
git-credential-azure
git-buildpackage
git-bump
git-mediate
gitless
git-pw
gitlint
git2cl
git-debrebase
git-absorb
gitit
gitso
git-secret
git-cola
git-quick-stats
gita
gitg
gitk
git-extras
git-buildpackage-rpm
git-crecord
git-build-recipe
git-delta
gitlab-rulez
git-imerge
git-publish
git-remote-gcrypt
git-repair
gitsome
git-filter-repo
git-daemon-sysvinit
gitpkg
git-evtag
git-big-picture
gitolite3
gitleaks
gitweb
git-evtag-tests
git-phab
git-debpush
gitbatch
git-all
git-delete-merged-branches
git-review
git-revise
git-cvs
git-sizer
git-doc
git-dpm
git-ftp
gitlabracadabra
git-gui
git-hub
git-lfs
git-man
git-secrets
gitbrute
git-svn
git-crypt
root@ubuntu:~$ apt install -y git
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
git is already the newest version (1:2.43.0-1ubuntu7.5).
git set to manually installed.
The following package was automatically installed and is no longer required:
  squashfs-tools
Use 'apt autoremove' to remove it.
0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
root@ubuntu:~$ git --version
git version 2.43.0
root@ubuntu:~$ git config --global user.name "Nguyen Van A"
root@ubuntu:~$ git config --global user.email "nguyenvana@gmail.com"
root@ubuntu:~$ git config --global init.defaultBranch main
root@ubuntu:~$ git config --global core.editor "nano"
root@ubuntu:~$ git config --global core.autorlf input
root@ubuntu:~$ git config --list
user.name=Nguyen Van A
user.email=nguyenvana@gmail.com
init.defaultbranch=main
core.editor=nano
core.autorlf=input
root@ubuntu:~$ git config --list --show-origin
file:/root/.gitconfig   user.name=Nguyen Van A
file:/root/.gitconfig   user.email=nguyenvana@gmail.com
file:/root/.gitconfig   init.defaultbranch=main
file:/root/.gitconfig   core.editor=nano
file:/root/.gitconfig   core.autorlf=input
root@ubuntu:~$ git config user.name
Nguyen Van A
root@ubuntu:~$ git config user.email
nguyenvana@gmail.com
root@ubuntu:~$ cat ~/.gitconfig
[user]
        name = Nguyen Van A
        email = nguyenvana@gmail.com
[init]
        defaultBranch = main
[core]
        editor = nano
        autorlf = input
root@ubuntu:~$ git config --global user.name "Nguyen Van B"
root@ubuntu:~$ git config user.name
Nguyen Van B
root@ubuntu:~$ mkdir du-an-moi
root@ubuntu:~$ cd du-an-moi
root@ubuntu:~/du-an-moi$ git init
Initialized empty Git repository in /root/du-an-moi/.git/
root@ubuntu:~/du-an-moi$ cd..
cd..: command not found
root@ubuntu:~/du-an-moi$ cd ..
root@ubuntu:~$ git init du-an-demo
Initialized empty Git repository in /root/du-an-demo/.git/
root@ubuntu:~$ cd du-an-moi
root@ubuntu:~/du-an-moi$ ls -la
total 12
drwx------ 3 root root 4096 Dec 17 04:18 .
drwx------ 6 root root 4096 Dec 17 04:19 ..
drwx------ 7 root root 4096 Dec 17 04:18 .git
root@ubuntu:~/du-an-moi$ cd ~
root@ubuntu:~$ git clone http://github.com/libgit2/libgit2.git
Cloning into 'libgit2'...
warning: redirecting to https://github.com/libgit2/libgit2.git/
remote: Enumerating objects: 136838, done.
remote: Counting objects: 100% (136838/136838), done.
remote: Compressing objects: 100% (37668/37668), done.
remote: Total 136838 (delta 97327), reused 136352 (delta 96871), pack-reused 0 (from 0)
Receiving objects: 100% (136838/136838), 74.12 MiB | 17.28 MiB/s, done.
Resolving deltas: 100% (97327/97327), done.
root@ubuntu:~$ cd libgit2
root@ubuntu:~/libgit2$ git status  
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
root@ubuntu:~/libgit2$ cd ~
root@ubuntu:~$ git clone https://github.com/libgit2/libgit2.git thu-muc-tuy-chinh
Cloning into 'thu-muc-tuy-chinh'...
remote: Enumerating objects: 136838, done.
remote: Counting objects: 100% (136838/136838), done.
remote: Compressing objects: 100% (37668/37668), done.
remote: Total 136838 (delta 97327), reused 136352 (delta 96871), pack-reused 0 (from 0)
Receiving objects: 100% (136838/136838), 74.12 MiB | 17.22 MiB/s, done.
Resolving deltas: 100% (97327/97327), done.
root@ubuntu:~$ git clone --bare https://github.com/libgit2/libgit2.git libgit2.git
Cloning into bare repository 'libgit2.git'...
remote: Enumerating objects: 136838, done.
remote: Counting objects: 100% (136838/136838), done.
remote: Compressing objects: 100% (37667/37667), done.
remote: Total 136838 (delta 97319), reused 136361 (delta 96872), pack-reused 0 (from 0)
Receiving objects: 100% (136838/136838), 74.06 MiB | 17.93 MiB/s, done.
Resolving deltas: 100% (97319/97319), done.
root@ubuntu:~$ cd ~/thu-muc-tuy-chinh
root@ubuntu:~/thu-muc-tuy-chinh$ git-remote -v
git-remote: command not found
root@ubuntu:~/thu-muc-tuy-chinh$ git remote-v
git: 'remote-v' is not a git command. See 'git --help'.

The most similar command is
        remote-fd
root@ubuntu:~/thu-muc-tuy-chinh$ git remote -v
origin  https://github.com/libgit2/libgit2.git (fetch)
origin  https://github.com/libgit2/libgit2.git (push)
root@ubuntu:~/thu-muc-tuy-chinh$ cd ~/du-an-moi
root@ubuntu:~/du-an-moi$ git remote add origin https://github.com/Nguyen Van B/du-an-moi.git
usage: git remote add [<options>] <name> <url>

    -f, --[no-]fetch      fetch the remote branches
    --[no-]tags           import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --[no-]track <branch>
                          branch(es) to track
    -m, --[no-]master <branch>
                          master branch
    --[no-]mirror[=(push|fetch)]
                          set up remote as a mirror to push to or fetch from

root@ubuntu:~/du-an-moi$ git remote -v
root@ubuntu:~/du-an-moi$ cd !~~
bash: !~~: event not found
root@ubuntu:~/du-an-moi$ cd ~
root@ubuntu:~$ mkdir bai-tap-git 
root@ubuntu:~$ cd bai-tap-git 
root@ubuntu:~/bai-tap-git$ git init
Initialized empty Git repository in /root/bai-tap-git/.git/
root@ubuntu:~/bai-tap-git$ cat .git/config
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
root@ubuntu:~/bai-tap-git$ cd ~
root@ubuntu:~$ git clone https://github.com/octocat/Spoon-Knife.git du-an-moi-clone
Cloning into 'du-an-moi-clone'...
remote: Enumerating objects: 16, done.
remote: Total 16 (delta 0), reused 0 (delta 0), pack-reused 16 (from 1)
Receiving objects: 100% (16/16), done.
Resolving deltas: 100% (3/3), done.
root@ubuntu:~$ cd du-an-moi-clone 
root@ubuntu:~/du-an-moi-clone$ git remote -v
origin  https://github.com/octocat/Spoon-Knife.git (fetch)
origin  https://github.com/octocat/
