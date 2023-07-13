https://juejin.cn/s/build%20node%20js%20command%20line%20app

### 1.要构建一个基于Node.js的命令行应用程序，您需要遵循以下步骤：

初始化项目 使用 npm或 yarn 初始化一个新的 Node.js 项目。

打开终端并转到您的项目目录，然后执行以下命令：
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

### 3.创建命令 使用命令行工具创建您的命令。

这可以通过创建新的.js文件并在其中定义命令来完成。

以下是一个使用Commander.js创建命令的示例代码：

```
#!/usr/bin/env node
const { program } = require('commander');

program
  .version('0.1.0')
  .command('hello')
  .description('Say hello')
  .action(() => {
    console.log('Hello!');
  });

program.parse(process.argv);

```

在此示例中，我们使用Commander.js创建了一个名为“hello”的命令，该命令输出“Hello!”。要运行此命令，请在终端中键入以下命令：

```
node your-app.js hello
```
### 4.添加选项 您可以通过在命令中添加选项来增强您的应用程序。

以下是一个使用Yargs添加选项的示例代码：

```
#!/usr/bin/env node
const yargs = require('yargs/yargs')
const { hideBin } = require('yargs/helpers')

const argv = yargs(hideBin(process.argv))
  .option('name', {
    alias: 'n',
    type: 'string',
    description: 'Your name',
    demandOption: true
  })
  .argv

console.log(`Hello, ${argv.name}!`);
```
在此示例中，我们使用Yargs添加了一个名为“name”的选项，该选项接受字符串类型的值，并且是必需的。要运行此命令，请在终端中键入以下命令：

```
node your-app.js --name John
```

### 5.发布应用程序 发布您的应用程序，以便其他人可以安装和使用它。

您可以将其发布到 npm 或者将其打包为可执行文件并分发。

要将应用程序发布到npm，请首先创建一个 npm 账户，然后使用以下命令将应用程序发布到 npm：
```
npm login
npm publish
```

希望这些步骤可以帮助您构建一个基于Node.js的命令行应用程序
