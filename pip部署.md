# pip部署

本页面介绍三种pip部署Qzone2TG的方式.

## 安装依赖

1. linux非桌面环境请确保安装`gnome-keyring`:
  ~~~ shell
  apt install gnome-keyring
  ~~~
2. 安装`nodejs` (若不使用账密登录可跳过此项)
3. 请确保安装了`git`, `python3.9`
4. 确认python版本, 确认安装了`pip`和`setuptools`.


## 虚拟环境

> 注: Qzone2TG的依赖渐趋复杂, 使用虚拟环境可以避免扰乱您的python包环境/避免依赖冲突. 本小节帮助您使用`venv`配置虚拟环境.

~~~ shell
python -m venv ./venv   # setup a venv at current dir
~~~

激活虚拟环境: 
- linux: `source ./venv/bin/activate`
- windows: 在终端中运行`./venv/Scripts/activate.bat`

## 安装Qzone2TG

### 1️⃣克隆仓库到本地

``` shell
# clone本项目
git clone https://github.com/JamzumSum/Qzone2TG.git
cd Qzone2TG

# 安装依赖
pip install .
# 复制示例配置. 也可以参考wiki写配置
cp misc/example.yaml config/config.yaml
```

最后, 将`src`添加到`PYTHONPATH`中. 参见[wiki](./Q&A#PYTHONPATH)

> 更新版本: `git fetch`

---

### 2️⃣pip+git

``` shell
# 安装到site-package
pip install git+https://github.com/JamzumSum/Qzone2TG.git
# 构建工作区
mkdir Qzone2TG && cd Qzone2TG && mkdir config
# 下载配置文件示例, 或者也可以参考wiki自行编写
wget -O ./config/config.yaml \
      https://raw.githubusercontent.com/JamzumSum/Qzone2TG/master/misc/example.yaml
```

> 更新版本: `pip install -U Qzone2TG`

---

### 3️⃣安装源码包或wheel

从[release](../releases)下载构建好的`.tar.gz`或`.whl`文件, `pip install <此文件>`
