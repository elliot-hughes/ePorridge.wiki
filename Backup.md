# Instructions
1. Log in: `ssh webmaster@hcal.cern.ch`.
1. Enter the scripts directory: `cd scripts`.
1. Run the backup script: `bash backup_eporridge.sh`.
1. A compressed file containing a backup of the database and the HTML will appear, labeled `backup_eporridge_yymmdd_hhmmss.tgz`.

# Details
The backup script is not particularly smart. It only backs up the list of databases specified within itself. This list is accurate as of January 2016. To modify this list, just edit the script.