# PHP+Apache+Xdebug

本项目是一个基于 Docker 的 PHP 开发环境，集成了 Apache 和 Xdebug，方便本地开发和调试。

**english**

This project is a Docker-based PHP development environment, integrated with Apache and Xdebug, making local development and debugging easier.

## 使用

启动
```bash
# 后台启动
docker-compose up -d

# 前台启动，方便看日志
docker-compose up
```
停止

```bash
docker-compose down
```

- `www`目录为web站点跟目录
- `apache-config.conf`文件为额外apache站点配置，如伪静态配置之类的。

在php代码中打上断点

![breakpoint](assets/readme/image.png)

启动vscode调试监听

![vscode debug](assets/readme/image-1.png)

浏览器访问 http://localhost:8082 就会触发断点

![断点](assets/readme/image-2.png)


## 安装 php 扩展

进入容器内执行`install-php-extensions`脚本，比如安装`gd`,默认的容器名为 `php-xdebug-php-xdebug-1`

```bash
docker exec -it php-xdebug-php-xdebug-1 install-php-extensions gd
```