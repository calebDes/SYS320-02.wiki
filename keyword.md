# storyline : promt that allows the user to specify keyword or phrase to search

# directory to save files:
$myDir = "C:\Users\Caleb\Desktop\"

# List all avalible windows event logs
Get-EventLog -list

# create prompt to allow user to select log to view
$readLog = Read-Host -Prompt "Please select a log"

#create prompt to allow user to pick specific word to search
$word = Read-Host -Prompt "Please select a word to search for"

# Print results
Get-EventLog -LogName $readLog -Newest 40 | where {$_.Message -ilike "*$word*" } | export-csv -NoTypeInformation
-Path "$myDir\securityLogs.csv"