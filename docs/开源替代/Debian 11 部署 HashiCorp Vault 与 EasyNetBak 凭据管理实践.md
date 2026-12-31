# Debian 11 部署 HashiCorp Vault 与 EasyNetBak 凭据管理实践

## 前言

在网络设备备份场景中，设备账号、密码、Token 等敏感信息如果直接写在脚本、配置文件或数据库中，会带来较高的泄露风险。HashiCorp Vault 可以集中存储和管理这些凭据，并通过策略、认证方法、审计日志和短期 Token 实现访问控制。

本文基于以下环境整理：

- 操作系统：Debian 11
- Vault 版本：v1.17.6
- 部署方式：systemd 单节点
- 存储后端：本地文件存储
- 访问协议：内网 HTTP
- 管理界面：Vault Web UI
- 应用认证：AppRole
- 密钥路径：`network-creds/`
- 集成对象：EasyNetBak
- 安全目标：凭据集中存储、最小权限访问、操作可审计、可备份恢复

> 注意：当前环境使用 `tls_disable = true`，适合内网测试或临时管理。生产环境建议启用 TLS，或通过 Nginx、Traefik 等反向代理提供 HTTPS。

------

## 一、整体架构

当前部署结构如下：

```
EasyNetBak
    │
    │ AppRole 认证
    ▼
HashiCorp Vault
    │
    ├── KV v2：network-creds/
    ├── Policy：nautobot-policy
    ├── AppRole：nautobot-role
    └── Audit Log
    │
    ▼
设备账号、密码等敏感凭据
```

各组件说明：

表格

| 组件         | 说明                             |
| :----------- | :------------------------------- |
| Vault Server | 负责密钥存储、认证、授权和审计   |
| KV v2        | 保存网络设备账号、密码等敏感信息 |
| AppRole      | 供 EasyNetBak 等应用自动认证     |
| Policy       | 限制应用只能读取指定密钥路径     |
| Audit Log    | 记录认证、读取、修改等操作       |
| Web UI       | 供管理员进行可视化管理           |

------

## 二、安装 Vault

### 2.1 添加 HashiCorp 软件源

```
sudo apt update
sudo apt install -y curl gnupg lsb-release

curl -fsSL https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt update
```

### 2.2 安装 Vault

```
sudo apt install -y vault
```

检查版本：

```
vault version
```

正常输出类似：

```
Vault v1.17.6
```

### 2.3 创建运行用户和数据目录

```
sudo useradd --system --home /opt/vault --shell /usr/sbin/nologin vault
sudo mkdir -p /opt/vault/data
sudo chown -R vault:vault /opt/vault
sudo chmod 750 /opt/vault
```

------

## 三、基础配置

Vault 的 systemd 服务文件中指定了配置文件：

```
/etc/vault.d/vault.hcl
```

编辑配置：

```
sudo nano /etc/vault.d/vault.hcl
```

推荐配置如下：

```
ui = true

listener "tcp" {
  address     = "172.26.12.66:8200"
  tls_disable = true
}

api_addr     = "http://172.26.12.66:8200"
cluster_addr = "http://172.26.12.66:8201"

storage "file" {
  path = "/opt/vault/data"
}

disable_mlock = true
```

配置项说明：

- `ui = true`：启用内置 Web 管理界面。
- `listener`：定义 Vault 监听地址和端口。
- `tls_disable = true`：当前关闭 TLS，仅建议内网使用。
- `api_addr`：客户端访问 Vault 的地址。
- `cluster_addr`：集群节点通信地址，单节点也建议保留。
- `storage "file"`：使用本地文件作为存储后端。
- `disable_mlock = true`：在当前环境中避免内存锁定权限问题。

检查配置语法：

```
vault validate -config=/etc/vault.d/vault.hcl
```

重启服务：

```
sudo systemctl restart vault
```

查看服务状态：

```
sudo systemctl status vault
```

------

## 四、初始化与解封

### 4.1 设置 CLI 地址

由于当前 Vault 使用 HTTP 监听，而 CLI 默认访问 HTTPS，因此需要设置：

```
export VAULT_ADDR="http://172.26.12.66:8200"
```

建议写入当前用户的 shell 配置：

```
echo 'export VAULT_ADDR="http://172.26.12.66:8200"' >> ~/.bashrc
source ~/.bashrc
```

### 4.2 初始化 Vault

如果是全新部署，执行：

