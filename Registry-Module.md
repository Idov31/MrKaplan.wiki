## Description
This module contains every artifact that is registry key, why it is an artifact and why cleaning it will help an attacker to stay hidden.<br /><br />

## Current Artifacts
> ### BAM Key
This key contains everything that a user ran and when did he run it. The key is under HKEY_LOCAL_MACHINE and contains this data for each SID.<br /> MrKaplan resolving every username to its SID and deleting the data that created within the defined time range.<br /><br />

> ### UserAssist Key
This key contains information about everything that the user ran and when did he run it. The program name is saved as ROT13 and each program contains execution time, location and etc. MrKaplan resolving every username to its SID and deleting the data that created within the defined time range.<br /><br />

> ### ComDlg32 Key
This key contains The MRU keys, which keep information about files that were saved by the Windows Explorer dialog, and the programs that saved them.<br />
MrKaplan saves a snapshot of this key and restores it at the end of the operation.<br /><br />

> ### AppCompatCache Key
This key contains information about recently executed binaries. MrKaplan saves a snapshot of this key and restores it at the end of the operation.<br /><br />