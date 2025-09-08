# 包管理

## 包管理器对比

### JavaScript - npm/yarn
```bash
# 初始化项目
npm init

# 安装依赖
npm install express
npm install --save-dev jest

# 安装全局包
npm install -g nodemon
```

### Python - pip
```bash
# 安装包
pip install requests
pip install pytest  # 开发依赖

# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# 管理依赖
pip freeze > requirements.txt
pip install -r requirements.txt
```

**关键差异：**
- Python 使用虚拟环境隔离项目依赖
- JavaScript 有 package.json，Python 有 requirements.txt
- Python 的包管理相对简单
