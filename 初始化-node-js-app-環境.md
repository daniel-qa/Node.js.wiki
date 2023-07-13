https://juejin.cn/s/build%20node%20js%20command%20line%20app

### 1.要构建一个基于Node.js的命令行应用程序，您需要遵循以下步骤：

初始化项目 使用npm或yarn初始化一个新的Node.js项目。打开终端并转到您的项目目录，然后执行以下命令：
```
npm init
```
或
```
yarn init
```
这将创建一个 **package.json** 文件，其中**包含了项目的基本信息和依赖项**。

### 2. 安装命令行工具 使用 npm 或 yarn 安装一个命令行工具，例如 **Commander.js**或 **Yargs**。

这些工具可用于创建命令行应用程序的命令和选项。

您可以使用以下命令安装Commander.js：

```
npm install commander
```
或
```
yarn add commander
```