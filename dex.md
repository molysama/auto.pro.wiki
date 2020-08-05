将JS转换为dex能在一定程度上保障源码安全，使用此功能时请确保安装的是最新版cli工具

### 配置Java环境
过程略

### 全局安装最新版cli工具（建议使用nrm来加速安装）
```npm i "@auto.pro/cli" -g```

### 使用cli工具转换dex
```auto-cli dex test.js```
转换成功的话，会在对应的js目录下生成class和dex文件。
