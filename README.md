## RTW Script w/o Excel Requirement [TESTING]
I've added updated both the "Import-Excel" (no Excel installation required for script/output) and the "Excel.exe" required version, added a couple of common webshell file 
extensions, and filtered out Excel "illegal" characters for the "Import-Excel" version: 

[rtw-script-import-excel-rev3](https://github.com/secure-cake/rapid-endpoint-investigations/blob/main/rtw-script-import-execl-rev3.ps1)<br />
[rtw-script-excel-exe-rev-1](https://github.com/secure-cake/rapid-endpoint-investigations/blob/main/rtw-script-excel-exe-rev-1)

### NOTE: 
"Import-Excel" version requires "Install-Module ImportExcel" be run once on your Analyst System. 
"Import-Excel" does not filter illegal Excel characters automatically, whereas Excel COM Add-In does. So I've added filtering, as above, for the "Import-Excel" version. 

## RTW Script UPDATES
See "rtw-script-excel-exe-rev-1" above, with the only change being addition of a couple webshell file extensions to the "executable file list."
- Reduces the necessity to review/update variables:
- -  Now prompts for "case name" input
  -  Defaults to "15 days" prior to current date for EVTX triage processing/output
- Removes errors if "D, E, F" MFT files are not present 
- Improves performance by streamlining EVTX processing
- Combines "netstat, pslist, dnscache, services, autoruns, executable-file hashes" to a single Workbook for review/analysis
- LAST BUT NOT LEAST: Sorts all Worksheets in the "web-exe-evtx" Workbook by date/time automatically!!!

## Rapid Endpoint Investigations - WIKI
The previous README, with REI details, walk-through, extra links, etc. are now in the WIKI!<br />
Check out the Wiki for some related, misc items: [HERE](https://github.com/secure-cake/rapid-endpoint-investigations/wiki/REI-Wiki-Part-1:-Intro)<br />
