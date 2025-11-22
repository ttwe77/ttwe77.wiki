> # SSL 证书完整指南（申请→获取→配置→维护）

## 总览

本文档整合了 SSL 证书的**申请流程**、**文件说明**、**服务器配置**、**安全规范**及**续签流程**，为您提供从证书申请到长期维护的一站式操作指南，适用于各类 Web 服务器（Nginx/Apache/IIS）及需要 SSL 加密的应用场景。

------

## 第一部分：SSL 证书申请流程

### 准备工作

在开始前，请确认您已满足以下条件：

- 安装文本编辑器（如 VS Code、记事本 ++，推荐 UTF-8 编码保存）
- 明确服务器的**IP 地址**或**已备案域名**（二选一或同时具备）

### 步骤 1：创建证书申请配置文件（server.cnf）

创建名为 `server.cnf` 的文本文件，复制以下内容并按实际情况修改：

```ini
[ req ]
prompt              = no  # 关闭交互式提问，直接使用配置信息（无需更改）
default_bits        = 4096  # 密钥长度（4096位更安全，兼容所有现代浏览器）（无需更改）
distinguished_name  = req_distinguished_name（无需更改）
req_extensions      = req_ext  # 启用扩展字段（支持IP/域名多主体）（无需更改）

[ req_distinguished_name ]
C  = CN  # 国家代码（中国固定为CN）
ST = 省份名称  # 例如：Beijing、Guangdong
L  = 城市名称  # 例如：Beijing、Shanghai
O  = 您的公司/组织名称  # 例如：ABC Technology Co., Ltd.
OU = 部门名称  # 例如：IT Department、Technical Team
CN = 服务器标识  # 填写服务器IP或域名（例如：192.168.1.100 或 www.example.com）

[ req_ext ]
subjectAltName = @alt_names  # 绑定多主体（IP+域名可同时配置）（无需更改）

[ alt_names ]
IP.1 = 服务器IP地址  # 例如：192.168.1.100（必填，即使使用域名也建议填写）
# DNS.1 = 域名1  # 如有域名，取消注释并填写（例如：www.example.com）
# DNS.2 = 域名2  # 支持多个域名（例如：api.example.com，新增需按顺序递增DNS.3）
```

#### 关键修改说明：

- 若仅使用 IP 地址：无需修改 DNS 相关行，保持注释状态即可
- 若仅使用域名：CN 字段填写主域名，IP.1 可留空或删除，重点配置 DNS.1/2
- 公司 / 组织名称需与实际一致（仅用于身份标识，无强制审核要求）

| 字段名称              | 填写说明                                             | 正确示例                   | 错误示例                                |
| --------------------- | ---------------------------------------------------- | -------------------------- | --------------------------------------- |
| `countryName`         | 国家代码（中国固定填 CN）                            | `CN`                       | `中国`/`cn`                             |
| `stateOrProvinceName` | 省份（英文 / 拼音，首字母大写）                      | `Guangdong`/`Jiangsu`      | `广东`/`guangdong`                      |
| `localityName`        | 城市（英文 / 拼音，首字母大写）                      | `Shenzhen`/`Shanghai`      | `深圳`/`shenzhen`                       |
| `organizationName`    | 公司全称（与营业执照一致，英文）                     | `JiFu Communication Group` | `寄服交流群`/`jifu communication group` |
| `commonName`          | 真实姓名或昵称（英文 / 拼音，姓大写 + 名首字母大写） | `Zhang San`/`Citlali`      | `张三`/`zhang san`                      |
| `emailAddress`        | 常用工作邮箱                                         | `zhangsan@outlook.com`     | `zhangsan`                              |

### 步骤 2：创建证书扩展配置文件（v3.ext）

创建名为 `v3.ext` 的文本文件，复制以下内容并同步修改 IP / 域名：

