# SoftwareTestingLecture

軟體測試課程用的整合測試（integration test）範例：一個只有註冊端點的 Flask 小程式，搭配 SQLite 資料庫，示範如何用 pytest 與 Flask 的 test client 同時測試 HTTP 端點與資料庫寫入。

> 狀態：本 repo 為課程範例，最後一次更新是 2025-10-26，之後沒有持續維護。

## 內容

| 路徑 | 說明 |
|---|---|
| `integration_test/app.py` | Flask 應用程式 `flask_app`，提供 `POST /register` |
| `integration_test/db.py` | SQLite 存取函式：`init_db()`、`insert_user()`、`get_users()` |
| `tests/test_integration.py` | pytest 整合測試：呼叫 `/register` 後確認使用者真的寫進資料庫 |
| `requirements.txt` | 相依套件：`flask`、`pytest`、`requests`（版本未鎖定） |
| `.github/workflows/ci.yml` | GitHub Actions：push / PR 到 `main` 時，在 Windows + Python 3.10 上跑 `python -m pytest -v` |
| `test.db` | 已提交進 repo 的 SQLite 檔 |

## 環境需求

- Python 3（CI 使用 3.10）

## 安裝與執行測試

在 repo 根目錄執行：

```bash
python -m pip install -r requirements.txt
python -m pytest -v
```

`db.py` 以相對路徑 `test.db` 開啟資料庫，所以請在 repo 根目錄執行，測試才會讀寫同一個檔案。`init_db()` 只會在資料表不存在時建立 `users` 表，不會清空舊資料，因此每跑一次測試，`test.db` 裡就會多一筆 `Alice`。

## 程式碼

### integration_test/app.py

```python
from flask import Flask, request, jsonify
from integration_test.db import insert_user

flask_app = Flask(__name__)

@flask_app.route("/register", methods=["POST"])
def register():
    data = request.get_json()
    username = data.get("username")
    if not username:
        return jsonify({"error": "Username required"}), 400
    insert_user(username)
    return jsonify({"message": f"User {username} registered"}), 201
```

- 請求 body 為 JSON，需要 `username` 欄位。
- 成功：回傳 `201` 與 `{"message": "User <username> registered"}`。
- 缺少 `username`：回傳 `400` 與 `{"error": "Username required"}`。

### integration_test/db.py

```python
import sqlite3

DB_NAME = "test.db"

def init_db():
    db_connection = sqlite3.connect(DB_NAME)
    db_connection_cursor = db_connection.cursor()
    db_connection_cursor.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, username TEXT)")
    db_connection.commit()
    db_connection.close()

def insert_user(username):
    db_connection = sqlite3.connect(DB_NAME)
    db_connection_cursor = db_connection.cursor()
    db_connection_cursor.execute("INSERT INTO users (username) VALUES (?)", (username,))
    db_connection.commit()
    db_connection.close()

def get_users():
    db_connection = sqlite3.connect(DB_NAME)
    db_connection_cursor = db_connection.cursor()
    db_connection_cursor.execute("SELECT username FROM users")
    users = [row[0] for row in db_connection_cursor.fetchall()]
    db_connection.close()
    return users
```

### tests/test_integration.py

```python
import pytest

from integration_test.db import (init_db, get_users)
from integration_test.app import (flask_app)


@pytest.fixture(scope="module")
def client():
    init_db()
    with flask_app.test_client() as client:
        yield client

def test_register_user(client):
    response = client.post("/register", json={"username": "Alice"})
    assert response.status_code == 201
    assert "Alice" in get_users()
```

`client` fixture 先呼叫 `init_db()` 建表，再建立 Flask test client；測試送出註冊請求後，除了檢查 HTTP 狀態碼，也直接查資料庫確認資料已寫入，這就是它和單元測試的差別。

## 授權

MIT License，見 [LICENSE](LICENSE)。
