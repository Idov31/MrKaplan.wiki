## Description
This module contains every artifact that is file, why it is an artifact and why cleaning it up will help the attacker to stay hidden.<br /><br />

## Current Artifacts
> ### PowerShell History
This artifact contains everything that ran with PowerShell for each user, and therefore will help the blue teams to see everything that the attacker ran with PowerShell and since many attackers nowadays using PowerShell this has a potential to reveal a lot of information. To clean this artifact, MrKaplan saves a snapshot of the PowerShell history file in the first run and replacing it at the end.<br /><br />

> ### Prefetches
Prefetch is a file that helps to quickly load a program to the memory (when you first run any program it creates a prefetch for better execution time) by saving important data about the file (path, dlls, etc.), it also helps to the blue team to see what ran on the computer. To clean this artifact, MrKaplan checks the modification time and deleting it if it is within the selected time range.