# PS4_db_Rebuilder_EXT-0.3
Ps4 built-in database rebuilder has the tendency to remove fpkg from the database. This will repopulate the database with them!  This repository is a modification of the Zer0xFF repository (https://github.com/Zer0xFF/PS4_db_rebuilder) but with the improvement that it now processes all games and homebrews (RetroArch, Ps4-Xplorer, PS2 games, ...).

Requirement

    Python (preferably 3.0+)

Instructions

    Recursively clone (git clone <url> --recursive) this repo or download a release (https://github.com/aizenar/PS4_db_Rebuilder_EXT/releases/download/v0.1/PS4_db_Rebuilder_EXT-0.1.zip)

    Start FTP server on the PS4

    Run the python script through terminal/cmdline or Powershell:
    Version 	Command
    5.05 	               python3 fix_db.py [PS4_IP] --port [PS4_FTP_PORT] --fw 5.05
    6.72 - 9.00 	       python3 fix_db.py [PS4_IP] --port [PS4_FTP_PORT]
    11.00                  python3 fix_db.py [PS4_IP] --port [PS4_FTP_PORT]
    12.00 - 12.02          python3 fix_db.py [PS4_IP] --port [PS4_FTP_PORT]
    Wait for the script to finish, then logout of the PS4 user without closing the browser

    Log back in and all your games should be there again

Changes

    Original Repo https://github.com/Zer0xFF/PS4_db_rebuilder
    Update fix_db.py so now it also processes homebrew applications and other installed packages (PS2 games, ...)
    Update fix_db.py so now you can use a custom FTP port
    Update fix_db.py so now is compatible with FW 12.00 - 12.02

Possible problems

    I ran the script but it gave error 505:                    Solution - delete the app.db file in your PS4 and run the script again
    I'm not seeing all my apps in the menu:                    Solution - is to go to Settings / System on your PS4 and check that the icons displayed aren't limited.
    I try to run the script but it says it is not recognized:  Solution: try using the tab key to autocomplete the file to run.



