### 配置vscode路径提示（强烈推荐）  
1. 安装vscode插件`Path Intellisense`，要安装`1.4.2`版本的，新版本有bug
2. vscode左上角的[文件] -> [首选项] -> [设置] -> 输入`Path Intellisense` -> [在setting.json中编辑]
3. 添加一个配置项
```
    "path-intellisense.mappings": {
        "@": "${workspaceRoot}/src",
        "assets": "${workspaceRoot}/assets"
    }
```

### 安装Pro插件
Auto.pro使用者可以直接搜索并安装`Auto.js-Pro-Ext`插件，无需任何配置

### 安装非Pro插件
Auto.js虽然也有对应的`Auto.js`VSCodeExt`插件，但是在扫描大文件列表时延迟很大，推荐安装`Auto.js-VSCodeExt-Fixed`