```
vault operator init
```

初始化完成后会生成：

- 3 个 Shamir 解封密钥分片。
- 1 个 root token。

请将这些信息安全保存。root token 只建议用于初始化和紧急恢复，不建议作为日常管理凭证。

### 4.3 解封 Vault

Vault 重启后会进入 sealed 状态。当前配置为 3 个密钥分片、阈值 2，因此需要输入两个分片：

```
vault operator unseal
```

再次执行：

```
vault operator unseal
```

检查状态：

```
vault status
```

正常结果应包含：

```
Initialized        true
Sealed             false
```

### 4.4 密封 Vault

需要停机、维护或紧急锁定时，可以执行：

```
vault operator seal
```

密封后，Vault 将停止提供密钥读取服务，直到重新解封。

------

## 五、开启 Web UI

Vault 的 Web UI 是内置功能，不需要单独部署。只需要在配置文件中加入：

```
ui = true
```

然后重启：

```
sudo systemctl restart vault
```

重启后需要重新解封：

```
vault operator unseal
```

浏览器访问：

```
http://172.26.12.66:8200/ui
```

如果无法访问，依次检查：

```
grep -n "^ui" /etc/vault.d/vault.hcl
sudo systemctl status vault
sudo ss -lntp | grep 8200
sudo ufw status
```

------

## 六、KV 密钥管理

当前使用 KV v2 密钥引擎，路径为：

```
network-creds/
```

### 6.1 启用 KV v2

如果尚未启用：

```
vault secrets enable -path=network-creds kv-v2
```

### 6.2 写入设备凭据

```
vault kv put network-creds/test01 \
  username='admin' \
  password='设备密码'
```

也可以保存更多字段：

```
vault kv put network-creds/device01 \
  username='admin' \
  password='设备密码' \
  ip='192.168.1.10' \
  port='22' \
  type='network-device'
```

### 6.3 读取密钥

读取完整密钥：

```
vault kv get network-creds/test01
```

只读取密码字段：

```
vault kv get -field=password network-creds/test01
```

### 6.4 列出密钥

```
vault kv list network-creds/
```

### 6.5 查看版本信息

```
vault kv metadata get network-creds/test01
```

### 6.6 删除密钥

删除当前版本：

```
vault kv delete network-creds/test01
```

删除整个密钥及其历史版本：

```
vault kv metadata delete network-creds/test01
```

------

## 七、策略配置

为了让 EasyNetBak 只能读取设备凭据，需要创建最小权限策略。

策略文件：

```
path "network-creds/data/*" {
  capabilities = ["read"]
}

path "network-creds/metadata/*" {
  capabilities = ["list", "read"]
}

path "network-creds/subkeys/*" {
  capabilities = ["read"]
}
```

写入策略：

```
vault policy write nautobot-policy - <<EOF
path "network-creds/data/*" {
  capabilities = ["read"]
}

path "network-creds/metadata/*" {
  capabilities = ["list", "read"]
}

path "network-creds/subkeys/*" {
  capabilities = ["read"]
}
EOF
```

查看策略：

```
vault policy read nautobot-policy
```

列出所有策略：

```
vault policy list
```

该策略只允许读取和列出密钥，不允许应用创建、修改或删除凭据。

------

## 八、AppRole 应用认证

AppRole 适合机器或应用自动认证。EasyNetBak 可以通过 `role_id` 和 `secret_id` 登录 Vault，获取短期 Token 后读取密钥。

### 8.1 启用 AppRole

```
vault auth enable approle
```

### 8.2 创建角色

```
vault write auth/approle/role/nautobot-role \
  token_policies="nautobot-policy" \
  token_ttl=1h \
  token_max_ttl=4h \
  secret_id_ttl=24h \
  secret_id_num_uses=1
```

参数说明：

表格

| 参数                 | 说明                             |
| :------------------- | :------------------------------- |
| `token_policies`     | 登录后绑定的策略                 |
| `token_ttl`          | Token 默认有效期                 |
| `token_max_ttl`      | Token 最大有效期                 |
| `secret_id_ttl`      | Secret ID 有效期                 |
| `secret_id_num_uses` | Secret ID 可使用次数，建议设为 1 |

### 8.3 获取 Role ID

```
vault read auth/approle/role/nautobot-role/role-id
```

### 8.4 生成 Secret ID

```
vault write -f auth/approle/role/nautobot-role/secret-id
```

