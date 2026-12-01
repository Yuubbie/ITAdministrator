# ITAdministrator – System Auditing Scripts

Student Name: Ubong Emmanuel James  
Programme: Tech4Youth Cybersecurity

## About the project

This project is a set of eight Windows batch scripts that an IT administrator can use to check the health and security of a Windows computer from the command line. Each script does one job, for example showing the computer's network details, listing the programs that are listening on network ports, or pulling failed sign-in attempts from the Security event log. The last script, the SysAdmin Dashboard, brings several of these jobs together in one menu and can also save reports as text, CSV and HTML.

The scripts only use tools that already come with Windows (`ipconfig`, `netstat`, `tasklist`, `sc`, `wevtutil`, `systeminfo` and PowerShell), so nothing has to be installed before using them.

| Script | What it does | Needs Administrator? |
| --- | --- | --- |
| `sys_info.bat` | Shows computer name, current user, CPU architecture, IPv4 address, subnet mask and default gateway | No |
| `health_monitor.bat` | Saves disk space, DHCP/DNS service status and the last 5 System errors to a dated `.log` file | No |
| `admin_menu.bat` | Small menu: flush DNS cache, show established connections, clean the user's temp files | No |
| `port_process_auditor.bat` | Lists every listening port with its PID and the program that owns it | No |
| `system_performance_audit.bat` | Full performance audit (system info, processes, disk, memory, CPU, uptime, threshold warnings) saved to TXT and CSV in `C:\ITAutomation` | No |
| `browser_extension_auditor.bat` | Lists the IDs of installed Chrome extensions so they can be checked against the Chrome Web Store | No |
| `failed_logon_detector.bat` | Reads the last 10 failed sign-ins (Event ID 4625) from the Security log | Yes |
| `sysadmin_dashboard.bat` | Menu-driven dashboard: performance audit, network device discovery, critical services, HTML report, remote port check / specs / restart, operations log | Yes for some options |

## Objectives

1. Collect basic system and network information quickly without opening several Windows tools.
2. Monitor system health (disk, memory, CPU, uptime and important services) and keep a record of each check in log and report files.
3. Spot security warning signs early: unknown programs listening on ports, suspicious browser extensions (for example crypto-wallet drainers) and repeated failed sign-ins that may mean a brute-force or password-spraying attack.
4. Practise automation with batch scripting: variables, `for /f` loops, menus with `goto`, output redirection (`>` and `>>`) and calling PowerShell from a batch file.
5. Bring the separate checks together in one dashboard that an administrator could use day to day.

## Implement steps

### 1. Get the scripts

1. Open this repository on GitHub, click the green **Code** button, then **Download ZIP**.
2. Extract the ZIP, for example to `C:\Users\<you>\Desktop\ITAdministrator`.
3. Open the `System-Auditing-Scripts` folder.

### 2. Run a script

* **Normal scripts:** double-click the `.bat` file. A black Command Prompt window opens, shows the results and waits with `Press any key to continue . . .`.
* **Scripts that need Administrator** (`failed_logon_detector.bat`, and `sysadmin_dashboard.bat` for best results): right-click the file and choose **Run as administrator**, then click **Yes** on the User Account Control prompt.
* To keep the window open and see any errors, you can also open Command Prompt, `cd` to the folder and type the file name, for example `sys_info.bat`.

### 3. What to expect from each script

| Script | Expected output |
| --- | --- |
| `sys_info.bat` | Green text with your computer name, user name, `AMD64` and the IPv4 / subnet / gateway lines from `ipconfig` |
| `health_monitor.bat` | Three progress lines `[1/3]`…`[3/3]` and a file like `ServerHealth_2026-12-01.log` in the same folder |
| `admin_menu.bat` | A menu with options 1–4. Option 1 shows `Successfully flushed the DNS Resolver Cache.` |
| `port_process_auditor.bat` | One line per listening port, e.g. `Protocol: TCP | Local Address: 0.0.0.0:135 | PID: 1234 | Process: svchost.exe` |
| `system_performance_audit.bat` | Progress lines `[1/8]`…`[8/8]`, then the paths of the report `.txt` and `.csv` in `C:\ITAutomation\Reports` |
| `browser_extension_auditor.bat` | A list of `Extension ID: <32 letters>` for each Chrome extension |
| `failed_logon_detector.bat` | Account name and source address lines for recent failed sign-ins, or nothing if there were none |
| `sysadmin_dashboard.bat` | A blue menu with options 0–7. It also creates `C:\ITAutomation\Scripts` with four helper PowerShell files on first run |

