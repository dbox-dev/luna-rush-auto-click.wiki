# Luna rush auto click

![Luna Rush auto click](https://badgen.net/badge/LunaRushAutoClick/main/green?icon=pypi) 
![Release](https://badgen.net/github/release/dbox-dev/luna-rush-auto-click)
![License](https://badgen.net/github/license/dbox-dev/luna-rush-auto-click)
![Last Commit](https://badgen.net/github/last-commit/dbox-dev/luna-rush-auto-click/main)
![Fork](https://badgen.net/github/forks/dbox-dev/luna-rush-auto-click)
![Stars](https://badgen.net/github/stars/dbox-dev/luna-rush-auto-click)

![Windows](https://badgen.net/badge/Windows/Support/green?icon=windows) ![Linux](https://badgen.net/badge/Linux/Not%20Support/red?icon=terminal) ![Max OS](https://badgen.net/badge/Mac%20OS/Not%20Support/red?icon=apple)

## Donate
#### Smart Chain Wallet(BUSD/BNB)
> 0xc0A75D88D49D38fFa0E96EA2ec808965cF090521

### Features
- Login to the game automatically
- Automatically find heroes with energy and go to boss hunt.
- Automatically change the map
- Switch to another tab to save the computer energy and switch back when it's time to boss hunt
- Support multiple screen
- Team arrangement system
- Brake time system

### Computer and Browser settings
- Unlock your Metamask
- Change your chrome browser color to default color.
- Chrome browser zoom 100%
- Chrome browser Open 2 tabs first tab is game and second tab is another(empty tab or anything)
- Windows display zoom size 100%
- Windows display resolution 1280 x 900 or higher.


### Download and install Python first if you don't have a runtime yet.
> [Download Python](https://www.python.org/downloads/)

### Download and install Tesseract. If you enable team arrangement system
> [Download Tesseract](https://github.com/UB-Mannheim/tesseract/wiki)

### Install python library via pip command
```shell
pip install -r requirements.txt
```

#### BOT Configurations
```yaml
# config.yml

time_intervals:
  # fight time interval default: 25 minutes
  send_heros_for_fight: 25
  # game action time interval default 8 minutes
  boss_hunt_action: 8
  interval_between_movements: 1
  report_no_action: 30
  check_for_login: 60
  check_server_online: 60

threshold:
  default: 0.7
  common: 0.8
  select_wallet_buttons: 0.8
  go_to_work_btn: 0.9
  green_bar: 0.9
  stamina: 1.0

scroll_size: 100
scroll_attemps: 5
scroll_map_attemps: 8
use_click_and_drag_instead_of_scroll: true
click_and_drag_amount: 200
select_heroes_mode: "stamina"
save_log_to_file: True

window_width: 1100
window_height: 800

window_min_width: 1100
window_min_height: 800

# To enable refresh browser. value is hours.
# 0 = disable
refresh_browser: 0

# Stop boss hunt when completed on maps. default 0
# 0 is no stop
stop_when_completed_map: 0
hero_per_fight: 3 # Set number of heroes per fight (For normally fight only, Team arrangement not support)
minimum_hero_per_fight: 3 # Set number of minimum heroes per fight (For normally fight only, Team arrangement not support)

enable_lowest_rarity_fight_on_map10_only: True # Set True/False to enable/disable lowest rarity only fight on boss 10/10 (For normally fight only, Team arrangement not support)
waiting_fight_move_mouse: False # Set True/False to enable/disable move mouse between waiting fight
enable_line_notify: False # Set True/False to enable/disable line notification
enable_notify_with_picture: False # Set True/False to enable/disable notify with image
line_api_url: "https://notify-api.line.me/api/notify"
line_token: ""

# Break time system configurations
# If you enable the break time system, the BOT will not fight the boss during the time you set.
enable_break_time: True # Set True if you need to enable break time, Or False if not enable
breaks:
  - # Break time period
    start: '06:58:00' # start time(24Hr time)
    end: '07:10:00' # end time(24Hr time)
  -
    start: '23:30:00'
    end: '00:30:00'

# Team arrangement system configurations
enable_team_arrangement: True # Set true to enable team arrangement
tesseract_cmd: 'C:\\Program Files\\Tesseract-OCR\\tesseract.exe' # Set tesseract execute (path to exe)
teams: # Set teams with array
  - # screen 1 (No need to sort by screen. It will automatically map to the screen.)
    a: # Team name
      heros: # Heroes in team
        - 699997 # hero id (You can get the ID at the top of the card.)
        - 699998
        - 699999
      fight_map_10: True # set True/False fight on map 10/10
    b:
      heros:
        - 699997
        - 699998
        - 699999
      fight_map_10: True
    c:
      heros:
        - 699997
        - 699998
        - 699999
      fight_map_10: True
    d:
      heros:
        - 699997
        - 699998
        - 699999
      fight_map_10:
    e:
      heros:
        - 699997
        - 699998
        - 699999
      fight_map_10: True
    ---
  - # screen 2 (No need to sort by screen. It will automatically map to the screen.)
    a: # Team name
      heros: # Heroes in team
        - 789997 # hero id (You can get the ID at the top of the card.)
        - 789998
        - 789999
      fight_map_10: True # set True/False fight on map 10/10
    b:
      heros:
        - 789997
        - 789998
        - 789999
      fight_map_10: True
    c:
      heros:
        - 789997
        - 789998
        - 789999
      fight_map_10: True
    d:
      heros:
        - 789997
        - 789998
        - 789999
      fight_map_10: True
    e:
      heros:
        - 789997
        - 789998
        - 789999
      fight_map_10: True
    ---
```

### Run auto click
```shell
python3 index.py
```
or 
```shell
python index.py
```
Have fund with the game.