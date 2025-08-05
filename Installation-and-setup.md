## ⚙️ Requirements

- Python `3.x` (latest version recommended)
- All required packages are listed in `requirements.txt`

---

## 📦 Installation

### 🔹 Recommended (Stable Release)

Go to the [Releases Page](https://github.com/moa-engine/MOA/releases) and download the latest source code (`.zip` or `.tar.gz`), then extract it.

---

### 🔸 Alternative (Clone the Repository)

> ⚠️ This version may be unstable or contain incomplete features.

```bash
git clone https://github.com/moa-engine/MOA
cd MOA
```

---

### 🔧 Set up Python Virtual Environment and Install Dependencies

```bash
python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
```

---

### 🚀 Run the Server

```bash
uvicorn main:app
```

MOA is now up and running.

---

## 🔁 Advanced Usage

### 🔄 Enable Auto-Reload (For Development/Debugging)

```bash
uvicorn main:app --reload
```

### 🌐 Change Port Manually

```bash
uvicorn main:app --port 8001
```

Available at: `http://localhost:8001`

---

## 🔍 API Documentation

Auto-generated docs are available at:

```
http://localhost:8000/docs
```

For detailed usage, check the [API Guide](#).

---

📌 For more advanced options like `--workers` (multi-process), refer to [Uvicorn Documentation](https://www.uvicorn.org/).
