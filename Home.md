# Getting Started with ESPN NBA Fantasy Analyzer
### [**Video setup](https://www.youtube.com/watch?v=rRVzx607mJM)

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

Inside your espn-nba-fantasy-analyzer folder run the tool with:

```
python3 main.py
```

Running this the first time will create a settings.txt. Edit the "leagueId" and "teamNumber". If your league is private, you also need [SWID and espnS2](https://github.com/cwendt94/espn-api/discussions/150). You can either edit settings.txt manually and rerun _python3 main.py_, or navigate to _[4] Settings -> [1] Set ESPN info_ to set them inside the utility.
 (See [this wiki page](https://github.com/martincham/espn-nba-fantasy-analyzer/wiki/Settings-Details) for more info on settings.txt and things you can customize.)


You first need your league ID from url: 

<img width="449" alt="Screenshot 2024-12-11 at 11 25 52 PM" src="https://github.com/user-attachments/assets/16fcd081-13ad-4066-b163-b1ff19c72d57" />

and Team Number from League --> Members:

<img width="215" alt="TeamNumbers" src="https://github.com/user-attachments/assets/39836531-daf3-49cd-ae8e-6587d41c33c6" />

Make sure you have [gspread setup](https://docs.gspread.org/en/v6.1.3/oauth2.html). 

## Running the Utility

First **load your league**:

```
ESPN Fantasy BBALL Analyzer
> [1] Load/Refresh League
  [2] Google Sheets Menu
  [3] Trade Machine
  [4] Settings

  [6] Exit
```

You should see a similar message if it worked:

```
ESPN Fantasy League: Basketball Heads
Season: 2025
Last refreshed: Wed Dec 18 20:41:05 2024
```

Now you can go into the Google Sheet menu and **1. Initialize** and then **2. Push Google Sheet**

```
Google Sheet:
  [1] Push Google Sheet
 > [2] Initialize/Reformat Google Sheet
  [3] Clear Google Sheet
  [4] Set Sheet Name

  [6] Back
```






