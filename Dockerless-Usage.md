Since Spopple Sync is meant to be ran with docker, using it without is a bit more difficult.   

(Instructions written for unix machines)
***
### Step 1: clone the repo
```bash
git clone https://github.com/duncan-mal/spopple-sync.git
```
### Step 2: cd into repo
```bash
cd spopple-sync
```
### Step 3: create the venv and activate it
```bash
python3 -m venv .venv
```
```
source .venv/bin/activate
```
### Step 4: Download dependencies and deactivate venv
```bash
pip install -r requirements.txt
```
```bash
deactivate
```
### Step 5: make app directory
```bash
mkdir app
```
### Step 6: run application for initial setup
```bash
./.venv/bin/python main.py
```
### Step 7: fill in the config file
What these values should contain can be found [Here](https://github.com/duncan-mal/spopple-sync/wiki/Config-Values)
```bash
vim app/config.ini
```
### Step 8: run the application for real this time
```bash
./.venv/bin/python main.py
```
Now it should be syncing the playlists, however it will be holding up your shell instance and will stop when closed.




