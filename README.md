# killer

`killer` 是一个本地 macOS 命令行工具，用来查找并结束正在占用外接硬盘的进程，方便后续弹出硬盘。

默认目标路径是：

- `/Volumes/WDBlueSN5000`
- 兼容拼写候选：`/Volumes/WDBuleSN5000`

也可以用 `--path` 或环境变量 `KILLER_VOLUME` 指定其他路径。

## 直接使用

在当前文件夹里运行：

```bash
./killer status
./killer kill
./killer eject
```

从上一级文件夹运行：

```bash
killer/killer status
killer/killer kill
killer/killer eject
```

指定其他硬盘或目录：

```bash
killer/killer status --path /Volumes/MyDisk
killer/killer kill --path /Volumes/MyDisk
```

## 配置成系统命令

如果希望在任意目录都能直接输入 `killer`，需要把命令放到系统 `PATH` 能找到的位置，或者把当前目录加入 `PATH`。

推荐做法是创建一个软链接到 `~/bin`：

```bash
mkdir -p ~/bin
ln -sf /Users/cc/Desktop/inspiration/killer/killer ~/bin/killer
```

确认 `~/bin` 是否已经在 `PATH` 里：

```bash
echo "$PATH" | tr ':' '\n' | grep "$HOME/bin"
```

如果没有输出，把下面这一行加入 `~/.zshrc`：

```bash
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

然后验证：

```bash
which killer
killer status
```

如果 `which killer` 输出类似下面这样，就说明配置成功：

```bash
/Users/cc/bin/killer
```

另一种做法是直接把当前项目目录加入 `PATH`：

```bash
echo 'export PATH="/Users/cc/Desktop/inspiration/killer:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

这样也能直接运行：

```bash
killer status
killer kill
killer eject
```

不过更推荐软链接方式，因为不会把整个项目目录加入系统命令搜索路径。

## 默认硬盘路径

如果你的外接硬盘不是默认路径，可以每次用 `--path`：

```bash
killer status --path /Volumes/MyDisk
killer kill --path /Volumes/MyDisk
```

也可以把默认路径写入环境变量：

```bash
echo 'export KILLER_VOLUME="/Volumes/MyDisk"' >> ~/.zshrc
source ~/.zshrc
```

之后直接运行：

```bash
killer status
killer kill
```

## 安全说明

`killer kill` 会先列出正在占用目标路径的进程，并要求确认后才发送 `SIGTERM`。

常用选项：

```bash
killer kill --dry-run
killer kill --yes
killer kill --yes --force
killer eject --yes
```

- `--dry-run` 只显示将要结束的进程，不会真的发送信号。
- `--yes` 跳过交互确认。
- `--force` 会在 `SIGTERM` 没有释放硬盘时，再发送 `SIGKILL`。

除非已经保存好相关应用里的工作，否则不要轻易使用 `--force`。
