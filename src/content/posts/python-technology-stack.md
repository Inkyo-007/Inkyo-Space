---
title: Python 常用技术栈
published: 2026-12-02
updated: 2026-12-02
description: 'Python 的一些常用技术栈'
image: ''
tags: [Python, 开发, 笔记]
category: '技术'
draft: false
lang: 'zh_CN'
---

以下内容由 Agent 生成，以后可能会由人类重编写。

## 1. Ruff —— 代码风格检查 + 自动格式化

**解决什么问题：** 代码写得"能跑"和写得"规范"是两回事。比如未使用的 import、行太长、变量名不规范、可以简化的写法——人工检查很累，Ruff 帮你自动检查甚至自动修复。

**用法：**

```bash
uvx ruff check .        # 检查问题
uvx ruff check --fix .  # 检查并自动修复能修的部分
uvx ruff format .       # 自动格式化代码（等价于 black）
```

**举例：** 你写了这样的代码：

```python
import os
import requests

def fetch_data(url):
    data=requests.get(url).json()
    return data
```

`ruff check` 会告诉你 `os` 被 import 了但没用（F401）；`ruff format` 会把 `data=requests...` 改成 `data = requests...`（等号两边加空格）。它的前身是 flake8 + isort + black 三个工具，Ruff 用 Rust 重写后合成了一个，速度提升几十倍。

## 2. basedpyright —— 静态类型检查器

**解决什么问题：** Python 是动态类型语言，变量类型在运行时才确定。这很灵活，但也意味着"传错了类型"这种 bug 只有运行时才能发现。类型检查器在**写代码阶段**就帮你抓出这类错误。

**前提：** 需要你在代码里写类型注解（type hints）：

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

greet("Alice")   # ✅ 正确
greet(123)       # ❌ basedpyright 报错：期望 str，得到了 int
```

**用法：**

```bash
uvx basedpyright        # 检查整个项目
```

实际开发中它主要集成在编辑器里（VS Code 装 Pyright 插件，或配置 basedpyright），写代码时红波浪线实时提示。

**为什么是 basedpyright 而不是 pyright：** pyright 是微软出的，basedpyright 是它的社区加强版——默认开启更严格的检查，修了一些微软不愿修的问题。对初学者来说，严格模式刚开始会觉得"烦"，但它教给你的都是好习惯。

## 3. pytest —— 测试框架

**解决什么问题：** 验证你的代码行为是否符合预期。作为工程师你应该不陌生，pytest 是 Python 生态的事实标准，比标准库的 unittest 简洁得多。

**用法对比：** unittest 需要写类和继承，pytest 只需要普通函数 + `assert`：

```python
# src/mypackage/calc.py
def add(a: int, b: int) -> int:
    return a + b

# tests/test_calc.py
from mypackage.calc import add

def test_add():
    assert add(1, 2) == 3
    assert add(-1, 1) == 0
```

```bash
uv run pytest           # 自动发现 tests/ 目录下所有 test_*.py 并运行
```

**进阶常用功能（先知道有这些东西就行）：**

- **fixture**：测试前准备资源（如临时数据库连接），用 `@pytest.fixture` 装饰器
- **参数化**：`@pytest.mark.parametrize` 一个函数测多组输入输出
- **pytest-cov**：`pytest --cov` 查看测试覆盖率

## 4. Pydantic —— 数据校验与建模

**解决什么问题：** Python 的 dict 没有任何约束——字段名打错、类型不对，都要运行到那里才炸。Pydantic 让你用类定义"数据应该长什么样"，运行时自动校验和转换。

**举例：**

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
    email: str

# 正常情况
user = User(name="Alice", age=30, email="alice@example.com")

# age 传了字符串 "30"？自动转成 int 30
user = User(name="Bob", age="30", email="bob@example.com")

# 缺字段或类型无法转换？立刻抛出清晰的错误
user = User(name="Charlie", age="not a number", email="...")
# ValidationError: age - Input should be a valid integer
```

**典型使用场景：** 解析 API 返回的 JSON、读取配置文件、定义函数的复杂入参。它还和类型检查器完美配合——`user.age` 会被 basedpyright 识别为 `int`。

**相关工具：** `pydantic-settings` 可以管理环境变量配置，项目稍大就会用到。

## 5. pre-commit —— Git 提交前的自动检查

**解决什么问题：** 上面这些工具再好，忘了运行就白搭。pre-commit 是一个 Git 钩子框架：**每次 `git commit` 时自动执行你配置的检查，检查不通过就不让提交。**

**用法：** 在项目根目录创建 `.pre-commit-config.yaml`：

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
```

然后安装钩子：

```bash
uvx pre-commit install      # 装一次，以后每次 commit 自动生效
```

之后工作流程变成：你 `git commit` → pre-commit 自动跑 ruff 检查并修复 → 如果有修不了的问题，提交被拦截，你修完再提交。**脏代码永远进不了仓库。**

## 6. poethepoet —— 任务运行器

**解决什么问题：** 项目里的命令越来越多：`ruff check . --fix`、`ruff format .`、`pytest --cov`、`basedpyright`……记不住也懒得敲。poethepoet 让你把这些命令定义成**短名字的任务**，写在 `pyproject.toml` 里。

**配置举例（在 pyproject.toml 中）：**

```toml
[tool.poe.tasks]
lint      = "ruff check --fix ."
format    = "ruff format ."
typecheck = "basedpyright"
test      = "pytest --cov"

