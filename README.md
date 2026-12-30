# openlist-syncthing

把 OpenList 和 Syncthing 打包在同一个 Docker 容器里：OpenList 负责网页访问与文件管理，Syncthing 负责多设备之间的文件同步，一处部署即可随时随地访问自己的文件。

## 镜像

```bash
docker pull ghcr.io/dingyanwu/openlist-syncthing:main
```

基于 `openlistteam/openlist:latest-aio` 与 `syncthing/syncthing:latest` 构建，Workflow 定时检查上游基础镜像更新，有变化时自动重建并推送。

## 端口

| 端口 | 服务 | 用途 |
| --- | --- | --- |
| 5244/tcp | OpenList | Web 界面 |
| 8384/tcp | Syncthing | Web 管理界面 |
| 22000/tcp、22000/udp | Syncthing | 设备间同步 |
| 21027/udp | Syncthing | 局域网设备发现 |

## 数据目录

| 路径 | 用途 |
| --- | --- |
| `/data/openlist` | OpenList 配置与数据 |
| `/data/syncthing` | Syncthing 配置与数据 |

## 使用建议

建议在 OpenList 后台添加一个本地存储，路径指向 Syncthing 中实际配置的同步目录。

这样双方共享同一个目录，形成双向同步：Syncthing 同步过来的文件可以直接在 OpenList 网页中浏览、下载和管理；在 OpenList 网页中上传、修改或删除的文件，也会通过 Syncthing 自动同步到各个设备。

## 使用示例

```bash
docker run -d --name openlist-syncthing \
  --restart unless-stopped \
  -p 5244:5244 \
  -p 8384:8384 \
  -p 22000:22000/tcp -p 22000:22000/udp -p 21027:21027/udp \
  -v /path/to/openlist:/data/openlist \
  -v /path/to/syncthing:/data/syncthing \
  -v /path/to/sync:/syncthing \
  ghcr.io/dingyanwu/openlist-syncthing:main
```

启动后访问 `http://<主机IP>:5244` 使用 OpenList，访问 `http://<主机IP>:8384` 配置 Syncthing。

OpenList 默认管理员账号为 `admin`，初始密码会在首次启动时打印到容器日志中，执行以下命令查看：

```bash
docker logs openlist-syncthing
```