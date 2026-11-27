# just for TerraMaster TOS

在终端使用 just 运行 justfile 中定义的任务。上游开发者为 Casey Rodarmor and the just contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-just/releases)

在测试目录中创建名为 `justfile` 的文件，写入以下配方。

```makefile
hello name:
    @echo "Hello, {{name}}!"
```

在同一目录运行配方。

```sh
just hello TNAS
```

## 隐私与来源

配方按当前用户权限运行其中定义的命令，可以读写文件、访问环境变量或联网。运行陌生项目的配方前先检查对应的 justfile。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://just.systems) · [对应版本源码](https://github.com/casey/just/tree/1.59.0) · [上游源码](https://github.com/casey/just)