### 4. Test a security alert (optional)

To see the failed logon detector catch something, create a few failed sign-ins on purpose:

1. Open Command Prompt and run `runas /user:%COMPUTERNAME%\testuser cmd`, then type any wrong password. Repeat 3–5 times.
2. Run `failed_logon_detector.bat` as administrator. The failed attempts for `testuser` should now appear.

### 5. Run a script on a schedule (optional)

1. Open **Task Scheduler** > **Create Basic Task**.
2. Name it `Health Monitor`, choose **Daily**, pick a time.
3. Action: **Start a program**, browse to `health_monitor.bat`, and in **Start in** put the folder path so the log file is saved there.
4. Finish, then right-click the task > **Run** to test it.

## Your Recommendations for use

**How I recommend using the scripts**

* Use `sys_info.bat` and `port_process_auditor.bat` as a quick first look when troubleshooting a computer or when a machine is suspected of being compromised. Any listening program you do not recognise should be looked up before you trust it.
* Schedule `health_monitor.bat` or `system_performance_audit.bat` daily so there is a history of disk, memory and service status to compare when something goes wrong.
* Run `failed_logon_detector.bat` regularly on servers and shared PCs. Many failed sign-ins for one account, or from one source address, in a short time should be treated as a possible attack.
* Run `browser_extension_auditor.bat` on staff PCs, especially for anyone who uses crypto wallets or online banking, and remove any extension that cannot be matched to a trusted store listing.
* Only run these scripts on computers you own or are authorised to manage. The dashboard's remote options (port check, remote specs, remote restart) should only be pointed at machines in your own lab or organisation.
* Keep the `C:\ITAutomation` folder restricted to administrators, because the reports contain details about the system that an attacker would find useful.

**Improvements I noticed while testing and reading the code**

1. `sys_info.bat` prints `Current User :` twice; the second line uses `%Time_Zone%`, which is not a Windows variable, so it comes out empty. It should be labelled `Time Zone` and use `tzutil /g` instead.
2. `health_monitor.bat` uses `wmic` for disk space. `wmic` is deprecated and is not installed by default on newer Windows 11 builds, so that section can show `'wmic' is not recognized`. The PowerShell `Get-CimInstance Win32_LogicalDisk` command used in the other scripts is a better replacement. The log file name is also built from `%DATE%`, which depends on the computer's regional date format.
3. In `sysadmin_dashboard.bat`, the restart confirmation (`set /p CONFIRM` and `if /i "%CONFIRM%"=="Y"`) is inside one bracketed `if` block, so `%CONFIRM%` is read before the user types anything. The answer only takes effect the next time. Using `setlocal EnableDelayedExpansion` and `!CONFIRM!` fixes this. Because this option restarts another computer with `-Force`, it should be fixed before real use.
4. `failed_logon_detector.bat` uses `findstr /i "Account Name: Source Network Address: TimeCreated"`. Without `/c:`, findstr matches any one of those words, so it shows extra lines, and the text output uses `Date:` rather than `TimeCreated`. Better: `findstr /i /c:"Account Name:" /c:"Source Network Address:" /c:"Date:"`.
5. `browser_extension_auditor.bat` only checks the Chrome `Default` profile. It does not check other Chrome profiles or Microsoft Edge (`%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Extensions`). The line with only `echo` prints `ECHO is off.` and should be `echo.`.
6. `admin_menu.bat` deletes files in `%TEMP%` but leaves the sub-folders. `rd /s /q` on each sub-folder would clean it fully.
7. `port_process_auditor.bat` runs `tasklist` once per port, so it is slow on busy machines, and it only covers TCP because UDP ports never show `LISTENING`.

**Next steps for the project**

* Send the reports to one central place (for example a small web dashboard) so many computers can be compared.
* Add email or Teams/WhatsApp alerts when a threshold is crossed, such as low disk space or many failed sign-ins.
* Rewrite the larger scripts fully in PowerShell, which handles errors and structured data (CSV/JSON) better than batch.
