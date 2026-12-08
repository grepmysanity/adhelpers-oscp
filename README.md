# OSCP AD helper scripts

Copy this whole folder to a Linux host and run the scripts from any working directory. Keep `adcommon.sh` and `adreport.py` beside `adlow` and `adhigh`; both scripts load them by their own path. No target IP, domain, username, password, or hash is bundled.

## Requirements

- Bash, Python 3, and standard GNU/Linux tools (`readlink`, `realpath`, `timeout`, `grep`, `awk`, `sed`, `sort`, `tee`). These scripts target Kali or a similar Linux environment.
- `adlow`: NetExec (`nxc`), Impacket commands `impacket-GetUserSPNs` and `impacket-GetNPUsers`, and OpenLDAP `ldapsearch`.
- `adhigh`: NetExec (`nxc`).
- `hostgen`: NetExec for SMB discovery; OpenLDAP `ldapsearch` and `dig` provide fallback discovery. At least one discovery method must return a usable name. Writing `/etc/hosts` requires root or `sudo`.
- Optional `adlow` steps use `kerbrute`, `certipy-ad`, `bloodhound-ce-python`, and `ntpdate`. Missing optional tools are reported and their steps are skipped.

Executable permissions are already set on `adlow`, `adhigh`, and `hostgen`. If your transfer method removes them, run `chmod +x adlow adhigh hostgen` in this folder.

## Examples

Use only target IPs and credentials in your authorized scope. Supply the target details at run time:

```bash
./adlow -d example.test -D 192.0.2.10 --dry-run
./adlow -d example.test -D 192.0.2.10 -u USER -p 'PASSWORD' -t assigned-ips.txt
./adhigh -d example.test -D 192.0.2.10 -u USER -p 'PASSWORD' -t assigned-ips.txt
./hostgen -n 192.0.2.10
```

`-t` files contain one assigned IP per line. `adlow` also accepts `-U` for usernames and `-C` for assigned computer FQDNs. Use `--help` for each script's options. The AD scripts save private evidence under `~/exam/evidence/ad/` by default; `-o DIR` chooses a new output directory. `--report FILE.html` creates an HTML report. Those outputs can contain credentials or other sensitive findings, so review them before sharing. Passing a password on the command line may expose it in shell history and process listings.

`hostgen -n` is a dry run for file changes, but it still queries the supplied hosts. A normal `hostgen` run appends discovered names to `/etc/hosts`; `hostgen -c IP` removes entries with that IP after making a backup. Set `HOSTGEN_DNS_SERVER` when the system resolver cannot reach the assigned DNS server.

## Exam use

These are static scripts with no AI service or chatbot connection. OffSec prohibits using AI chatbots and LLMs during the OSCP+ exam and report phase. Do not use an AI assistant to run, interpret, or revise them during those phases. The scripts do not obtain proof files or produce the required interactive-shell screenshots. Follow the current Exam Guide for proof and documentation requirements.

The scripts default to the supplied DC and explicitly listed IPs. `adlow` limits Certipy to directory-only discovery on that DC; it does not inspect CA web services. BloodHound uses DC-only collection unless `-C` supplies an allowlist of assigned computer FQDNs, and automatic Global Catalog selection is disabled. Check the Exam Control Panel scope and the behavior of installed tool versions before running them.

NetExec modules can save retrieved credentials in NetExec's own local database in addition to these scripts' private evidence directory. Review both locations before sharing or deleting any output.

Check the current exam rules and your authorization before using these scripts. Tool availability, output formats, and target behavior vary across systems, so review the evidence and any failed steps rather than treating an empty result as proof that nothing exists.
