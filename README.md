# ITAdministrator – System Auditing Scripts

Student Name: Ubong Emmanuel James  
Programme: Tech4Youth Cybersecurity

## About the project

This project is a set of eight Windows batch scripts that an IT administrator can use to check the health and security of a Windows computer from the command line. Each script does one job, for example showing the computer's network details, listing the programs that are listening on network ports, or pulling failed sign-in attempts from the Security event log. The last script, the SysAdmin Dashboard, brings several of these jobs together in one menu and can also save reports as text, CSV and HTML.

The scripts only use tools that already come with Windows (`ipconfig`, `netstat`, `tasklist`, `sc`, `wevtutil`, `systeminfo` and PowerShell), so nothing has to be installed before using them.

I tested every script on my own laptop (Windows 11 Pro, build 26300, HP EliteBook 840 G8) on 1 December 2026. The results, including the problems I found, are in the Implement steps section and the screenshots are in the [`screenshots`](screenshots) folder.

| Script | What it does | Needs Administrator? |
| --- | --- | --- |
| `sys_info.bat` | Shows computer name, current user, CPU architecture, IPv4 address, subnet mask and default gateway | No |
| `health_monitor.bat` | Saves disk space, DHCP/DNS service status and the last 5 System errors to a dated `.log` file | No |
| `admin_menu.bat` | Small menu: flush DNS cache, show established connections, clean the user's temp files | No |
| `port_process_auditor.bat` | Lists every listening port with its PID and the program that owns it | No |
| `system_performance_audit.bat` | Full performance audit (system info, processes, disk, memory, CPU, uptime, threshold warnings) saved to TXT and CSV in `C:\ITAutomation\Reports` | No |
| `browser_extension_auditor.bat` | Lists the IDs of installed Chrome extensions so they can be checked against the Chrome Web Store | No |
| `failed_logon_detector.bat` | Reads the last 10 failed sign-ins (Event ID 4625) from the Security log | Yes |
| `sysadmin_dashboard.bat` | Menu-driven dashboard: performance audit, network device discovery, critical services, HTML report, remote port check / specs / restart, operations log | Yes for some options |

## Objectives

1. Collect basic system and network information quickly without opening several Windows tools.
2. Monitor system health (disk, memory, CPU, uptime and important services) and keep a record of each check in log and report files.
3. Spot security warning signs early: unknown programs listening on ports, suspicious browser extensions (for example crypto-wallet drainers) and repeated failed sign-ins that may mean a brute-force or password-spraying attack.
4. Practise automation with batch scripting: variables, `for /f` loops, menus with `goto`, output redirection (`>` and `>>`) and calling PowerShell from a batch file.
5. Bring the separate checks together in one dashboard that an administrator could use day to day.
6. Test the scripts on a real machine and record what works, what breaks and why.

## Implement steps

### 1. Download and unblock the scripts

I did this in an **Administrator PowerShell** window so that all eight scripts, including the two that need admin rights, could run in the same place.

1. On this repository page click **Code** > **Download ZIP**.
2. Open PowerShell as Administrator and run:

```powershell
cd $env:USERPROFILE\Downloads
Expand-Archive .\ITAdministrator-main.zip -DestinationPath . -Force
cd .\ITAdministrator-main\System-Auditing-Scripts
Get-ChildItem *.bat | Unblock-File
dir
```

`Unblock-File` removes the "downloaded from the internet" mark so Windows does not block the scripts. `dir` should list the eight `.bat` files.