`secret_id` 属于敏感信息，应通过安全渠道传递给 EasyNetBak，不应写入公开代码、日志、镜像或普通配置文件。

### 8.5 应用登录

```
vault write auth/approle/login \
  role_id="你的ROLE_ID" \
  secret_id="你的SECRET_ID"
```

登录成功后，Vault 会返回一个短期 Token。EasyNetBak 使用该 Token 读取 `network-creds/` 下的凭据。

### 8.6 查看角色配置

```
vault read auth/approle/role/nautobot-role
```

------

## 九、管理员账号

长期使用 root token 不利于审计和权限控制。建议创建独立管理员账号。

### 9.1 启用 userpass

```
vault auth enable userpass
```

### 9.2 创建管理员策略

```
vault policy write admin-policy - <<EOF
path "network-creds/*" {
  capabilities = ["create", "read", "update", "delete", "list"]
}

path "sys/*" {
  capabilities = ["sudo", "read", "update"]
}
EOF
```

### 9.3 创建管理员用户

```
vault write auth/userpass/users/admin \
  password='强密码' \
  policies='admin-policy'
```

### 9.4 管理员登录

```
vault login -method=userpass username=admin
```

------

## 十、审计日志

审计日志用于记录谁在什么时间、从哪个地址、访问了哪个路径以及执行了什么操作。

### 10.1 创建日志目录

```
sudo mkdir -p /var/log/vault
sudo chown vault:vault /var/log/vault
```

### 10.2 启用文件审计

```
vault audit enable file file_path=/var/log/vault/audit.log
```

查看审计设备：

```
vault audit list
```

实时查看日志：

```
sudo tail -f /var/log/vault/audit.log
```

### 10.3 配置日志轮转

创建配置文件：

```
sudo nano /etc/logrotate.d/vault
```

写入：

```
/var/log/vault/audit.log {
    weekly
    rotate 52
    compress
    delaycompress
    missingok
    notifempty
    create 640 vault adm
    postrotate
        systemctl kill -s HUP vault.service
    endscript
}
```

审计日志可能包含敏感字段，应限制文件权限，并建议集中收集到日志平台。

------

## 十一、备份与恢复

### 11.1 备份内容

至少需要备份：

- `/etc/vault.d/vault.hcl`
- `/opt/vault/data/`
- Shamir 解封密钥
- root token 或管理员恢复信息
- 策略、AppRole、认证方法配置
- 审计日志

### 11.2 文件存储备份

建议先密封 Vault，再复制数据目录：

```
vault operator seal

sudo tar -czf /backup/vault-data-$(date +%F).tar.gz \
  /opt/vault/data \
  /etc/vault.d/vault.hcl

vault operator unseal
```

备份文件应保存到独立存储或异地备份系统，并设置严格权限。

### 11.3 恢复

停止 Vault：

```
sudo systemctl stop vault
```

恢复数据和配置：

```
sudo tar -xzf /backup/vault-data-xxxx.tar.gz -C /
sudo chown -R vault:vault /opt/vault/data
```

启动并解封：

```
sudo systemctl start vault
vault operator unseal
```

验证：

```
vault status
vault kv list network-creds/
```

------

## 十二、密码轮换

### 12.1 设备密码轮换

在 Vault 中更新凭据：

```
vault kv put network-creds/device01 \
  username='admin' \
  password='新密码'
```

然后在网络设备侧修改密码，并验证 EasyNetBak 可以正常读取和连接。

### 12.2 AppRole Secret ID 轮换

生成新的 Secret ID：

```
vault write -f auth/approle/role/nautobot-role/secret-id
```

更新 EasyNetBak 中的配置并验证登录。

如果需要立即作废旧 Secret ID：

```
vault write auth/approle/role/nautobot-role/secret-id/destroy \
  secret_id='旧SecretID'
```

### 12.3 管理员密码轮换

```
vault write auth/userpass/users/admin \
  password='新强密码'
```

------

## 十三、日常运维命令

### 13.1 服务管理

```
sudo systemctl start vault
sudo systemctl stop vault
sudo systemctl restart vault
sudo systemctl status vault
sudo journalctl -u vault -f
```

### 13.2 状态检查

```
vault status
vault secrets list
vault auth list
vault policy list
vault audit list
```

### 13.3 密钥操作