```ini
authorityKeyIdentifier = keyid,issuer  # 绑定签发机构信息（无需更改）
basicConstraints = CA:FALSE  # 标识为终端证书（非CA证书，不可签发其他证书）（无需更改）
keyUsage = digitalSignature, keyEncipherment  # 密钥用途（数字签名+加密传输）（无需更改）
subjectAltName = @alt_names  # 与server.cnf保持一致，支持多主体（无需更改）
extendedKeyUsage = serverAuth  # 限定用途为服务器认证（避免用于其他场景）（无需更改）

[ alt_names ]
IP.1 = 服务器IP地址  # 必须与server.cnf中的IP.1完全一致
# DNS.1 = 域名1  # 必须与server.cnf中的DNS.1完全一致
# DNS.2 = 域名2  # 多域名需同步添加
```

#### 注意：

- 两个文件中的 IP / 域名必须完全一致，否则证书会被浏览器判定为无效
- 扩展配置（v3.ext）是证书兼容性的关键，缺失会导致部分浏览器提示 “证书不安全”

### 步骤 3：提交申请文件

将以下两个文件发送给证书签发方：

- `server.cnf`（申请配置文件）
- `v3.ext`（扩展配置文件）

#### 提交方式（任选其一）：

- 邮件附件（建议压缩为 压缩 包）
- 即时通讯软件（建议压缩为 压缩 包）

------

## 第二部分：收到的 SSL 证书文件说明

证书签发完成后，您将获得以下 4 个核心文件，涵盖所有使用场景：

| 文件名       | 类型               | 核心用途                                     | 安全级别           |
| ------------ | ------------------ | -------------------------------------------- | ------------------ |
| `server.key` | 服务器私钥         | 解密客户端请求，服务器身份核心凭证           | 🔴 最高（绝对保密） |
| `server.crt` | 服务器证书（公钥） | 分发给客户端，验证服务器身份 + 加密传输数据  | 🟢 可公开           |
| `server.csr` | 证书签名请求文件   | 您的原始申请记录，包含公钥和身份信息         | 🟡 可存档           |
| `server.pfx` | PKCS12 格式证书包  | 整合证书 + 私钥 + 根证书，适用于 Windows/IIS | 🔴 高（含私钥）     |

注：生成的`server.key`与`server.pfx`默认无密码，若需添加密码请执行以下命令：

```bash
# 给 server.key 添加密码：
openssl rsa -aes256 -in server.key -out server_encrypted.key

# 给 server.pfx 添加密码：
openssl pkcs12 -export -in server.crt -inkey server.key -out server_encrypted.pfx -certfile ca.crt
```

### 各文件详细说明

#### 1. server.key（服务器私钥）

- **用途**：Web 服务器核心配置文件，用于解密 HTTPS 请求中的加密数据
- **使用场景**：Nginx、Apache、Tomcat 等服务器的 SSL 配置
- 安全要求
	- ❌ 禁止分享给任何人（泄露会导致通信被窃听、伪造）
	- ❌ 禁止明文传输（如邮件正文、未加密聊天）
	- ✅ 存储路径限制访问权限（限制只允许特定程序读取）
	- ✅ 备份到安全位置

#### 2. server.crt（服务器证书）

- **用途**：包含服务器公钥、身份信息（IP / 域名、公司名称）、签发机构签名
- **使用场景**：与私钥配对配置到服务器，客户端（浏览器 / APP）验证服务器合法性
- 特点
	- 可公开分发（如提供给客户端手动安装信任）
	- 包含有效期（默认 180 天）和证书链信息

#### 3. server.csr（证书签名请求）

- **用途**：您提交给签发方的原始申请文件，用于生成正式证书
	- 证书签发后，此文件无实际使用价值，建议存档备用
	- 续签时可复用（但建议重新生成，确保配置与当前服务器一致）
- **安全说明**：不包含私钥，泄露无风险

#### 4. server.pfx（PKCS12 格式证书包）

- **用途**：整合证书、私钥、根证书的一站式文件，适用于无需手动拆分文件的场景
- 适用场景
	- IIS 服务器（直接导入即可使用）
	- Windows 服务（如.NET 应用、远程桌面）
	- Java 应用（可通过 keytool 转换为 JKS 格式）

