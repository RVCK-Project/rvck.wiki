## 1 前置条件

在开始之前，您需要具备一台 linux 桌面计算机，并能独立完成内核的编译、更换、制作 initrd、更新 grub 的能力。

## 2 贡献者邮箱配置

因为我们需要登记您的贡献，所以需要您先配置一下邮箱和署名。

### 2.1 安装 git

请打开终端，进行 git 邮箱配置，首先您需要先安装 git。

```
     sudo apt install git # deb系
     sudo dnf install git # rpm系
```

如果您使用了其它发行版，请按照您日常的安装软件的命令安装 git。

### 2.2 基本配置

请使用您的真实姓名和邮箱进行贡献（请勿使用化名或匿名）。

```
     git config --global user.name "YourName"
     git config --global user.email "xxx@xxx.com"
```