3. In PowerShell a batch file is run with `.\` in front of the name, for example `.\sys_info.bat`. (In Command Prompt you can type the name on its own.)

### 2. Run and test each script

| # | Command | What happened on my PC | Result | Screenshot |
| --- | --- | --- | --- | --- |
| 1 | `.\sys_info.bat` | Showed `CLIENT04`, user `HP`, `AMD64` and four network adapters (WiFi 10.20.69.154 with gateway 10.20.68.1, VirtualBox 192.168.56.1, Hyper-V CyberLab 10.10.10.1, Hyper-V Default Switch 172.26.112.1). The second "Current User" line was empty. | Works, one bug | 01 |
| 2 | `.\port_process_auditor.bat` | Listed every listening TCP port with its program, e.g. 135 `svchost.exe`, 445 `System` (SMB), 623/16992 `LMS.exe` (Intel AMT), 2179 `vmms.exe` (Hyper-V), 127.0.2.2:53 `warp-svc.exe` (Cloudflare WARP DNS). Took about 30 seconds. | Works | 02, 03 |
| 3 | `.\health_monitor.bat` | Failed. Errors `'Log' is not recognized`, `'DNS)...' is not recognized` and many `The system cannot find the path specified.` No log file was created and the script stopped at the service check. | Broken on my PC | 04, 05 |
| 4 | `.\browser_extension_auditor.bat` | Printed `ECHO is off.` and **no extensions at all**. A manual check showed I have 11 Chrome profiles holding 40 extension folders, but none in `Default`, which is the only profile the script reads. | Runs, but misses everything | 06, 07 |
| 5 | `.\admin_menu.bat` | Option 1 printed `Successfully flushed the DNS Resolver Cache.` Option 2 listed my live connections (mostly Chrome on ports 443 and 5228, Cloudflare WARP on 853). Typing a command with quotes at the menu prompt crashed the script with `eq was unexpected at this time.` | Works, input bug | 08–11 |
| 6 | `.\system_performance_audit.bat` | All 8 steps finished and created `Client04_Performance_20261201_170257.txt` and a matching `.csv` in `C:\ITAutomation\Reports`. Disk C: 41.52% free, CPU load 9%, threshold checks OK. The memory section showed `Total RAM GB: 16112.43` for a 16 GB laptop. | Works, wrong units | 12, 13 |
| 7 | `.\failed_logon_detector.bat` | After 3 failed `runas /user:%COMPUTERNAME%\testuser cmd` attempts, the script showed each Event 4625 with `Account Name: testuser` and `Source Network Address: ::1`. It also printed a lot of unrelated lines and no time for each event. | Works, noisy output | 14–16 |
| 8 | `.\sysadmin_dashboard.bat` | See the next table. | Partly works | 17–24 |

**SysAdmin Dashboard options**

| Option | What happened | Result |
| --- | --- | --- |
| 1 Performance audit | Report saved, but `'Uptime' is not recognized` and `'CPU...' is not recognized` appeared on screen. | Works, `&` bug |
| 2 Network scan | Listed about 40 devices on the shared guest WiFi I was connected to, from the ARP cache, plus broadcast/multicast addresses. It reported my "Admin IP" as `192.168.56.1` (the VirtualBox adapter, not my WiFi) and showed no hostnames. The action was not written to the operations log. | Partly works (screenshot kept private because it shows other people's MAC addresses) |
| 3 Services and errors | DHCP, DNS, Event Log, Server and Workstation Running; WinRM and Windows Update Stopped; 5 recent System errors listed. Not written to the operations log. | Works, `&` bug |
| 4 HTML report | Opened in the browser but showed raw CSS and `^` symbols instead of a styled page. The data (OS, CPU, disk, log) was correct. | Broken layout |
| 5 → 1 Port check on `127.0.0.1` | `Port 445 : True`, all others (22, 80, 443, 3389, 5985) `False`. This matches the port auditor. | Works |
| 5 → 2 Remote specs on `127.0.0.1` | Red error `Connecting to remote server 127.0.0.1 failed ... WinRM`. Expected, because WinRM is stopped. | Works as designed (needs WinRM) |
| 5 → 3 Remote restart | Not tested on purpose (see recommendation 3). | Not tested |
| 6 Operations log | Showed launch, audit, HTML report, port scan and remote specs, but **not** the network scan or services check. | Works, but incomplete |

### 3. Testing the failed logon detector safely

To give the detector something to find without attacking anyone, I created failed sign-ins on my own PC:

```powershell
runas /user:$env:COMPUTERNAME\testuser cmd
```

and typed a wrong password three times (each time Windows answers `1326: The user name or password is incorrect.`). Then `.\failed_logon_detector.bat` showed all three Event 4625 entries.

### 4. Checking a suspicious connection

When `admin_menu.bat` option 2 shows a connection, the last number is the PID. To see which program it belongs to:

```powershell
tasklist /fi "PID eq 15276"
```

On my PC this returned `chrome.exe`.

### 5. Running a script on a schedule (optional)

1. Open **Task Scheduler** > **Create Basic Task**.
2. Give it a name, choose **Daily** and a time.
3. Action: **Start a program**, browse to the `.bat` file, and put the script's folder in **Start in**.
4. Finish, then right-click the task > **Run** to test it.

`system_performance_audit.bat` is the best choice for this, because it worked fully on my PC.

## Your Recommendations for use

**How I recommend using the scripts**

* Use `sys_info.bat` and `port_process_auditor.bat` as a quick first look when troubleshooting a computer or when a machine is suspected of being compromised. Any listening program you do not recognise should be looked up before you trust it. On my PC this showed Intel AMT (`LMS.exe`, ports 623 and 16992) listening on all networks, which is worth disabling on laptops that do not use it.
* Use `system_performance_audit.bat` for regular health checks. It was the most reliable script in my testing and builds its file names in a way that works on any regional date format.
* Run `failed_logon_detector.bat` regularly on servers and shared PCs. Many failed sign-ins for one account (brute force), or a few failures each for many accounts from one address (password spraying), should be treated as a possible attack.
* Do not rely on `browser_extension_auditor.bat` as it is. On my PC it reported 0 extensions when 40 were installed, which could give an administrator false confidence that a machine is clean.
* Only run these scripts on computers you own or are authorised to manage. I tested the dashboard's remote options only against my own PC (`127.0.0.1`) and did not scan other people's devices.
* Keep `C:\ITAutomation` restricted to administrators and do not publish the reports. My full report contained my Windows Product ID, every running program and all my internal IP addresses, which is why I have not uploaded it here.

**Problems I found and how to fix them**

1. **`&` in messages breaks the scripts** (`health_monitor.bat` and five places in `sysadmin_dashboard.bat`). In batch, `&` starts a new command, so `echo Checking DHCP & DNS` prints half the line and then tries to run `DNS` as a program. In the dashboard two of these lines are the ones that write to the operations log, so the network scan and services check are never logged. Fix: write `^&` or the word "and".
2. **File names built from `%DATE%` fail on non-US date formats** (`health_monitor.bat`). My PC's date is `01/12/2026`, so `%DATE:~4,2%` returns `2/` and the log name becomes `ServerHealth_2026-2/-02.log`, which Windows treats as a missing folder. No log is created. Fix: use `powershell -NoProfile -Command "Get-Date -Format yyyyMMdd"` as `system_performance_audit.bat` does.
3. **Remote restart confirmation does not work properly** (`sysadmin_dashboard.bat`). `set /p CONFIRM` and `if /i "%CONFIRM%"=="Y"` are inside the same bracketed block, so `%CONFIRM%` is read before the user answers and the previous answer is used instead. Because this option force-restarts another computer, it should be fixed with `setlocal EnableDelayedExpansion` and `!CONFIRM!` before it is ever used. I did not test it for that reason.
4. **Broken HTML report** (`sysadmin_dashboard.bat` option 4). The `^<` and `^>` escapes are inside double quotes, where cmd does not remove the `^`, so the HTML file contains `^<html^>` and the browser shows the code as text. Fix: write the PowerShell helper files with plain `<` `>` inside quotes, or ship the `.ps1` files separately instead of generating them with `echo`.
5. **Menus crash on unexpected input** (`admin_menu.bat`, `sysadmin_dashboard.bat`). Input containing quotes breaks `if "%choice%"=="1"`. This is a simple example of trusting user input, the same family of problem as command injection. Fix: check the input before using it, for example accept only a single digit.
6. **Browser extension auditor checks only one profile and one browser.** It reads only `Chrome\User Data\Default\Extensions`. It should loop through every `Profile *` folder and also check Microsoft Edge (`%LOCALAPPDATA%\Microsoft\Edge\User Data`). The bare `echo` line should be `echo.`.
7. **Memory shown in the wrong unit** (`system_performance_audit.bat` section 4). Windows reports memory in KB; dividing by 1024 once gives MB, but the label says GB (`Total RAM GB: 16112.43`). Fix: divide by `1MB` (1024 × 1024). The percentage is still correct.
8. **Failed logon output is noisy and has no time.** `findstr /i "Account Name: Source Network Address: TimeCreated"` matches any one of the words, and the text output uses `Date:` not `TimeCreated`. Fix: `findstr /i /c:"Account Name:" /c:"Source Network Address:" /c:"Date:"`.
9. **Network scan uses the wrong adapter and is not a real scan.** It takes the first non-loopback adapter (VirtualBox on my PC) and reads the ARP cache, so it only shows devices the PC has recently talked to, plus broadcast addresses, and no hostnames. Fix: pick the adapter that has a default gateway, filter out `224.*`, `239.*` and `.255` addresses, and use `Resolve-DnsName` for hostnames.
10. **Smaller issues:** `sys_info.bat` labels the time zone line "Current User" and uses `%Time_Zone%`, which does not exist (use `tzutil /g`); `tasklist` cuts long names (`AppleMobileDeviceService.`); `port_process_auditor.bat` only covers TCP; `admin_menu.bat` leaves sub-folders in `%TEMP%`; `health_monitor.bat` uses `wmic`, which is deprecated in Windows 11.

**Next steps for the project**

* Fix the problems above, starting with 1, 2 and 3, and re-test on more than one Windows PC with different regional settings.
* Send the reports from many computers to one central place so they can be compared.
* Add alerts when a threshold is crossed, such as low disk space or many failed sign-ins.
* Move the larger scripts fully to PowerShell, which handles errors and structured data (CSV/JSON) better than batch.
