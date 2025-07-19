# Zabbix Server + Agent 部署專案 (RHEL 9)

這是一個使用 Ansible 自動化部署 Zabbix Server 與 Agent 的專案，適用於 RHEL 9 系統。此專案會安裝 Zabbix 7.0 版本，並配置 MariaDB 作為後端資料庫。

## 專案特色

- 自動化安裝 Zabbix Server 7.0 + MariaDB
- 支援多台主機的 Zabbix Agent 部署
- 自動配置防火牆規則
- 支援 Apache + PHP-FPM Web 前端
- 包含安全性配置（密碼修改、權限控制）

## 系統需求

- 目標伺服器需運行 RHEL 9 系統
- 控制節點已安裝 Ansible
- 目標伺服器具有 SSH 存取權限且使用者有 `sudo` 權限

## 安裝與使用指南

### 步驟 1：設定變數

**這是關鍵步驟！** 在執行 playbook 前，你必須編輯變數檔案並設定安全的密碼。

1. 開啟 `vars/main.yml` 檔案
2. 修改以下預設值：
   - `db_password`: 資料庫 zabbix 使用者密碼（預設為 "dogcircle"，請務必更改）
   - `db_root_password`: MariaDB root 使用者密碼（預設為 "dogcircle"，請務必更改）
   - `zabbix_server_ip_for_agents`: Zabbix Server 的 IP 位址（預設為 "10.110.0.47"）
   - `php_timezone`: PHP 時區設定（預設為 "Asia/Taipei"）

**重要提醒：** 絕對不要在生產環境中使用預設密碼！

### 步驟 2：設定主機清單

1. 開啟 `inventory.ini` 檔案
2. 在 `[zabbix_servers]` 區段下，設定要安裝 Zabbix Server 的主機 IP
3. 在 `[zabbix_agents]` 區段下，列出所有要安裝 Zabbix Agent 的主機
4. 根據需要調整 SSH 連接設定：
   - `ansible_ssh_private_key_file`: SSH 私鑰路徑
   - `ansible_user`: SSH 連接使用者（如需要）

**範例配置：**
```ini
[zabbix_servers]
zabbix-server-01 ansible_host=192.168.1.10

[zabbix_agents]
zabbix-agent-01 ansible_host=192.168.1.10
zabbix-agent-02 ansible_host=192.168.1.11
```

### 步驟 3：安裝必要的 Ansible Collections

此專案需要額外的 Ansible collections 來管理資料庫和防火牆。請在專案根目錄執行以下指令：

```bash
ansible-galaxy collection install -r requirements.yml
```

**必要的 Collections：**
- `ansible.posix` (>= 1.5.4) - 用於防火牆管理
- `community.mysql` (>= 3.0.0) - 用於 MariaDB 管理

### 步驟 4：執行部署 Playbook

在專案目錄中執行以下指令。由於此專案包含自己的 `ansible.cfg`，你無需使用 `-i` 參數指定 inventory 檔案：

```bash
cd zabbix_deployment
ansible-playbook deploy_zabbix.yml --ask-become-pass
```

**指令說明：**
- `--ask-become-pass`: 會提示你輸入遠端使用者的 `sudo` 密碼
- 確保在 `zabbix_deployment` 目錄中執行此指令

**部署過程包含：**
1. 安裝 Zabbix 7.0 repository
2. 安裝並配置 MariaDB 資料庫
3. 建立 Zabbix 資料庫和使用者
4. 配置 Zabbix Server
5. 安裝並配置 Apache + PHP
6. 部署 Zabbix Agent
7. 設定防火牆規則

## 存取 Zabbix Web 介面

部署完成後，你可以透過以下方式存取 Zabbix：

1. 開啟瀏覽器並前往 `http://<your_zabbix_server_ip>/zabbix`
2. 按照螢幕指示完成初始設定：
   - **資料庫連接：** 相關設定（主機、資料庫名稱、使用者、密碼）會根據你的 `vars/main.yml` 設定自動填入，請確認後繼續
3. 預設 Zabbix 登入資訊：
   - **使用者名稱：** `Admin`（注意大寫 A）
   - **密碼：** `zabbix`

首次登入後系統會提示你變更預設密碼。

## 重要組態檔案說明

### 專案結構
```
zabbix_deployment/
├── ansible.cfg              # Ansible 配置檔
├── deploy_zabbix.yml        # 主要部署 playbook
├── inventory.ini            # 主機清單
├── requirements.yml         # 必要的 Ansible collections
├── vars/
│   └── main.yml            # 變數設定檔
└── README.md               # 專案說明文件
```

### 開啟的網路埠
- **80/tcp**: Apache HTTP (Zabbix Web 介面)
- **10050/tcp**: Zabbix Agent 埠
- **10051/tcp**: Zabbix Server 埠
- **3306/tcp**: MariaDB (僅本機存取)

### 已安裝的套件
- `zabbix-server-mysql`: Zabbix Server
- `zabbix-web-mysql`: Zabbix Web 前端
- `zabbix-apache-conf`: Apache 配置
- `mariadb-server`: 資料庫伺服器
- `php` 及相關模組: Web 界面支援

## 疑難排解

### 常見問題

**1. Handler 'Restart Zabbix Agent' 錯誤**
如果遇到 handler 相關錯誤，請檢查 playbook 中的 handlers 區段是否完整定義。

**2. 資料庫連接失敗**
請確認：
- MariaDB 服務正常運作
- `vars/main.yml` 中的資料庫密碼設定正確
- 防火牆設定允許必要的連接

**3. Web 界面無法存取**
請檢查：
- Apache 和 PHP-FPM 服務狀態
- 防火牆是否開啟 80 埠
- SELinux 設定（如果啟用）

### 檢查服務狀態
```bash
# 檢查 Zabbix Server 狀態
sudo systemctl status zabbix-server

# 檢查 Zabbix Agent 狀態
sudo systemctl status zabbix-agent

# 檢查 MariaDB 狀態
sudo systemctl status mariadb

# 檢查 Apache 狀態
sudo systemctl status httpd
```

## 安全建議

1. **變更預設密碼：** 務必更改 `vars/main.yml` 中的所有預設密碼
2. **限制網路存取：** 考慮使用防火牆規則限制對 Zabbix Web 界面的存取
3. **定期更新：** 保持 Zabbix 和系統套件為最新版本
4. **備份設定：** 定期備份 Zabbix 設定和資料庫