------

## 第三部分：服务器配置示例

###  1. Nginx 配置（推荐，用户已安装）

#### 步骤 1：上传证书文件

将 `server.crt` 和 `server.key` 上传到 Nginx 配置目录，建议创建独立文件夹：

```bash
# 示例路径（可自定义，确保权限正确）
mkdir -p /etc/nginx/ssl
cp server.crt /etc/nginx/ssl/
cp server.key /etc/nginx/ssl/
# 设置权限（仅root可读，避免泄露私钥）
chmod 600 /etc/nginx/ssl/server.key
chmod 644 /etc/nginx/ssl/server.crt
```

#### 步骤 2：修改 Nginx 配置文件（nginx.conf 或站点配置）

```nginx
server {
    listen 80;
    server_name 服务器IP或域名;  # 例如：192.168.1.100 或 www.example.com
    return 301 https://$host$request_uri;  # HTTP强制跳转HTTPS（可选，推荐开启）
}

server {
    listen 443 ssl;
    server_name 服务器IP或域名;  # 与HTTP站点一致

    # SSL证书配置
    ssl_certificate /etc/nginx/ssl/server.crt;  # 证书文件路径
    ssl_certificate_key /etc/nginx/ssl/server.key;  # 私钥文件路径

    # 优化SSL配置（提升安全性和兼容性）
    ssl_protocols TLSv1.2 TLSv1.3;  # 禁用不安全的TLSv1.0/1.1
    ssl_prefer_server_ciphers on;  # 优先使用服务器端加密套件
    ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";  # 高强度加密套件
    ssl_session_timeout 1d;  # SSL会话超时时间（减少握手开销）
    ssl_session_cache shared:SSL:10m;  # 会话缓存大小

    # 网站根目录和默认页面（按实际配置修改）
    root /usr/share/nginx/html;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

#### 步骤 3：验证配置并重启 Nginx

```bash
# 验证配置文件是否有误
nginx -t
# 重启Nginx使配置生效
systemctl restart nginx
# 查看Nginx状态（确认是否启动成功）
systemctl status nginx
```

###  2. Apache 配置

```apache
# 启用SSL模块（如未启用）
a2enmod ssl
service apache2 restart

# 站点配置文件（/etc/apache2/sites-available/default-ssl.conf）
<VirtualHost *:443>
    ServerName 服务器IP或域名
    DocumentRoot /var/www/html  # 网站根目录

    # SSL证书配置
    SSLEngine on
    SSLCertificateFile /etc/apache2/ssl/server.crt  # 证书文件
    SSLCertificateKeyFile /etc/apache2/ssl/server.key  # 私钥文件

    # 安全优化
    SSLProtocol TLSv1.2 TLSv1.3
    SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
</VirtualHost>

