# Getting Started with ESPN NBA Fantasy Analyzer

## Installing Python

[Install Python 3 according to your OS.](https://wiki.python.org/moin/BeginnersGuide/Download). macOS comes with (deprecated) Python 2 installed. Install the current version of Python for ENFA.

***

## Installing ENFA

Run the following command to install ENFA dependencies.

```
python3 -m pip install pandas gspread gspread-formatting espn-api simple-term-menu
```

Required [Google gspread setup](https://docs.gspread.org/en/latest/oauth2.html) to allow pushing to Google Sheet. Do both **"Enable API Access for a Project"** and **"For Bots: Using Service Account"**.


To install ENFA, run:

```
git clone https://github.com/martincham/espn-nba-fantasy-analyzer
```

This will copy the espn-nba-fantasy-analyzer folder into your current directory.

## Setting Up

Inside your espn-nba-fantasy-analyzer folder run

```
python3 main.py
```

You first need your league ID from url: 

<img width="449" alt="Screenshot 2024-12-11 at 11 25 52 PM" src="https://github.com/user-attachments/assets/16fcd081-13ad-4066-b163-b1ff19c72d57" />

and Team Number from League --> Members:

<img width="215" alt="TeamNumbers" src="https://github.com/user-attachments/assets/39836531-daf3-49cd-ae8e-6587d41c33c6" />


