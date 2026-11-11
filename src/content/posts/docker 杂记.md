---
title: docker 杂记
published: 2026-08-19
updated: 2026-11-11
description: '用于备忘的 docker 学习笔记'
image: ''
tags: [开发, Docker, 笔记]
category: '技术'
draft: false
lang: 'zh_CN'
---

## Docker 杂记

学习 Docker 时的随笔记录。

## 正文

### pull

用于从仓库中下载镜像。

```bash
docker pull <registry>/<namespace>/<image>:<tag>
## example
docker pull docker.io/library/nginx:latest
docker pull docker.n8n.io/n8nio/n8n
```

其中：

- **registry**：代表仓库地址，`docker.io` 是 Docker Hub 的官方仓库。在不填写时默认指代官方仓库。
- **namespace**：代表命名空间（作者名），`library` 是 Docker 官方仓库的命名空间。在不填写时默认指代官方命名空间。
- **tag**：代表标签（版本号），可以指定获取某个镜像的版本，`latest` 表示最新版本。在不填写时默认指代最新版本。

参数：

- `--platform=<xxx>`：表示拉取特定 CPU 架构的镜像，如 `linux/amd64`, `linux/arm64`, `linux/arm/v7` 等。

### images

列出所有下载过的镜像。

```bash
docker images
```

### rmi

删除某一下载过的镜像。

```bash
docker rmi <image id>
```

### run

用镜像创建并运行容器。

```bash
docker run <image | image id>
## example
docker run nginx
```

参数：

- `-d`：代表让容器在后台执行。
- `-p <宿主机端口>:<容器端口>`：端口映射。由于一般容器网络与宿主机隔离，所以可以用端口映射，通过宿主机端口来访问容器端口。
- `-v <宿主机目录>:<容器目录>`：挂载卷。绑定宿主机与容器内的目录，当其中一端修改，另一端也会同步保存修改。
- `-e <环境变量信息>`：用于传递环境变量。
- `--name <自定义名称>`：可以给容器起一个自定义名称。该名称必须在宿主机上唯一，不能重复。在后续的 `stop` / `rm` / `logs` 等命令中，可以用这个名字代替 `image id` 的位置。但 `run` 命令本身仍然必须写镜像名。
- `-it`：通过控制台进入容器。可以衔接 `--rm`：当从容器退出时自动删除，用于临时调试。
- `--restart <策略>`：配置容器停止时的重启策略。常用策略：
    - `always`：只要容器停止就立即重启。
    - `unless-stopped`：类似 `always`，但手动停止不会尝试重启。

### create

用镜像创建容器（不运行）

```bash
docker create <image | image id>
```

要启动需要使用 `start` 命令。

### ps

查看正在运行的容器。

```bash
docker ps
```

参数：

- `-a`：显示所有容器，包括未运行的容器。
- `-q`：只显示容器的 ID。

### rm

删除容器。

```bash
docker rm <container id>
```

参数：

- `-f`：强制删除。可以删除正在运行的容器。
- `-v`：删除与容器关联的卷。通常与 `-f` 一起使用，以确保容器及其数据都被删除。

### start / stop

启用/停止已有的容器。

```bash
docker start <container id>
docker stop <container id>
```

需要知道的是，`docker stop` 不是瞬间杀死容器，而是会发送一个 SIGTERM 信号给容器，给它一些时间进行优雅关闭。如果等 10 秒还没有停止，才会发送 SIGKILL 信号强制终止。可以用 `-t <秒数>` 参数来指定等待时间。理解这个对写 `Dockerfile` 或者管理容器的脚本非常重要。

### inspect

展示容器的检查信息。

```bash
docker inspect <container id>
```

### logs

查看容器的日志。

```bash
docker logs <container id>
```

参数：

- `-f`：跟随日志输出，类似 `tail -f`。
- `--tail <行数>`：只显示最近的若干行日志。

### exec

在运行的容器中执行命令。

```bash
docker exec -it <container id> <command>
```

参数：

- `-it`：以交互模式运行，通常用于进入容器的终端。
- `<command>`：要在容器中执行的命令，例如 `bash` 或 `sh`。一般写了 `-it` 就不太会写 `<command>`，而是直接进入交互终端。

可以使用 `exit` 命令或者按 `Ctrl + D` 来退出交互终端。

`logs` 和 `exec` 是调试两件套，也算是高频命令。

### compose

用于定义和运行多容器 Docker 应用。

```bash
docker-compose up -d        # 按 docker-compose.yml 文件创建并启动容器
docker-compose down         # 停止并清理容器、网络、卷等
docker-compose logs -f      # 查看多容器应用的日志
```

### system

主要介绍磁盘清理，在 Mac 上尤其重要。

```bash
docker system df          # 查看 Docker 占用多少磁盘
docker system prune       # 清理停止的容器、悬空镜像
docker system prune -a    # 深度清理（未使用的镜像也删）
```

Docker Desktop 的虚拟磁盘只增不减，跑几个月不清能吃掉几十 GB。定期使用 `docker system prune -a` 可以有效释放磁盘空间，但要注意不要误删正在使用的镜像和容器。

### cp

在容器和宿主机之间复制文件。

```bash
docker cp <container>:/app/logs ./logs     # 从容器里捞文件出来
```

同一 `docker compose` 或同一自定义 network 下的容器，可以用容器名互相访问（比如 web 容器连 `postgres:5432` 而不是 `localhost`）。