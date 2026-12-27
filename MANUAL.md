# 手动破解流程（Manual Guide）

> 面向**人类**与 **AI Agent** 的分步操作手册。不依赖 fpk 包，直接操作系统二进制与数据库。

> ⚠️ **免责声明**：本流程仅供学习交流与授权测试使用。破解软件许可证可能违反软件许可协议及当地法律法规，**由此产生的任何后果由使用者自行承担**。请于下载后 24 小时内删除，支持正版。

---

## 目录

- [适用场景](#适用场景)
- [前置条件](#前置条件)
- [原理速览](#原理速览)
- [关键常量速查](#关键常量速查)
- [步骤 0：环境检查](#步骤-0环境检查)
- [步骤 1：备份](#步骤-1备份)
- [步骤 2：停止服务](#步骤-2停止服务)
- [步骤 3：动态定位符号（禁止硬编码地址）](#步骤-3动态定位符号禁止硬编码地址)
- [步骤 4：Patch 1 — 跳过云端校验](#步骤-4patch-1--跳过云端校验)
- [步骤 5：Patch 2 — 绕过验签与硬件绑定](#步骤-5patch-2--绕过验签与硬件绑定)
- [步骤 6：构造 payload 并写入数据库](#步骤-6构造-payload-并写入数据库)
- [步骤 7：启动并验证](#步骤-7启动并验证)
- [步骤 8：回滚](#步骤-8回滚)
- [排错](#排错)
- [附录 A：一键脚本（等价于 fpk 的 apply）](#附录-a一键脚本等价于-fpk-的-apply)
- [附录 B：为什么不能只 patch 一处](#附录-b为什么不能只-patch-一处)

---

## 适用场景

- fnOS 系统升级后 `trim_license` 二进制被替换，原 patch 失效，Seek 许可证显示「异常」
- 未安装 fpk，需要手工完成破解
- AI Agent 需要一份可执行、可验证的标准流程

> **重要**：每次 fnOS 升级后二进制都会变（函数地址、指令位置都不同）。
> 本手册的所有定位均**基于 pclntab 符号表动态解析**，**切勿硬编码地址**。

---

## 前置条件

| 项目 | 要求 |
|------|------|
| 权限 | `root`（需要改系统二进制、系统数据库） |
| 目标二进制 | `/usr/trim/bin/trim_license` |
| 数据库 | `trim_license_admin@/var/run/postgresql/trim_license`，密码 `5NiZskHRrv6FZqijDgXm`（硬编码常量，可用 `strings` 动态提取） |
| 系统命令 | `psql`、`readelf`、`objdump` |
| Python | `python3` + `cryptography`（AES 加密用） |
| 服务管理 | `systemctl stop/start trim_license` |

---

## 原理速览

```
Seek 应用（Go）
  └─ IPC 请求 → trim_license 服务（/usr/trim/bin/trim_license）
       ├─ app/core/task.softLicenseCheckInit
       │    └─ call (*LicenseService).CheckLicense   ← 云端校验（swl.fnnas.com）
       │         └─ 校验不通过 → 把 license.status 写成 3（「异常」）
       │
       ├─ app/core/service.verifySignedLicense
       │    └─ call trimlic.LicenseVerify            ← Ed25519 验签（伪造 sign 必失败）
       │    └─ call hardwareBindingMatches           ← 硬件指纹绑定（NasId/Sn/Mac/Model）
       │
       └─ 数据库 license 表（payload = AES-256-CBC 密文，sign = Ed25519 签名）
```

**破解 = 三件事**：

1. **Patch `softLicenseCheckInit`**：把其中 `call CheckLicense` 的 5 字节改成 `NOP` → 跳过云端校验，`status` 不会再被改成 3
2. **Patch 三个校验函数**：把 `LicenseVerify` / `verifySignedLicense` / `hardwareBindingMatches` 中所有「失败返回点」改写为恒返回 `true` → 伪造 sign 也能通过 IPC 验证
3. **写数据库**：构造 AES 加密 payload 写入 `license` 表（`sign` 随便填，因为验签已被绕过）

> 只做 1 不做 2：`status` 保持 1，但日志持续 `verify failed`，Seek 仍显示「异常」。
> 只做 2 不做 1：验签通过，但云端校验会把 `status` 改回 3。

---

## 关键常量速查

| 名称 | 值 |
|------|-----|
| 二进制 | `/usr/trim/bin/trim_license` |
| 数据库连接 | `-h /var/run/postgresql -U trim_license_admin -d trim_license` |
| 数据库密码 | `5NiZskHRrv6FZqijDgXm`（**官方二进制的硬编码常量**，见下方提取方法） |
| AES-256-CBC 密钥 | `2NGvk4D5VH4pu72YDiPJmeo3ee4TLerv`（32 字节） |
| 加密格式 | `hex(IV(16B) + AES-CBC/PKCS7 密文)` |
| 默认有效截止 | `4102444800000`（2100-01-01，毫秒） |
| 默认 product_id / sku_id | `9` / `14` |
| 默认 group_key / salt | `seek_app` / `VK9GHEdQo3` |
| 日志 | `/var/log/trim_license/error.log` |

### 符号清单（用 pclntab 按名查找，**不要写死地址**）

| 符号 | 用途 |
|------|------|
| `app/core/task.softLicenseCheckInit` | 云端检查入口（patch 其内部 call） |
| `app/core/service.(*LicenseService).CheckLicense` | 云端检查目标函数 |
| `app/core/pkg/trimlic.LicenseVerify` | Ed25519 验签实现 |
| `app/core/service.verifySignedLicense` | 验签封装（尾调用 LicenseVerify） |
| `app/core/service.hardwareBindingMatches` | 硬件绑定校验 |

### 字节模式

| 含义 | 字节 |
|------|------|
| `call rel32` | `E8 xx xx xx xx`，target = 指令VA + 5 + rel32 |
| 失败返回（改写前） | `31 C0 48 81 C4 xx xx xx xx 5D C3`（`xor eax,eax; add rsp,imm32; pop rbp; ret`） |
| 成功返回（改写后） | `B0 01 48 81 C4 xx xx xx xx 5D C3`（`mov al,1; ...`） |
| NOP × 5 | `90 90 90 90 90` |

### 数据库密码说明（固定 · 硬编码）

该密码**不是随机生成**的，而是 fnOS 官方编译时写死在 `trim_license` 二进制里的
DSN 连接串常量，因此**同版本 fnOS 的所有机器密码相同**：

```
host=/var/run/postgresql user=trim_license_admin password=5NiZskHRrv6FZqijDgXm dbname=trim_license sslmode=disable
```

（交叉验证：`trim_open_gateway` 也是同样模式，硬编码 `user=trim_open_gateway password=y4CTEv2YGA`）

**动态提取**（若 fnOS 升级后密码有变，用此法获取，无需猜测）：

```bash
strings -a /usr/trim/bin/trim_license | grep -oE 'user=[^ ]+ password=[^ ]+ dbname=[^ ]+'
# → user=trim_license_admin password=<密码> dbname=trim_license
```

**免密备选**（root 身份，走 postgres 超级用户的 peer 认证，见 pg_hba 的
`local all postgres peer map=trim_root`）：

```bash
psql -h /var/run/postgresql -U postgres -d trim_license    # root 无需密码
```

> 注意：`local all all md5` 决定了用 `trim_license_admin` 连接时**必须**带密码；
> 只有以 root 切到 postgres 超级用户身份才能免密。

---

## 步骤 0：环境检查

```bash
id -u                                  # 必须为 0
for c in psql readelf objdump python3; do command -v $c >/dev/null || echo "缺少 $c"; done
python3 -c "import cryptography; print('cryptography OK')"
ls -l /usr/trim/bin/trim_license
```

**检查点**：`id -u` 输出 `0`，四个命令都能找到，`cryptography OK`。

---

## 步骤 1：备份

```bash
mkdir -p /root/seek-license-backup
cp -a /usr/trim/bin/trim_license /root/seek-license-backup/trim_license.orig
md5sum /usr/trim/bin/trim_license /root/seek-license-backup/trim_license.orig

# 密码固定硬编码在二进制中，动态提取（若已升级版本也可自动适配）
export PGPASSWORD=$(strings -a /usr/trim/bin/trim_license \
  | grep -oE 'user=trim_license_admin password=[^ ]+' | sed 's/.*password=//' | head -1)

psql -h /var/run/postgresql -U trim_license_admin -d trim_license \
  -c "\copy license TO '/root/seek-license-backup/license.csv' WITH CSV HEADER"
cat /root/seek-license-backup/license.csv
```

**检查点**：两个 md5 一致；`license.csv` 导出成功（可能含 1 行记录或只有表头）。

---

## 步骤 2：停止服务

```bash
systemctl stop trim_license
sleep 2
pgrep -f '/usr/trim/bin/trim_license' && echo "仍在运行" || echo "已停止"
```

**检查点**：输出 `已停止`（避免后续写二进制时 `Text file busy`）。

---

## 步骤 3：动态定位符号（禁止硬编码地址）

用仓库自带的 `pclntab.py` 解析 Go 符号表，得到三个函数的**运行时 VA** 与文件偏移：

```bash
cd /path/to/seek-license-tool/app/bin/core    # 本仓库 app/bin/core 目录

python3 - <<'PY'
import subprocess, pclntab

BIN = '/usr/trim/bin/trim_license'
FUNCS = [
    'app/core/task.softLicenseCheckInit',
    'app/core/service.(*LicenseService).CheckLicense',
    'app/core/pkg/trimlic.LicenseVerify',
    'app/core/service.verifySignedLicense',
    'app/core/service.hardwareBindingMatches',
]

out = subprocess.run(['readelf', '-S', BIN], capture_output=True, text=True).stdout
vma = off = None
for line in out.split('\n'):
    if '.text' in line and 'PROGBITS' in line:
        p = line.split(); i = p.index('PROGBITS')
        vma, off = int(p[i+1], 16), int(p[i+2], 16)
        break
print(f'.text VMA=0x{vma:x} FILE_OFF=0x{off:x}  DIFF(VA-文件偏移)=0x{vma-off:x}')

funcs = pclntab.parse_pclntab(BIN)
print(f'pclntab 共解析 {len(funcs)} 个函数')
for n in FUNCS:
    print(f'{n:55s} {hex(funcs[n]) if n in funcs else "❌ 未找到"}')
PY
```

**检查点**：五个符号都能解析出 VA（十六进制）。若某个显示 `❌ 未找到`：

- 说明该版本符号改名 → 用 `readelf -S` 确认 `.gopclntab` 存在，或尝试模糊匹配
  （`pclntab.locate_function(BIN, ['CheckLicense'])`）
- **绝对不要**凭空猜地址

> 📌 下文中的示例地址（如 `0xd58995`）**仅供理解**，实际必须用上面的脚本动态算出。

---

## 步骤 4：Patch 1 — 跳过云端校验

在 `softLicenseCheckInit` 函数体内，找出所有 `E8 rel32` 且跳转目标等于 `CheckLicense` 的 call，改成 `NOP × 5`。

```bash
cd /path/to/seek-license-tool/app/bin/core

python3 - <<'PY'
import pclntab

BIN = '/usr/trim/bin/trim_license'
DIFF = 0x400000   # 由步骤 3 的 readelf 结果确定；常见为 0x400000

funcs = pclntab.parse_pclntab(BIN)
slci = funcs['app/core/task.softLicenseCheckInit']
cl   = funcs['app/core/service.(*LicenseService).CheckLicense']

calls = pclntab.find_call_in_function(BIN, slci, cl)
print('call 点:', [hex(c) for c in calls])
if not calls:
    print('❌ 未找到 call（可能已 patch，或版本差异）')

data = bytearray(open(BIN, 'rb').read())
NOP = b'\x90' * 5
for va in calls:
    foff = va - DIFF
    if data[foff:foff+5] != NOP:
        data[foff:foff+5] = NOP
        print(f'✓ NOP @ VA 0x{va:x} (文件偏移 0x{foff:x})')
    else:
        print(f'= 已是 NOP @ VA 0x{va:x}')
open(BIN, 'wb').write(bytes(data))
PY
```

**检查点**：输出 1~2 个 `✓ NOP @ ...`（不同版本调用点数不同）。若输出 `❌ 未找到` 且不是重复执行，说明版本结构变化，需重新解析。

---

## 步骤 5：Patch 2 — 绕过验签与硬件绑定

在三个校验函数范围内，把失败返回点 `31 C0 48 81 C4 ... 5D C3` 的 `31 C0` 改成 `B0 01`。

> **为什么是这两个字节**：`31 C0` 是 `xor eax,eax`（函数返回 `false`）；
> `B0 01` 是 `mov al,1`（AL=1 → 返回 `true`），长度相同，不破坏后续指令对齐。
> 调用方只认 `AL`（`test %al,%al`）。

```bash
cd /path/to/seek-license-tool/app/bin/core

python3 - <<'PY'
import bisect, pclntab

BIN = '/usr/trim/bin/trim_license'
DIFF = 0x400000
TARGETS = [
    'app/core/pkg/trimlic.LicenseVerify',
    'app/core/service.verifySignedLicense',
    'app/core/service.hardwareBindingMatches',
]

funcs = pclntab.parse_pclntab(BIN)
items = sorted(funcs.items(), key=lambda kv: kv[1])
addrs = [va for _, va in items]
data = bytearray(open(BIN, 'rb').read())
total = 0

for name in TARGETS:
    va = funcs.get(name)
    if va is None:
        print(f'❌ 未找到函数 {name}')
        continue
    i = bisect.bisect_right(addrs, va)
    end = addrs[i] if i < len(addrs) else va + 0x20000
    n = 0
    for foff in range(va - DIFF, min(end - DIFF, len(data) - 11)):
        if (data[foff:foff+2] == b'\x31\xc0'
                and data[foff+2:foff+4] == b'\x48\x81'
                and data[foff+4] == 0xC4
                and data[foff+9] == 0x5D
                and data[foff+10] == 0xC3):
            data[foff:foff+2] = b'\xb0\x01'
            n += 1
            print(f'✓ {name} @ VA 0x{foff+DIFF:x}')
    print(f'  → {name}: 改写 {n} 处')
    total += n

open(BIN, 'wb').write(bytes(data))
print(f'合计改写 {total} 处')
PY
```

**检查点**：三个函数都出现改写记录（实测某版本：`LicenseVerify` 3 处、`verifySignedLicense` 5 处、`hardwareBindingMatches` 3 处；不同版本处数会变化，以实际输出为准）。重复执行会输出 `改写 0 处`（幂等）。

---

## 步骤 6：构造 payload 并写入数据库

### 6.1 生成 AES 加密 payload

```bash
cd /path/to/seek-license-tool/app/bin/core

python3 - <<'PY'
import base64, json, os
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives import padding as sym_padding

KEY = b'2NGvk4D5VH4pu72YDiPJmeo3ee4TLerv'  # 32 字节
payload = {
    "enterpriseID": "ENT-LOCAL",
    "groupKey": "seek_app",
    "productID": 9,
    "skuID": 14,
    "licenseCode": "L-ENTERPRISE",
    "validFrom": 0,
    "validTo": 4102444800000,          # 2100-01-01 (ms)
    "salt": "VK9GHEdQo3",
    "period": 0,
    "feature": {"edition": "enterprise_ultimate", "period": 0},
}
plain = json.dumps(payload, separators=(',', ':')).encode()
padder = sym_padding.PKCS7(128).padder()
padded = padder.update(plain) + padder.finalize()
iv = os.urandom(16)
enc = Cipher(algorithms.AES(KEY), modes.CBC(iv)).encryptor()
ct = enc.update(padded) + enc.finalize()
payload_hex = (iv + ct).hex()

print('PAYLOAD_HEX_LEN =', len(payload_hex))
open('/tmp/payload_hex.txt', 'w').write(payload_hex)
print(payload_hex[:80] + '...')
PY
```

**检查点**：`/tmp/payload_hex.txt` 生成，长度为偶数（通常 ~500+ 字符）。

### 6.2 写入 license 表

表结构要点：**所有列都是 NOT NULL**（`created_at` / `updated_at` 无默认值，必须显式给 `now()`）。

```bash
export PGPASSWORD=$(strings -a /usr/trim/bin/trim_license \
  | grep -oE 'user=trim_license_admin password=[^ ]+' | sed 's/.*password=//' | head -1)
PSQL="psql -h /var/run/postgresql -U trim_license_admin -d trim_license"

# 取最新 payload hex
PH=$(cat /tmp/payload_hex.txt)
SIGN=$(python3 -c "print('L'*128)")   # 伪造签名即可（步骤 5 已绕过验签）

# 表里是否已有记录
EXISTS=$($PSQL -t -A -c "SELECT count(*) FROM license;")

if [ "$EXISTS" = "0" ]; then
  # 无现成许可证 → INSERT（注意 created_at / updated_at 必须给值）
  $PSQL -c "INSERT INTO license
    (license_code, name, type, product_id, sku_id, group_key, salt, sign, payload,
     valid_from, valid_to, period, status, tag, expire_soon_notify, created_at, updated_at)
    VALUES ('L-ENTERPRISE', '飞牛素材库企业旗舰版', 'Soft', 9, 14, 'seek_app', 'VK9GHEdQo3',
            '$SIGN', '$PH', 0, 4102444800000, 0, 1, 'Enterprise', 0, now(), now());"
else
  # 已有记录 → UPDATE
  $PSQL -c "UPDATE license SET
      license_code='L-ENTERPRISE', name='飞牛素材库企业旗舰版', tag='Enterprise',
      status=1, valid_from=0, valid_to=4102444800000, period=0,
      payload='$PH', sign='$SIGN', group_key='seek_app',
      product_id=9, sku_id=14, salt='VK9GHEdQo3', updated_at=now()
    WHERE id = (SELECT id FROM license ORDER BY id LIMIT 1);"
fi

$PSQL -c "SELECT id, license_code, status, tag, valid_to FROM license;"
```

**检查点**：输出 `status = 1`、`license_code = L-ENTERPRISE`、`valid_to = 4102444800000`。

### 6.3 可选：自定义等级 / 有效期

| 字段 | 说明 | 可选值 |
|------|------|--------|
| `feature.edition` | 权益等级 | `free` / `trial` / `team` / `enterprise` / `enterprise_ultimate` |
| `validFrom` / `validTo` | 生效 / 截至时间（毫秒） | `0` ~ `4102444800000` |
| `licenseCode` | 授权码 | 任意字符串（需与 `license.license_code` 一致） |

---

## 步骤 7：启动并验证

```bash
systemctl start trim_license
sleep 3
systemctl is-active trim_license

# 1) 数据库状态
export PGPASSWORD=$(strings -a /usr/trim/bin/trim_license \
  | grep -oE 'user=trim_license_admin password=[^ ]+' | sed 's/.*password=//' | head -1)
psql -h /var/run/postgresql -U trim_license_admin -d trim_license \
  -t -A -c "SELECT status, license_code, tag FROM license;"
```

等待 **1~2 分钟**（验证周期约 60 秒），然后检查日志：

```bash
tail -30 /var/log/trim_license/error.log | grep -E "verify failed|sign invalid|not valid"
# 期望：无任何输出
```

**检查点**（全部满足才算成功）：

- [ ] `status = 1`
- [ ] `trim_license` 服务 `active`
- [ ] `/var/log/trim_license/error.log` 最近 1~2 分钟内**没有** `verify failed` / `sign invalid` / `not valid license`
- [ ] Seek 应用界面许可证不再显示「异常」

### 可选：用工具内置状态检查

```bash
cd /path/to/seek-license-tool/app/bin
python3 cli.py status
```

期望看到 `二进制已 patch: 是`、`等级: enterprise_ultimate`、`状态: 1`。

---

## 步骤 8：回滚

```bash
systemctl stop trim_license
sleep 2

# 1) 恢复二进制
cp -a /root/seek-license-backup/trim_license.orig /usr/trim/bin/trim_license
md5sum /usr/trim/bin/trim_license /root/seek-license-backup/trim_license.orig

# 2) 恢复数据库（若备份含记录）
export PGPASSWORD=$(strings -a /usr/trim/bin/trim_license \
  | grep -oE 'user=trim_license_admin password=[^ ]+' | sed 's/.*password=//' | head -1)
PSQL="psql -h /var/run/postgresql -U trim_license_admin -d trim_license"
$PSQL -c "TRUNCATE license;"
$PSQL -c "\copy license FROM '/root/seek-license-backup/license.csv' WITH CSV HEADER"

systemctl start trim_license
sleep 3
systemctl is-active trim_license
```

**检查点**：md5 与备份一致；`license` 表恢复为备份时的内容。

---

## 排错

| 现象 | 原因 | 处理 |
|------|------|------|
| Seek 仍显示「异常」，日志有 `verify failed` / `sign invalid` | 步骤 5 未生效 | 确认 `LicenseVerify` 内的字节改成了 `B0 01`；注意 `verifySignedLicense` 是**尾调用**，只 patch `verifySignedLicense` 无效，必须 patch `LicenseVerify` 本体 |
| `status` 变成 3 | 步骤 4 未生效（云端校验跑了） | 检查 `softLicenseCheckInit` 内 call 是否已是 `90 90 90 90 90` |
| `ERROR: null value in column "created_at"` | INSERT 缺 `created_at`/`updated_at`（NOT NULL） | 用 6.2 的 INSERT（带 `now(), now()`） |
| `Text file busy` | 服务未停止 | 先 `systemctl stop trim_license`，等 2 秒 |
| `❌ 未找到` 某个符号 | 版本变化/函数改名 | 用 `pclntab.locate_function(BIN, ['关键字'])` 模糊匹配；或确认 `.gopclntab` 段存在 |
| 改完没效果 / 服务起不来 | 改错了字节或地址 | 用步骤 8 回滚，重新按步骤 3 定位 |
| `psql: FATAL: password authentication failed` | 密码/用户不对 | 用 `strings -a /usr/trim/bin/trim_license \| grep -oE 'user=trim_license_admin password=[^ ]+'` 动态提取密码（官方升级后可能变化），确认 `-U trim_license_admin -d trim_license` |
| 改了旧地址没作用 | 使用了旧的硬编码地址（升级后地址已变） | 一律用步骤 3 的 pclntab 动态定位 |

### 快速判断当前二进制是否需要重新 patch

```bash
cd /path/to/seek-license-tool/app/bin/core
python3 - <<'PY'
import patcher
p = '/usr/trim/bin/trim_license'
print('云端检查已跳过 (is_patched):', patcher.is_patched(p))
print('验签已绕过 (is_verify_bypassed):', patcher.is_verify_bypassed(p))
PY
```

两者都为 `True` 才代表完整破解；任一为 `False` → 重新执行步骤 4~5（或直接 `python3 cli.py apply`）。

---

## 附录 A：一键脚本（等价于 fpk 的 apply）

如果仓库代码就在本地，**推荐直接用内置模块**（内部逻辑与上述手动步骤完全一致，且自动适配版本）：

```bash
cd /path/to/seek-license-tool/app/bin
python3 cli.py apply            # 完整破解

python3 cli.py apply \
  --edition enterprise_ultimate \
  --license-code L-ENTERPRISE \
  --name 飞牛素材库企业旗舰版 \
  --valid-from 0 \
  --valid-to 4102444800000

python3 cli.py remove           # 回滚（恢复二进制 + 恢复官方许可证）
python3 cli.py status           # 状态检查
```

等价的最小 Python 调用：

```python
import sys; sys.path.insert(0, 'core')
import manager

ok, steps = manager.apply_license(
    edition='enterprise_ultimate',
    license_code='L-ENTERPRISE',
    name='飞牛素材库企业旗舰版',
    valid_from=0,
    valid_to=4102444800000,
)
for s in steps: print(' ', s)
print('成功' if ok else '失败')
```

---

## 附录 B：为什么不能只 patch 一处

| 只做了什么 | 结果 |
|-----------|------|
| 只 patch `softLicenseCheckInit`（跳过云端） | `status` 保持 1，但 IPC 每次 `verifySignedLicense` 验签失败 → Seek 显示「异常」，日志刷 `verify failed` |
| 只 patch `verifySignedLicense`（不 patch `LicenseVerify`） | 无效：`verifySignedLicense` 是**尾调用**，直接 `ret` 返回 `LicenseVerify` 的结果 |
| 只 patch `LicenseVerify` | 仍可能被 `hardwareBindingMatches` 拦下（部分场景） |
| 三处都 patch | ✅ 正常：`LicenseVerify`、`verifySignedLicense`、`hardwareBindingMatches` 全部恒返回 `true` |

**验证链路（IPC 请求 Seek → trim_license）**：

```
IpcService.Get
  └─ verifySignedLicense
       ├─ LicenseVerify           (Ed25519 验签)
       └─ hardwareBindingMatches  (硬件绑定)
```

---

## 变更记录（与工具版本对应）

| 版本 | 关键变更 |
|------|---------|
| v1.0.0 | 初始版：云端校验 patch + 数据库写入 |
| v1.0.1 | WebUI 改为 TCP 17202 端口直连 |
| v1.0.2 | 修复无现成许可证时 INSERT 缺 `created_at/updated_at` 导致失败 |
| v1.0.3 | 新增**验签 + 硬件绑定校验绕过**（`LicenseVerify` / `verifySignedLicense` / `hardwareBindingMatches`） |
| — | 本文档：手动流程（对应 v1.0.3） |
