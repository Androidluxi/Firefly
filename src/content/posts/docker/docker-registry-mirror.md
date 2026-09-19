---
title: "Docker 镜像加速下载"
published: 2026-09-19
description: "国内从 Docker Hub 拉取镜像困难？配置 registry mirror 镜像加速器，并用 docker info 验证是否生效。"
image: ""
tags: ["Docker", "镜像加速", "Linux"]
category: Docker专题
slug: docker-registry-mirror
series: "Docker 专题学习笔记"
seriesOrder: 2
draft: false
lang: "zh-CN"
---

国内从 Docker Hub 拉取镜像有时会遇到困难，此时可以配置镜像加速器。

## 推荐配置方案

1. **云服务器用户**：优先使用所在云平台提供的内部加速器（见云服务商文档）
2. **本地开发用户**：优先使用自建 pull-through cache；如果必须依赖社区镜像，请先确认其实时可用性
3. **代理方案**：如有条件，可配置 HTTP 代理直接访问 Docker Hub

## Ubuntu 22.04 及以上

目前主流 Linux 发行版均已使用 [systemd](https://systemd.io/) 进行服务管理，这里介绍如何在使用 systemd 的 Linux 发行版中配置镜像加速器。

请首先执行以下命令，查看是否在 `docker.service` 文件中配置过镜像地址。

```bash
systemctl cat docker | grep '\-\-registry\-mirror'
```

如果该命令有输出，那么请执行 `systemctl cat docker` 查看 `ExecStart=` 出现的位置，修改对应的文件内容去掉 `--registry-mirror` 参数及其值，并按接下来的步骤进行配置。

如果以上命令没有任何输出，那么就可以在 `/etc/docker/daemon.json` 中写入如下内容（如果文件不存在请新建该文件）：

```bash
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://dockerproxy.com",
    "https://docker.nju.edu.cn"
  ]
}
EOF
```

> - **`https://docker.m.daocloud.io`**：道客云加速器，目前广泛使用且稳定。
> - **`https://dockerproxy.com`**：一个社区维护的代理服务。
> - **`https://docker.nju.edu.cn`**：南京大学镜像站，教育网用户可能速度更佳。

```bash
sudo systemctl daemon-reload
sudo systemctl restart docker
```

## 检查加速器是否生效

执行 `docker info`，如果从结果中看到了如下内容，说明配置成功。

```text
Registry Mirrors:
 https://<your-registry-mirror>/
```
