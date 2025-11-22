> # S/MIME 证书

申请与使用全指南

## 什么是 S/MIME 证书？

S/MIME 证书是用于电子邮件安全的 "数字身份证"，能为您的工作邮件提供三重保护：

-  **加密保护**：防止邮件内容在传输过程中被窃听、篡改
- **数字签名**：证明邮件确实由您发送，杜绝伪造
- **身份验证**：让收件人快速确认您的真实身份，提升沟通可信度

------

##  证书申请流程

### 第一步：准备配置文件

请创建以下 2 个纯文本文件（文件名必须完全一致），并填写个人信息：

#### 文件 1：`smime.cnf`（核心配置文件）

```ini
# S/MIME证书配置文件
[ req ]
default_bits        = 4096          # 加密强度（无需修改）
default_keyfile     = smime.key      # 私钥文件名（无需修改）
distinguished_name  = req_distinguished_name
req_extensions      = req_ext
prompt              = no             # 自动填充，无需手动输入（无需修改）
encrypt_key         = no             # 不加密私钥（便于后续使用，无需修改）

[ req_distinguished_name ]
countryName         = CN             # 国家：中国填CN，其他国家请修改
stateOrProvinceName = Beijing        # 省份：填写您所在的省份（英文/拼音）
localityName        = Beijing        # 城市：填写您所在的城市（英文/拼音）
organizationName    = Your Company Name  # 公司名称：填写公司全称（英文）
commonName          = Your Full Name     # 您的姓名：填写您的姓名或昵称（英文/拼音）
emailAddress        = your.email@company.com  # 工作邮箱：填写常用工作邮箱

[ req_ext ]
keyUsage            = digitalSignature, keyEncipherment  # 密钥用途（无需修改）
extendedKeyUsage    = emailProtection, clientAuth        # 扩展用途（无需修改）
subjectAltName      = email:your.email@company.com       # 邮箱地址：与上方一致,email:不可删去
```

#### 文件 2：`smime_ext.cnf`（扩展配置文件）

```ini
[ smime_ext ]
keyUsage = digitalSignature, keyEncipherment  # 密钥用途（无需修改）
extendedKeyUsage = emailProtection, clientAuth        # 扩展用途（无需修改）
subjectAltName = email:your.email@company.com       # 工作邮箱：与上方一致,email:不可删去
subjectKeyIdentifier = hash  # 主题密钥标识（无需修改）
authorityKeyIdentifier = keyid,issuer  # 颁发机构密钥标识（无需修改）
```

### 第二步：填写个人信息（关键！）

请将两个文件中**需要修改**的字段按以下要求填写：

| 字段名称              | 填写说明                                             | 正确示例                   | 错误示例                                |
| --------------------- | ---------------------------------------------------- | -------------------------- | --------------------------------------- |
| `countryName`         | 国家代码（中国固定填 CN）                            | `CN`                       | `中国`/`cn`                             |
| `stateOrProvinceName` | 省份（英文 / 拼音，首字母大写）                      | `Guangdong`/`Jiangsu`      | `广东`/`guangdong`                      |
| `localityName`        | 城市（英文 / 拼音，首字母大写）                      | `Shenzhen`/`Shanghai`      | `深圳`/`shenzhen`                       |
| `organizationName`    | 公司全称（与营业执照一致，英文）                     | `JiFu Communication Group` | `寄服交流群`/`jifu communication group` |
| `commonName`          | 真实姓名或昵称（英文 / 拼音，姓大写 + 名首字母大写） | `Zhang San`/`Citlali`      | `张三`/`zhang san`                      |
| `emailAddress`        | 常用工作邮箱                                         | `zhangsan@outlook.com`     | `zhangsan`                              |

⚠️ **重要提醒**：

1. 两个文件中的`emailAddress`必须完全一致，否则申请失败
2. 所有信息需填写英文 / 拼音，**禁止使用中文**
3. 信息需真实有效，将用于证书身份验证
4. 保存为指定格式，**不要保存为 Word/PDF/TXT**

### 第三步：提交文件给我

将填写完成的`smime.cnf`和`smime_ext.cnf`两个文件通过以下方式提交：

- 邮件附件
- 即时通讯工具直接发送
-  U 盘拷贝

------

## 收到的证书文件说明

我完成签发后，您将收到 4 个文件，各文件用途和安全级别如下：

