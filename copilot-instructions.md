# Python 環境規則
- 本專案使用資料夾內的 `.venv` 虛擬環境。
- 開始工作前先檢查 `.venv` 是否存在：
  - 不存在：執行 `python -m venv .venv`，再執行 `.venv\Scripts\python.exe -m pip install -r requirements.txt`。
  - 已存在：直接使用，不要重建，也不要重裝套件。
- 執行 Python 或 pip 一律用 `.venv\Scripts\python.exe` 和 `.venv\Scripts\python.exe -m pip`，不要用系統的 python。
- 只有出現 ModuleNotFoundError 時才安裝缺少的套件，裝完把它加進 requirements.txt。