```
vault kv list network-creds/
vault kv get network-creds/test01
vault kv put network-creds/test01 username='admin' password='新密码'
vault kv delete network-creds/test01
```

### 13.4 AppRole 操作

```
vault read auth/approle/role/nautobot-role/role-id
vault write -f auth/approle/role/nautobot-role/secret-id
vault write auth/approle/login role_id='...' secret_id='...'
```

### 13.5 Token 管理

```
vault token lookup
vault token renew
vault token revoke <token>
```

------

## 十四、故障排查

### 14.1 `connection refused`

检查服务状态：

```
sudo systemctl status vault
```

检查端口监听：

```
sudo ss -lntp | grep 8200
```

检查 `VAULT_ADDR`：

```
echo $VAULT_ADDR
```

当前环境使用 HTTP，因此应配置为：

```
export VAULT_ADDR="http://172.26.12.66:8200"
```

不要使用：

```
https://172.26.12.66:8200
```

### 14.2 `Sealed: true`

执行解封：

```
vault operator unseal
```

需要输入至少两个 Shamir 密钥分片。

### 14.3 应用读取密钥返回权限错误

检查策略：

```
vault policy read nautobot-policy
```

检查 AppRole 绑定的策略：

```
vault read auth/approle/role/nautobot-role
```

检查当前 Token：

```
vault token lookup
```

确认密钥路径是否正确。例如 KV v2 的实际数据路径是：

```
network-creds/data/test01
```

而不是：

```
network-creds/test01
```

### 14.4 Web UI 无法访问

检查配置：

```
grep -n "^ui" /etc/vault.d/vault.hcl
```

重启服务：

```
sudo systemctl restart vault
```

检查防火墙和端口：

```
sudo ufw status
sudo ss -lntp | grep 8200
```

### 14.5 服务启动失败

查看日志：

```
sudo journalctl -u vault -n 100 --no-pager
```

检查配置语法：

```
vault validate -config=/etc/vault.d/vault.hcl
```

------

## 十五、安全加固建议

1. **启用 TLS**
   当前 HTTP 传输可能导致 Token 和密钥被窃听。生产环境建议配置证书，或通过 Nginx、Traefik 等反向代理提供 HTTPS。

2. **限制管理访问来源**
   只允许运维网段访问 `8200` 端口，不要对所有网络开放。

3. **减少 root token 使用**
   日常管理使用独立管理员账号，root token 仅用于紧急恢复。

4. **开启审计日志**
   对认证、密钥读取、策略修改和 Token 操作进行记录。

5. 收紧 AppRole

   - Secret ID 设置较短有效期。
   - Secret ID 使用次数建议设为 1。
   - Token TTL 按业务需要设置。
   - 限制可登录的 CIDR。
   - 使用响应包装传递 Secret ID。
   - 不要将 Secret ID 写入代码、镜像、日志或普通配置文件。

6. **按环境拆分密钥**

   建议使用以下路径：

   ```
   network-creds/prod/
   network-creds/test/
   ```

   生产和测试环境使用不同策略、不同 AppRole 和不同 Token 生命周期。

7. **定期备份和恢复演练**
   至少每季度进行一次恢复演练，确认解封密钥、数据目录和配置可以完整恢复。

8. **评估高可用架构**
   当前为单节点 file 存储，磁盘损坏或主机故障会导致 Vault 不可用。生产环境可评估 Raft 存储、多节点集群和自动故障转移。

------

## 十六、日常巡检清单

建议定期执行：

```
vault status
vault audit list
vault secrets list
vault auth list
vault policy list
```

重点检查：

- Vault 是否处于 unsealed 状态。
- 审计日志是否持续写入。
- 是否存在异常登录或大量密钥读取。
- AppRole Secret ID 是否过期或被滥用。
- 备份文件是否正常生成。
- 磁盘空间是否充足。
- TLS 证书是否即将过期。
- 管理员 Token 是否长期未轮换。

------

## 十七、总结

通过 Vault 集中管理 EasyNetBak 所需的设备凭据，可以避免将密码散落在脚本、配置文件和数据库中。结合 KV v2、AppRole、最小权限策略和审计日志，能够实现凭据的安全存储、自动认证、权限隔离和操作追溯。

当前单节点 file 存储方案适合测试和小规模生产使用。若后续对可用性、合规性和安全性要求提高，建议进一步推进 TLS、审计集中化、备份恢复演练、环境隔离以及 Raft 高可用部署。