# 启用站点并重启
a2ensite default-ssl.conf
service apache2 restart
```

### 3. IIS 配置（使用 PFX 文件）

1. 打开「Internet 信息服务 (IIS) 管理器」→ 选中服务器 → 双击「服务器证书」
2. 右侧「导入」→ 选择 `server.pfx` 文件 → 无需填写密码（默认未设置）→ 确定
3. 选中需要配置 HTTPS 的站点 → 右侧「绑定」→ 「添加」→ 类型选择「https」→ 证书选择导入的证书 → 确定
4. （可选）设置 HTTP 跳转 HTTPS：站点 → 「URL 重写」→ 「添加规则」→ 「空白规则」→ 配置跳转条件（匹配所有 HTTP 请求，跳转到 https://{HTTP_HOST}{REQUEST_URI}）

------

## 第四部分：安全规范与重要提醒

### ⚠核心安全要求

1. **私钥保护（最高优先级）**
	- 禁止将 `server.key` 或 `server.pfx` 存储在公共目录、代码仓库或未加密的云存储中
	- Linux 服务器：私钥文件权限必须设置为 `600`（仅 root 用户可读）
	- Windows 服务器：私钥文件添加「拒绝访问」权限给非管理员账户，或使用安全软件限制特定程序的访问
	- 建议备份私钥
2. **配置安全**
	- 禁用老旧的 SSL 协议（SSLv2/SSLv3）和弱加密套件（如 RC4、DES）
	- 定期检查服务器日志，排查异常 HTTPS 连接尝试
	- 避免在配置文件中硬编码私钥（始终通过文件引用）

### 证书有效期与续签

- 证书默认有效期为 **180 天**（行业通用短期证书，提升安全性）
- 续签提醒：建议在到期前 30 天发起续签申请
- 续签流程：
	1. 重新生成 `server.cnf` 和 `v3.ext`（可复用旧文件，确认 IP / 域名无变化）
	2. 提交给我重新签发
	3. 收到新证书后，替换服务器上的 `server.crt` 和 `server.pfx`（私钥可复用，也可重新生成）
	4. 重启 Web 服务器使新证书生效

------

## 第五部分：常见问题（FAQ）

### Q1：CN 字段填写 IP 还是域名？有什么区别？

A1：两者均可，核心区别在于访问方式：

- 填写 IP：客户端需通过 IP 地址访问（如 [https://192.168.1.100](https://192.168.1.100/)）
- 填写域名：客户端需通过域名访问（如 [https://www.example.com](https://www.example.com/)）

### Q2：浏览器提示 “证书不受信任” 怎么办？

A2：常见原因及解决方法：

1. 证书未包含访问时使用的 IP / 域名 → 检查 server.cnf 和 v3.ext 中的 alt_names 配置
2. 证书已过期 → 查看证书有效期（`openssl x509 -in server.crt -noout -dates`），及时续签
3. 私钥与证书不匹配 → 按第四部分的验证命令检查模数一致性
4. 根证书未被客户端信任 → 将我给您的根证书手动导入客户端（浏览器 / 系统信任列表）

### Q3：只有 IP 地址，需要配置 DNS 字段吗？

A3：不需要，保持 DNS 相关行注释或删除即可，重点确保 IP.1 填写正确。

### Q4：可以同时支持多个域名吗？

A4：可以，在两个文件的 alt_names 中添加多个 DNS 条目即可：

```ini
[ alt_names ]
IP.1 = 192.168.1.100
IP.2 = 10.11.12.13
DNS.1 = www.example.com
DNS.2 = api.example.com
DNS.3 = admin.example.com
```

### Q5：私钥文件丢失了怎么办？

A5：私钥无法恢复，需重新创建 server.cnf 和 v3.ext 文件，提交申请重新签发证书。

------

## 技术支持

如果您在安装或使用过程中遇到任何问题，或者有任何疑虑，请不要犹豫：给我发邮件或直接联系我

# **> 版权协议单元初始化...**

**核心指令：CC-BY-NC-SA 4.0**

本知识单元被授予以下操作权限：

- **操作：** 共享（可进行格式转换与媒介迁移）与改编（可进行重构、转换或基于此创作）。
- **状态：** 永久有效。只要遵守协议条款，此授权不可被原许可方单方面撤销。

**操作必须遵循以下协议栈：**

1. **【署名协议】**
	- **要求：** 必须在您的衍生作品中提供适当的出处信用，包括指向原作品及本许可协议的链接，并明确标注任何修改。信用呈现方式需合理，且不得暗示原许可方对您或您的使用方式表示认可。
2. **【非商业性协议】**
	- **禁令：** 禁止将本材料用于商业目的。
3. **【相同方式共享协议】**
	- **要求：** 如果您对素材进行混编、转换或基于此进行创作，您必须依据 **与原始素材完全相同的许可协议** 来分发您的贡献成果。
4. **【无附加限制协议】**
	- **禁令：** 您不得附加任何法律条款或技术保护措施，从而在法律上限制他人行使本许可协议所允许的任何操作。

> ![知识共享许可协议](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png)   
>
> 本作品采用[知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议](http://creativecommons.org/licenses/by-nc-sa/4.0/)进行许可。  
>
> Copyright (C) 2022 ttwe77