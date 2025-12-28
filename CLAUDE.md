# itchatmp 项目分析文档

## 项目概述

itchatmp 是一个开源的微信公众号/企业号接口库，使用 Python 调用微信公众号接口。基于 Tornado 框架，支持异步协程调用。

## 升级到 Tornado 6.x 记录

### 决策

- **Python 版本**: 3.5+ (移除 Python 2.7 支持)
- **向后兼容**: 不保留旧版 Tornado 代码

---

## 废弃 API 清单

| 废弃 API | 替代方案 |
|---------|---------|
| `@gen.coroutine` | `async def` |
| `gen.Return` | `return` |
| `gen.sleep()` | `asyncio.sleep()` |
| `tornado.gen.Future` | `asyncio.Future` |
| `yield` (等待 Future) | `await` |

---

## 已修改的文件

| 文件 | 修改内容 |
|------|----------|
| `returnvalues.py` | `tornado.gen.Future` → `asyncio.Future`，`collections.MutableMapping` 兼容性 |
| `config.py` | `COROUTINE = True`，移除 `itchatmphttp` 检测 |
| `components/register.py` | `@gen.coroutine` → `async def`，`yield` → `await`，移除 ThreadPoolExecutor，WSGIAdapter → WSGIContainer |
| `controllers/mpapi/mp/wrapped.py` | 迁移 `send()` 为 async 函数 |
| `controllers/mpapi/mp/utils.py` | 迁移 `download_qrcode()` 为 async 函数 |
| `controllers/mpapi/base/common.py` | 迁移 `TokenClass` 和 `ServerListClass` 为 async |
| `controllers/mpapi/requests/__init__.py` | 使用 `tornado.httpclient.AsyncHTTPClient` 替代 `itchatmphttp` |
| `setup.py` | `tornado>=6.0.0`，移除 `futures`，Python 3 only |
| `README.md` | 更新示例代码为 `async/await`，移除 `itchatmphttp` 依赖 |

---

## 额外修复

在迁移过程中发现并修复了以下兼容性问题：

### 1. Python 3.10+ 兼容性

```python
# 修复前
from tornado.gen import Future
class NotDict(collections.MutableMapping):

# 修复后
try:
    from collections.abc import MutableMapping
except ImportError:
    from collections import MutableMapping
import asyncio
class NotDict(MutableMapping):
```

### 2. Tornado 6.x WSGI 移除

```python
# 修复前
from tornado.wsgi import WSGIAdapter
return WSGIAdapter(app)

# 修复后
from tornado.wsgi import WSGIContainer
return WSGIContainer(app)
```

### 3. itchatmphttp 依赖移除

```python
# 修复前 - 依赖 itchatmphttp 模块
from itchatmphttp import requests

# 修复后 - 使用 tornado.httpclient
import tornado.httpclient
http_client = tornado.httpclient.AsyncHTTPClient()
```

### 4. TokenClass 重构

```python
# 修复前 - 使用 gen.coroutine
class TokenClass:
    def token_function_producer(self, forceSync=False):
        if COROUTINE and not forceSync:
            @gen.coroutine
            def _update_access_token():
                yield requests.get(url)
                raise gen.Return(r)
            return _update_access_token

# 修复后 - 使用 async/await
class TokenClass:
    self._tokenFunction = self._update_access_token

    async def _update_access_token(self):
        r = await requests.get(url)
        return r
```

---

## 迁移示例

### 旧代码 (Tornado 4.x/5.x)

```python
@gen.coroutine
def example():
    yield gen.sleep(1)
    raise gen.Return(result)
```

### 新代码 (Tornado 6.x+)

```python
async def example():
    await asyncio.sleep(1)
    return result
```

---

## 依赖更新

```python
# setup.py
install_requires=[
    'tornado>=6.0.0',
    'cryptography',
    'requests',
]
```

---

## 测试验证

```bash
PYTHONPATH="/mnt/d/github/itchatmp:$PYTHONPATH" python -c 'import itchatmp; print(itchatmp.__version__)'
# 输出: 0.0.17
```

---

## 核心架构

```
用户 → Tornado服务器 → 消息处理 → 微信API
              ↓
        消息回调函数 (async)
```

---

## 关键文件

| 文件 | 功能 |
|------|------|
| `server.py` | 服务器核心配置 |
| `components/register.py` | HTTP 处理器和消息路由 |
| `views/crypto.py` | 加解密和签名验证 |
| `views/msgconstruct.py` | XML 消息编解码 |
| `controllers/mpapi/base/common.py` | Token 管理 |
| `controllers/mpapi/requests/__init__.py` | 异步 HTTP 客户端 |

---

## 消息类型定义 (`content.py`)

### 收入消息类型 (INCOME_MSG)
- TEXT, IMAGE, RECORDING, VOICE, VIDEO
- SHORT_VIDEO, LOCATION, LINK, EVENT

### 发送消息类型 (OUTCOME_MSG)
- TEXT, IMAGE, VOICE, VIDEO, MUSIC, NEWS, CARD