# 还可以组合：check 任务按顺序执行上面四个
check = ["lint", "format", "typecheck", "test"]
```

**用法：**

```bash
uv run poe lint       # 跑检查
uv run poe test       # 跑测试
uv run poe check      # 一条命令跑完所有检查
```

可以理解为 Python 版的 `make`，但配置写在 TOML 里，跨平台（Makefile 在 Windows 上不好用），团队成员 `uv run poe check` 一条命令就能验证一切。

## 它们如何协作

串起来看，你的日常开发流程是这样的：

```
写代码（编辑器里 basedpyright 实时提示类型错误）
   ↓
git commit
   ↓
pre-commit 自动触发：ruff 检查 + 格式化（拦住低级问题）
   ↓
推代码前：uv run poe check（完整跑一遍 lint + 类型检查 + 测试）
   ↓
全部通过，放心提交
```

- **Ruff** 管代码风格和明显错误
- **basedpyright** 管类型正确性
- **pytest** 管运行时行为正确性
- **Pydantic** 管数据在进入程序时的合法性
- **pre-commit** 保证上面这些"每次都被执行"
- **poethepoet** 保证上面这些"一条命令就能执行"

---

## basedpyright vs Pydantic

它们都和"类型"有关，所以初学者容易混淆，但实际上**工作阶段完全不同，解决的问题也不同**。一句话概括：

- **basedpyright**：静态检查——代码**还没运行**时，检查你写的代码逻辑上类型对不对
- **Pydantic**：运行时校验——程序**正在运行**时，检查传进来的数据合不合法

## 用一个例子看清楚

假设你在写一个接收用户注册信息的功能：

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int

def send_welcome_email(user: User) -> None:
    print(f"Sending email to {user.name}")
```

### basedpyright 管的是这里

```python
user = User(name="Alice", age=30)

send_welcome_email(user)      # ✅ 类型是 User，正确
send_welcome_email("Alice")   # ❌ basedpyright 报错：期望 User，得到了 str
send_welcome_email(123)       # ❌ 报错
```

注意：**这些代码一行都还没执行**。basedpyright 只是"读"你的代码，像批改作业一样指出问题。它是在编辑器里画红波浪线、或在 CI 里跑的那个工具。它对程序运行**没有任何影响**——即使它有报错，你强行 `python main.py` 代码照样跑（然后可能在运行时炸掉）。

### Pydantic 管的是这里

```python
# 数据来自外部：HTTP 请求、JSON 文件、用户输入……
raw_data = {"name": "Alice", "age": "not a number"}

user = User(**raw_data)   # ❌ 运行时立刻抛出 ValidationError
```

程序**运行到这一行**时，Pydantic 检查 `age` 是不是真的 int，不是就立刻抛出详细的错误，而不是让脏数据流进你的业务逻辑深处才爆炸。

## 为什么两个都需要？

假设没有 Pydantic，只有 basedpyright：

```python
def process(data: dict) -> None:
    age = data["age"]
    if age < 18:   # basedpyright 觉得没问题，dict 里取出来的嘛
        ...

# 运行时，外部系统传来的 JSON：{"age": "十七"}
process({"age": "十七"})   # 💥 TypeError，程序崩溃在用户面前
```

basedpyright 帮不了你——因为**外部数据长什么样，在写代码时是未知的**。JSON、API 响应、数据库记录、用户表单，这些只有运行时才知道内容。

反过来，假设只有 Pydantic，没有 basedpyright：

```python
def send_welcome_email(user: User) -> None:
    print(f"Sending to {user.name}")

user = User(name="Alice", age=30)
send_welcome_email(user.age)   # 传错了，传了 int
```

Pydantic 帮不了你——这里**没有数据校验的入口**，错误是你自己代码写岔了。这种错误要运行到 `user.name` 才会炸（`'int' object has no attribute 'name'`），而 basedpyright 在你敲下这行代码的瞬间就能指出来。

## 对照表

| | basedpyright | Pydantic |
|---|---|---|
| 工作时机 | 写代码时（静态分析） | 程序运行时 |
| 检查对象 | **你的代码**：变量、函数参数、返回值 | **外部数据**：JSON、配置、用户输入 |
| 报错方式 | 编辑器红波浪线 / CI 报错 | 运行时抛 `ValidationError` |
| 对程序运行的影响 | 无（它只是个"阅读者"） | 有（它是代码的一部分） |
| 失败后果 | 不通过 CI，不让合并代码 | 程序拒绝脏数据，保护业务逻辑 |

## 它们配合得最好的一点

Pydantic 的模型定义（`class User(BaseModel)`）本身就是标准的类型注解，所以 basedpyright 能完全理解它：

```python
user = User(name="Alice", age=30)
user.age        # basedpyright 知道这是 int
user.age + 1    # ✅ 通过
user.age.upper()  # ❌ basedpyright 报错：int 没有 upper 方法
```

也就是说：**Pydantic 在程序边界（入口处）把脏数据挡在门外并转成干净的类型，basedpyright 保证门内的代码对这些类型用得正确。** 一个是门卫，一个是质检员，职责不重叠，配合起来才完整。