| 文件名称    | 类型             | 核心用途                  | 安全级别         | 关键说明                                                     |
| ----------- | ---------------- | ------------------------- | ---------------- | ------------------------------------------------------------ |
| `smime.key` | 私钥文件         | 邮件加密 / 签名的核心密钥 | 最高（绝对保密） | 1. 等同于 "数字身份证密码"，**严禁分享给任何人**2. 不可通过邮件 / 即时通讯发送3. 丢失将导致证书失效，需重新申请 |
| `smime.csr` | 证书签名请求文件 | 申请记录备份              | 普通（存档即可） | 1. 包含您填写的个人信息和公钥2. 已处理完成，无需导入客户端3. 建议存档备用（如后续续签） |
| `smime.crt` | 证书文件         | 向收件人证明您的身份      | 公开（可分享）   | 1. 包含姓名、邮箱、有效期、颁发机构等信息2. 可安全分享给需要验证您身份的人3. 有效期为 180 天，到期前需续签 |
| `smime.p12` | 整合证书文件     | 邮件客户端安装使用        | 最高（绝对保密） | 1. 一站式安装包，包含私钥、证书、根证书2. **无需密码**，可直接导入邮件客户端3. 包含私钥，不可随意转发 |

注：生成的`smime.key`与`smime.p12`默认无密码，若需添加密码请执行以下命令：

```bash
# 为smime.key添加密码：
openssl rsa -aes512 -in smime.key -out smime_encrypted.key

# 为smime.p12添加密码：
openssl pkcs12 -export -in smime.crt -inkey smime.key -out smime_encrypted.p12
```

------

## 下一步操作与文件保管

### 1. 核心操作

- 导入`smime.p12`文件到您的工作邮件客户端（如 Outlook、Thunderbird）
- 备份所有 4 个文件到安全位置
- 若在公共电脑操作，立即删除临时文件，避免泄露

### 2. 推荐文件管理结构

```plaintext
📁 S/MIME证书（加密文件夹）
├── 🔒 smime.key        （私钥文件，重点保护）
├── 📄 smime.crt        （证书文件，可分享）
├── 📦 smime.p12        （安装文件，常用。包含私钥，妥善保管）
└── 📋 smime.csr        （申请记录，备份）
```

### 3. 保管注意事项

- 私钥文件（`smime.key`）和整合文件（`smime.p12`）需单独加密存储
- 避免存储在未加密的电脑桌面、公共云盘、U 盘根目录
- 若设备丢失，立即联系 IT 部门撤销当前证书

------

## 常见问题（FAQ）

### 申请阶段

**Q：填写信息时，姓名可以用拼音全小写吗？**A：不建议。建议采用 "姓全大写 + 名首字母大写" 格式（如`Zhang San`），便于收件人识别，且符合国际通用规范。

**Q：我有多个工作邮箱，能都绑定到一个证书吗？**A：目前仅支持绑定 1 个主要邮箱地址，请填写最常用的工作邮箱。若需多邮箱保护，可联系 IT 部门申请多个证书。

**Q：配置文件保存时，系统提示 "选择文件格式"，该怎么选？**A：选择 所有文件\*/\*，不要选择 "TXT"、"Word 文档" 或 "PDF"。

**Q：提交文件后发现信息填写错误，怎么办？**A：直接修改配置文件中的错误信息，重新发送给我即可，无需删除之前的提交。

### 接收与使用阶段

**Q：我只需要导入`smime.p12`文件吗？其他文件需要导入吗？**A：是的，仅需导入`smime.p12`文件即可满足邮件加密 / 签名需求，其他文件用于备份和存档，无需导入客户端。

**Q：如果不小心把`smime.key`发给别人了，有什么风险？**A：他人可能冒用您的身份发送邮件或解密您的加密邮件。请立即联系我，我们会撤销当前证书并重新为您签发。

**Q：证书有效期 180 天，到期前会有提醒吗？**A：不会，您需要告诉我，我会为您续签。

**Q：我可以在多台电脑（如办公电脑、笔记本）上使用证书吗？**A：可以。但需通过加密方式（如加密 U 盘、内网传输）将`smime.p12`文件复制到其他设备，避免传输过程中泄露。

------

# 规定

哟呵，听好了啊。你能随便复制、重新分发这文档，用啥媒介格式都行，还能改编、重新组合、改造创作。但前提是得守着那许可条款，许可方可不会收回你的这些自由。

条款如下：你得署名，得注明出处，给个许可协议链接，还得说改没改，用合理方式署名就行，别暗示许可方认可你那使用方式。不能拿这材料去搞商业用途。要是你改编创作了，就得用跟原素材一样的许可协议分发你的作品。另外，别加啥法律条款或者技术措施去限制别人行使许可里的权利。就这么回事儿，都给我记清楚咯。

> ![知识共享许可协议](https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png)   
>
> 本作品采用[知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议](http://creativecommons.org/licenses/by-nc-sa/4.0/)进行许可。  
>
>  Copyright (C) 2022 ttwe77