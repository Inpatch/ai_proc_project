# Ai Proccess project

Requirements
- UV
https://docs.astral.sh/uv/#highlights
- kaggle account and kaggle api setup
- vscode 

## Dataset Setup (Kaggle)

This project downloads data using **kagglehub**, which requires a **Kaggle** account.

---

### 1. Create a Kaggle account
Sign up at: https://www.kaggle.com/

---

### 2. Get your API key
1. Go to: https://www.kaggle.com/account  
2. Click **“Create New API Token”**  
3. This downloads a file called:
kaggle.json


---

### 3. Place the API key

#### macOS / Linux
mkdir -p ~/.kaggle
mv kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json

#### Windows

mkdir $HOME\.kaggle
move kaggle.json $HOME\.kaggle\

## Get started

- open vscode
- Go into "source control" tab
- Clone this repo
- Open the repo
- Open terminal (under terminal)
- run "uv sync" in the terminal
- Now you are ready to use the repo

> remember to use uv add your_module_name if you want to add a library





