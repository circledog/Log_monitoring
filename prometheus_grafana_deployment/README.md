# RHEL 9 上的 Prometheus + Grafana 部署

這個 Ansible playbook 用於在 RHEL 9 系統上部署 Prometheus 和 Grafana。

## 前置需求

- 一台 RHEL 9 目標伺服器
- 控制節點上已安裝 Ansible（需要 Python 3.6+）
- 具有 `sudo` 權限的使用者可以 SSH 存取目標伺服器
- 目標伺服器必須能夠連接網際網路以下載套件
- 目標伺服器上運行 Firewalld 服務（用於連接埠配置）

## 專案結構

```
prometheus_grafana_deployment/
├── ansible.cfg              # Ansible 配置檔
├── deploy_monitoring.yml    # 主要 playbook
├── inventory.ini           # 清單檔案
├── requirements.yml        # 所需的 Ansible collections
├── templates/             # Jinja2 範本
│   ├── prometheus.service.j2
│   └── prometheus.yml.j2
└── vars/
    └── main.yml           # 變數（Prometheus 版本、路徑）
```

## 使用方法

1.  **安裝所需的 Ansible collections：**
    在運行 playbook 之前，請先安裝 `requirements.yml` 中定義的必要 collections。

    ```bash
    ansible-galaxy collection install -r requirements.yml
    ```

2.  **更新清單檔案：**
    編輯 `inventory.ini` 檔案，將 `192.168.1.100` 替換為你目標伺服器的 IP 位址或主機名稱。如需要，請更新 SSH 使用者。

    ```ini
    [monitoring_servers]
    your_server_ip ansible_user=your_user
    
    [all:vars]
    ansible_ssh_private_key_file=~/.ssh/id_rsa
    ```

3.  **調整變數（選擇性）：**
    你可以在 `vars/main.yml` 中修改設定：
    - `prometheus_version`：目前設定為 "2.53.1"
    - `prometheus_config_dir`：配置目錄 (/etc/prometheus)
    - `prometheus_data_dir`：資料存儲目錄 (/var/lib/prometheus)

4.  **執行 playbook：**
    從專案根目錄執行以下指令：

    ```bash
    ansible-playbook -i inventory.ini deploy_monitoring.yml --ask-become-pass
    ```

    `--ask-become-pass` 旗標會提示你輸入遠端使用者的 `sudo` 密碼。

## Playbook 執行內容

此 playbook 執行以下任務：

### Prometheus 設定：
- 為 Prometheus 建立系統使用者和群組
- 下載並安裝 Prometheus v2.53.1
- 使用自訂配置檔案配置 Prometheus
- 設定 Prometheus 的 systemd 服務
- 在 firewalld 中開啟連接埠 9090

### Grafana 設定：
- 新增 Grafana YUM 儲存庫
- 使用 DNF 套件管理器安裝 Grafana
- 配置並啟動 Grafana 服務
- 在 firewalld 中開啟連接埠 3000

## 存取服務

- **Prometheus：** `http://<your_server_ip>:9090`
  - 用於查詢指標和檢視目標的 Web 介面
  
- **Grafana：** `http://<your_server_ip>:3000`
    - 預設使用者名稱：`admin`
    - 預設密碼：`admin`（首次登入時會提示你更改密碼）
    - 新增 Prometheus 作為資料來源：`http://localhost:9090`

## 故障排除

- **檢查服務狀態：**
  ```bash
  sudo systemctl status prometheus
  sudo systemctl status grafana-server
  ```

- **檢視服務日誌：**
  ```bash
  sudo journalctl -u prometheus
  sudo journalctl -u grafana-server
  ```

- **驗證防火牆連接埠：**
  ```bash
  sudo firewall-cmd --list-ports
  ```

- **檢查服務是否正在監聽：**
  ```bash
  sudo netstat -tlnp | grep -E ':(9090|3000)'
  ```

## 配置檔案

- **Prometheus 配置：** `/etc/prometheus/prometheus.yml`
- **Prometheus 資料：** `/var/lib/prometheus/`
- **Grafana 配置：** `/etc/grafana/grafana.ini`
- **Grafana 資料：** `/var/lib/grafana/`

## 注意事項

- 此 playbook 使用 Prometheus 和 Grafana 的最新穩定版本
- 所有服務都配置為開機時自動啟動
- 預設的 Prometheus 配置包含對自身的基本抓取
- 防火牆規則會自動為兩個服務進行配置
