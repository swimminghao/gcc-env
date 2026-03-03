# vscode使用docker配置gcc编译环境

## 📁 第一步：准备工作区结构

首先，在你的 Mac 上创建一个项目文件夹，并规划好代码和配置文件的存放位置。一个清晰的结构能让后续工作更顺畅[-1](https://juejin.cn/post/7493749701780242486)[-10](https://developer.aliyun.com/article/879440)。

你可以参考下面的目录结构来创建：

text

```
~/my-c-project/           <-- 你的项目根目录
├── .devcontainer/         <-- 存放容器配置的隐藏文件夹
│   ├── devcontainer.json  <-- 核心配置文件
│   └── Dockerfile         <-- (可选) 自定义容器镜像
├── src/                   <-- 存放你的C源码
│   └── hello.c
└── build/                 <-- (可选) 用于存放编译出的可执行文件
```



- **`my-c-project/`**: 这是你的工作区根目录，你将用 VSCode 打开它[-1](https://juejin.cn/post/7493749701780242486)。
- **`.devcontainer/`**: 这个文件夹下的配置文件，会告诉 VSCode 如何构建和运行你的开发容器[-7](https://app4.secure.forcepoint.com/microsoft/vscode-docs/blob/vnext/docs/devcontainers/containers.md)。
- **`src/`**: 把你的 `.c` 源文件都放在这里，保持项目整洁[-10](https://developer.aliyun.com/article/879440)。

## ⚙️ 第二步：编写配置文件

接下来，在 `.devcontainer/` 文件夹中创建两个关键文件。

**1. 创建 `Dockerfile` (可选)**
虽然我们可以直接使用现成的 GCC 镜像，但通过 Dockerfile 可以灵活地添加你需要的工具，比如 `cmake` 或 `gdb`。在 `.devcontainer/` 下创建一个名为 `Dockerfile` 的文件，内容如下[-5](https://www.php.cn/faq/1939931.html)：

dockerfile

```
# 使用官方 GCC 镜像作为基础
FROM gcc:latest

# 安装一些你可能需要的额外工具（比如 cmake）
RUN apt-get update && apt-get install -y \
    cmake \
    gdb \
    && rm -rf /var/lib/apt/lists/*

# 设置容器内的工作目录
WORKDIR /workspace
```



**2. 创建 `devcontainer.json`**
这是Dev Containers扩展的核心配置文件[-5](https://www.php.cn/faq/1939931.html)[-9](https://code.visualstudio.com/docs/devcontainers/containers?itemName=ms-python.python&WT.mc_id=academic-105485-koreyst)。在 `.devcontainer/` 下创建 `devcontainer.json`，内容如下：

json

```
{
  // 指定容器的名称
  "name": "My GCC Dev Container",

  // 方式 A: 如果你创建了上面的 Dockerfile，就用 build 指令
  "build": {
    "dockerfile": "Dockerfile"
  },

  // 方式 B: 如果不想用 Dockerfile，也可以直接指定一个基础镜像
  // "image": "gcc:latest",

  // 自定义容器启动后要安装的 VSCode 扩展
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-vscode.cpptools" // 微软官方的 C/C++ 扩展，提供语法提示、调试等功能
      ]
    }
  },

  // 设置容器内的默认工作目录
  "workspaceFolder": "/workspace",

  // 将本地的项目根目录挂载到容器内的 /workspace 目录
  // ${localWorkspaceFolder} 是 VSCode 的变量，会自动替换为你打开的项目路径[citation:2][citation:7]
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind,consistency=cached",

  // (可选) 指定容器内的用户为 root，避免一些文件权限问题
  "remoteUser": "root"
}
```



> **核心机制**：`workspaceMount` 这一行是关键。它的作用是将你 Mac 上的 `~/my-c-project/` 整个文件夹，挂载到容器内的 `/workspace` 路径下[-2](https://blog.csdn.net/LogicGlow/article/details/154347769)。这意味着你在 Mac 上编辑的任何文件，都会实时同步到容器内部，反之亦然。

## 🚀 第三步：打开并在容器内开发

配置完成后，就可以启动容器环境了。

1. **在 VSCode 中打开项目**：打开 VSCode，点击 `文件` -> `打开文件夹...`，选择你刚创建的 `~/my-c-project` 文件夹。
2. **重新打开 in Container**：VSCode 检测到 `.devcontainer` 文件夹后，通常会弹出一个提示框，询问你是否要“Reopen in Container”。如果没看到，可以按 `F1` 打开命令面板，搜索并选择 **`Dev Containers: Reopen in Container`**[-9](https://code.visualstudio.com/docs/devcontainers/containers?itemName=ms-python.python&WT.mc_id=academic-105485-koreyst)。
3. **等待构建**：VSCode 会根据你的配置开始构建 Docker 镜像，并启动容器。第一次构建可能需要一点时间，请耐心等待。完成后，你会发现 VSCode 窗口左下角显示了“Dev Container: My GCC Dev Container”之类的字样，表示你已经成功进入容器内了。

## 💻 第四步：编译你的 C 程序

现在，你就可以像在本地一样使用容器内的 GCC 来编译代码了。

1. **创建源文件**：在 `src/` 文件夹下创建一个 `hello.c` 文件，内容如下[-1](https://juejin.cn/post/7493749701780242486)：

   c

   ```
   #include <stdio.h>
   
   int main() {
       printf("Hello from Docker Container!\n");
       return 0;
   }
   ```

   

2. **打开终端**：在 VSCode 中按 `ctrl + `` （反引号）打开集成终端。你会发现终端的提示符已经是在容器内部了。

3. **手动编译**：在终端中执行以下命令来编译程序[-1](https://juejin.cn/post/7493749701780242486)：

   bash

   ```
   gcc src/hello.c -o build/hello
   ```

   

4. **运行程序**：编译成功后，运行它：

   bash

   ```
   ./build/hello
   ```

   

   如果一切顺利，终端会输出 `Hello from Docker Container!`。

## ✨ 进阶：配置编译任务

每次都手动输入编译命令比较麻烦。你可以配置 VSCode 的任务（Tasks）来一键编译。

在容器内，按 `F1` 打开命令面板，输入并选择 **`Tasks: Configure Task`** -> **`Create tasks.json file from template`** -> **`Others`**。VSCode 会在项目根目录的 `.vscode` 文件夹下生成一个 `tasks.json` 文件。你可以将其内容替换为[-6](https://worktile.com/kb/ask/573715.html)：

json

```
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "build hello",
            "type": "shell",
            "command": "gcc",
            "args": [
                "-g",
                "src/*.c",
                "-o",
                "build/hello"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": ["$gcc"]
        }
    ]
}
```



配置好后，你就可以通过按 `Ctrl+Shift+B` (Mac: `Cmd+Shift+B`) 来直接运行这个编译任务了[-6](https://worktile.com/kb/ask/573715.html)。

按照以上步骤操作，你就拥有了一个干净、隔离、可随时复制的 GCC 容器化开发环境。你的所有代码都保存在 Mac 本地，但编译和运行都在容器内进行，完美解决了环境不一致的问题。