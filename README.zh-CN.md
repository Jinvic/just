<div align=right>目录↗️</div>

<h1 align=center><code>just</code></h1>

<div align=center>
  <a href=https://crates.io/crates/just>
    <img src=https://img.shields.io/crates/v/just.svg alt="crates.io version">
  </a>
  <a href=https://github.com/casey/just/actions/workflows/ci.yaml>
    <img src=https://github.com/casey/just/actions/workflows/ci.yaml/badge.svg alt="build status">
  </a>
  <a href=https://github.com/casey/just/releases>
    <img src=https://img.shields.io/github/downloads/casey/just/total.svg alt=downloads>
  </a>
  <a href=https://discord.gg/ezYScXR>
    <img src=https://img.shields.io/discord/695580069837406228?logo=discord alt="chat on discord">
  </a>
  <a href=mailto:casey@rodarmor.com?subject=Thanks%20for%20Just!>
    <img src=https://img.shields.io/badge/Say%20Thanks-!-1EAEDB.svg alt="say thanks">
  </a>
</div>
<br>

`just` 是一种保存并运行项目特有命令的便捷方式。

本 readme 也可以以[书籍](https://just.systems/man/en/)的形式提供。书籍对应最近的发布版本，而 [GitHub 上的 readme](https://github.com/casey/just/blob/master/README.md) 对应最新的 master 分支。

(中文文档在[这里](https://github.com/casey/just/blob/master/README.中文.md), 快看过来!)

这些命令在此也称为配方，存储在一个名为 `justfile` 的文件中，其语法受 `make` 启发：

![screenshot](https://raw.githubusercontent.com/casey/just/master/etc/screenshot.png)

然后你就可以用 `just RECIPE` 运行它们：

```console
$ just test-all
cc *.c -o main
./test --all
Yay, all your tests passed!
```

`just` 有很多实用的特性，而且相比 `make` 有很多改进：

- `just` 是命令运行器，而不是构建系统，所以它避免了许多 [`make` 的复杂性和特异性](#just-避开了-make-的哪些怪癖)。不需要 `.PHONY` 配方!

- 支持 Linux、macOS、Windows 以及其他主流 unix 系统，无需额外依赖。（不过，如果你的系统没有 `sh`，你需要 [选择一个不同的 shell](#shell)。）

- 错误具体且富有参考价值，语法错误会连同产生它们的源码上下文一起报告。

- 配方可以接受[命令行参数](#配方参数)，包括 [标志和选项](#配方标志与选项)。

- `just` 拥有丰富的[表达式语言](#表达式)和许多内置函数。

- 错误会尽可能被静态地解决。未知的配方和循环依赖会在任何东西运行之前被报告。

- `just` 可以[加载 `.env` 文件](#dotenv)，便于填充环境变量。

- 配方可以在[命令行中列出](#列出可用的配方)。

- 命令行补全脚本 [支持大多数主流 shell](#shell-补全脚本)。

- 配方可以用 [任意语言](#shebang-配方)编写，比如 Python 或 Node.js。

- `just` 可以在任意子目录中调用，而不只是包含 `justfile` 的那个目录。

- `justfiles` 可以通过[模块](#模块)和[导入](#导入) 组织成多个文件。

- 还有[更多内容](https://just.systems/man/en/)！

如果你在使用 `just` 时需要帮助，欢迎随时提 issue 或者在 [Discord](https://discord.gg/ezYScXR) 上找我。功能请求和 bug 报告永远欢迎！

安装
------------

`just` 可以用你喜欢的[包管理器](#安装包)安装，也可以下载[预制二进制文件](#预制二进制文件)，或者用 `cargo install just` 从源码构建。

### 预备知识

`just` 应该能在任何有像样的 `sh` 的系统上运行，包括 Linux、macOS 和各 BSD 系统。

#### Windows

在 Windows 上，`just` 可以配合 [Git for Windows](https://git-scm.com) 提供的 `sh`、 [GitHub Desktop](https://desktop.github.com) 或 [Cygwin](http://www.cygwin.com) 使用。安装完成后，`sh` 必须能在你想要调用 `just` 的那个 shell 的 `PATH` 中找到。

如果你不想安装 `sh`，可以用 `shell` 设置来使用任意你想要的 shell。

比如 PowerShell：

```just
# 使用 PowerShell 替代 sh:
set shell := ["powershell.exe", "-c"]

hello:
  Write-Host "Hello, world!"
```

…或者 `cmd.exe`：

```just
# 使用 cmd.exe 替代 sh:
set shell := ["cmd.exe", "/c"]

list:
  dir
```

你也可以用命令行参数设置 shell。例如，要使用 PowerShell，可以用 `--shell powershell.exe --shell-arg -c` 启动 `just`。

（Windows 7 SP1 和 Windows Server 2008 R2 SP1 及更高版本默认安装了 PowerShell，而 `cmd.exe` 相当难用，所以推荐大多数 Windows 用户使用 PowerShell。）

### 安装包

#### 跨平台

<table>
  <thead>
    <tr>
      <th>包管理器</th>
      <th>安装包</th>
      <th>命令</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=https://github.com/alexellis/arkade>arkade</a></td>
      <td>just</td>
      <td><code>arkade get just</code></td>
    </tr>
    <tr>
      <td><a href=https://asdf-vm.com>asdf</a></td>
      <td><a href=https://github.com/olofvndrhr/asdf-just>just</a></td>
      <td>
        <code>asdf plugin add just</code><br>
        <code>asdf install just &lt;version&gt;</code>
      </td>
    </tr>
    <tr>
      <td><a href=https://www.rust-lang.org>Cargo</a></td>
      <td><a href=https://crates.io/crates/just>just</a></td>
      <td><code>cargo install just</code></td>
    </tr>
    <tr>
      <td><a href=https://github.com/cargo-bins/cargo-binstall>Cargo Binstall</a></td>
      <td><a href=https://crates.io/crates/just>just</a></td>
      <td><code>cargo binstall just</code></td>
    </tr>
    <tr>
      <td><a href=https://docs.conda.io/projects/conda/en/latest/index.html>Conda</a></td>
      <td><a href=https://anaconda.org/conda-forge/just>just</a></td>
      <td><code>conda install -c conda-forge just</code></td>
    </tr>
    <tr>
      <td><a href=https://brew.sh>Homebrew</a></td>
      <td><a href=https://formulae.brew.sh/formula/just>just</a></td>
      <td><code>brew install just</code></td>
    </tr>
    <tr>
      <td><a href=https://nixos.org/nix/>Nix</a></td>
      <td><a href=https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/ju/just/package.nix>just</a></td>
      <td><code>nix-env -iA nixpkgs.just</code></td>
    </tr>
    <tr>
      <td><a href=https://www.npmjs.com/>npm</a></td>
      <td><a href=https://www.npmjs.com/package/rust-just>rust-just</a></td>
      <td><code>npm install -g rust-just</code></td>
    </tr>
    <tr>
      <td><a href=https://pipx.pypa.io/stable/>pipx</a></td>
      <td><a href=https://pypi.org/project/rust-just/>rust-just</a></td>
      <td><code>pipx install rust-just</code></td>
    </tr>
    <tr>
      <td><a href=https://snapcraft.io>Snap</a></td>
      <td><a href=https://snapcraft.io/just>just</a></td>
      <td><code>snap install --edge --classic just</code></td>
    </tr>
    <tr>
      <td><a href=https://spack.io/>Spack</a></td>
      <td><a href=https://packages.spack.io/package.html?name=just>just</a></td>
      <td><code>spack install just</code></td>
    </tr>
    <tr>
      <td><a href=https://docs.astral.sh/uv/>uv</a></td>
      <td><a href=https://pypi.org/project/rust-just/>rust-just</a></td>
      <td><code>uv tool install rust-just</code></td>
    </tr>
  </tbody>
</table>

#### BSD

<table>
  <thead>
    <tr>
      <th>操作系统</th>
      <th>包管理器</th>
      <th>安装包</th>
      <th>命令</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=https://www.freebsd.org>FreeBSD</a></td>
      <td><a href=https://www.freebsd.org/doc/handbook/pkgng-intro.html>pkg</a></td>
      <td><a href=https://www.freshports.org/deskutils/just/>just</a></td>
      <td><code>pkg install just</code></td>
    </tr>
    <tr>
      <td><a href=https://www.openbsd.org>OpenBSD</a></td>
      <td><a href=https://www.openbsd.org/faq/faq15.html>pkg_*</a></td>
      <td><a href=https://cvsweb.openbsd.org/cgi-bin/cvsweb/ports/sysutils/just>just</a></td>
      <td><code>pkg_add just</code></td>
    </tr>
  </tbody>
</table>

#### Linux

<table>
  <thead>
    <tr>
      <th>操作系统</th>
      <th>包管理器</th>
      <th>安装包</th>
      <th>命令</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=https://alpinelinux.org>Alpine</a></td>
      <td><a href=https://wiki.alpinelinux.org/wiki/Alpine_Linux_package_management>apk-tools</a></td>
      <td><a href=https://pkgs.alpinelinux.org/package/edge/community/x86_64/just>just</a></td>
      <td><code>apk add just</code></td>
    </tr>
    <tr>
      <td><a href=https://www.archlinux.org>Arch</a></td>
      <td><a href=https://wiki.archlinux.org/title/Pacman>pacman</a></td>
      <td><a href=https://archlinux.org/packages/extra/x86_64/just/>just</a></td>
      <td><code>pacman -S just</code></td>
    </tr>
    <tr>
      <td>
        <a href=https://debian.org>Debian 13</a> 和
        <a href=https://ubuntu.com>Ubuntu 24.04</a> 的衍生版</td>
      <td><a href=https://en.wikipedia.org/wiki/APT_(software)>apt</a></td>
      <td><a href=https://packages.debian.org/trixie/just>just</a></td>
      <td><code>apt install just</code></td>
    </tr>
    <tr>
      <td><a href=https://getfedora.org>Fedora</a></td>
      <td><a href=https://dnf.readthedocs.io/en/latest/>DNF</a></td>
      <td><a href=https://src.fedoraproject.org/rpms/rust-just>just</a></td>
      <td><code>dnf install just</code></td>
    </tr>
    <tr>
      <td><a href=https://www.gentoo.org>Gentoo</a></td>
      <td><a href=https://wiki.gentoo.org/wiki/Portage>Portage</a></td>
      <td><a href=https://packages.gentoo.org/packages/dev-build/just>dev-build/just</a></td>
      <td>
        <code>emerge -av dev-build/just</code>
      </td>
    </tr>
    <tr>
      <td><a href=https://nixos.org/nixos/>NixOS</a></td>
      <td><a href=https://nixos.org/nix/>Nix</a></td>
      <td><a href=https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/ju/just/package.nix>just</a></td>
      <td><code>nix-env -iA nixos.just</code></td>
    </tr>
    <tr>
      <td><a href=https://opensuse.org>openSUSE</a></td>
      <td><a href=https://en.opensuse.org/Portal:Zypper>Zypper</a></td>
      <td><a href=https://build.opensuse.org/package/show/Base:System/just>just</a></td>
      <td><code>zypper in just</code></td>
    </tr>
    <tr>
      <td><a href=https://getsol.us>Solus</a></td>
      <td><a href=https://getsol.us/articles/package-management/basics/en>eopkg</a></td>
      <td><a href=https://dev.getsol.us/source/just/>just</a></td>
      <td><code>eopkg install just</code></td>
    </tr>
    <tr>
      <td><a href=https://voidlinux.org>Void</a></td>
      <td><a href=https://wiki.voidlinux.org/XBPS>XBPS</a></td>
      <td><a href=https://github.com/void-linux/void-packages/blob/master/srcpkgs/just/template>just</a></td>
      <td><code>xbps-install -S just</code></td>
    </tr>
  </tbody>
</table>

#### Windows

<table>
  <thead>
    <tr>
      <th>包管理器</th>
      <th>安装包</th>
      <th>命令</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=https://chocolatey.org>Chocolatey</a></td>
      <td><a href=https://github.com/michidk/just-choco>just</a></td>
      <td><code>choco install just</code></td>
    </tr>
    <tr>
      <td><a href=https://scoop.sh>Scoop</a></td>
      <td><a href=https://github.com/ScoopInstaller/Main/blob/master/bucket/just.json>just</a></td>
      <td><code>scoop install just</code></td>
    </tr>
    <tr>
      <td><a href=https://learn.microsoft.com/en-us/windows/package-manager/>Windows Package Manager</a></td>
      <td><a href=https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/Casey/Just>Casey/Just</a></td>
      <td><code>winget install --id Casey.Just --exact</code></td>
    </tr>
  </tbody>
</table>

#### macOS

<table>
  <thead>
    <tr>
      <th>包管理器</th>
      <th>安装包</th>
      <th>命令</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href=https://www.macports.org>MacPorts</a></td>
      <td><a href=https://ports.macports.org/port/just/summary>just</a></td>
      <td><code>port install just</code></td>
    </tr>
  </tbody>
</table>

![just 安装包版本一览](https://repology.org/badge/vertical-allrepos/just.svg)

### 预制二进制文件

Linux、macOS 和 Windows 的预制二进制文件可以在 [版本发布页面](https://github.com/casey/just/releases)找到。

你可以在 Linux、macOS 或 Windows 上使用下面的命令下载最新版本，只需把 `DEST` 替换成你想放置 `just` 的目录：

```console
curl --proto '=https' --tlsv1.2 -sSf https://just.systems/install.sh | bash -s -- --to DEST
```

例如，要把 `just` 安装到 `~/bin`：

```console
# 创建 ~/bin
mkdir -p ~/bin

# 下载并解压 just 到 ~/bin/just
curl --proto '=https' --tlsv1.2 -sSf https://just.systems/install.sh | bash -s -- --to ~/bin

# 在 shell 搜索可执行文件的路径中添加 `~/bin`
# 这一行应该添加到你的 shell 初始化文件中，
# 例如 `~/.bashrc` 或 `~/.zshrc`
export PATH="$PATH:$HOME/bin"

# 现在 just 应该就可以执行了
just --help
```

注意 `install.sh` 在 GitHub Actions 上，或者其他许多机器共享同一 IP 地址的环境中可能会失败。`install.sh` 会调用 GitHub API 来确定要安装的 `just` 的最新版本，而这些 API 调用是按 IP 限流的。为了让 `install.sh` 在这种情况下更可靠，可以用 `--tag` 指定要安装的版本标签。

避免限流的另一种方法是把一个 GitHub 认证令牌以名为 `GITHUB_TOKEN` 的环境变量传给 `install.sh`，让它能够对自己的请求进行认证。

[版本发布](https://github.com/casey/just/releases)中包含一个 `SHA256SUM` 文件，可用于校验预制二进制文件归档的完整性。

要校验一个版本，请下载预制二进制文件归档以及 `SHA256SUM` 文件，然后运行：

```sh
shasum --algorithm 256 --ignore-missing --check SHA256SUMS
```

### GitHub Actions

`just` 有几种方式可以在 GitHub Actions 上安装。

在 macOS 上可以使用 GitHub Actions runner 预装的包管理器执行 `brew install just`，在 Windows 上执行 `choco install just`。

使用 [extractions/setup-just](https://github.com/extractions/setup-just)：

```yaml
- uses: extractions/setup-just@v3
  with:
    just-version: 1.5.0  # 可选的 semver 版本号说明，缺省则使用最新版本
```

或者使用 [taiki-e/install-action](https://github.com/taiki-e/install-action)：

```yaml
- uses: taiki-e/install-action@just
```

### Docker

`just` 以 Docker 镜像的形式发布在 [GitHub 容器注册表](https://ghcr.io/casey/just)。

要把 `just` 复制进一个 Docker 镜像，把下面这行加入你的 `Dockerfile`：

```dockerfile
COPY --from=ghcr.io/casey/just:latest /just /usr/local/bin/
```

复制之后，`just` 也可以作为 docker build 的一部分使用：

```dockerfile
RUN just
```

### 发布 RSS 订阅

`just` 版本发布的 [RSS 源](https://en.wikipedia.org/wiki/RSS) 可以在[这里](https://github.com/casey/just/releases.atom)获取。

### Node.js 安装

[just-install](https://npmjs.com/package/just-install) 可以用来自动化 Node.js 应用中 `just` 的安装。

`just` 是 npm scripts 之外一个很棒、更稳健的替代方案。如果你希望在 Node.js 应用的依赖中包含 `just`，`just-install` 会在 `npm install` 命令中安装一个本地的、与平台匹配的二进制文件。这样开发者就不必再按上面提到的某种方式各自单独安装 `just`。安装完成后， `just` 命令就能在 npm scripts 中或配合 npx 使用。对于希望让项目的安装过程尽可能简单的团队来说非常合适。

更多信息请见 [just-install 的 README 文件](https://github.com/brombal/just-install#readme)。

### Nix Flake

`just` 仓库包含一个 [`flake.nix`](https://github.com/casey/just/tree/master/flake.nix)，它定义了一个 [nix flake](https://nix.dev/concepts/flakes.html)，让你可以把 `just` 作为另一个 flake 的输入：

```nix
{
  inputs = {
    just.url = "github:casey/just";
  }

  outputs = {self, nixpkgs, just}: {
  }
}
```

向后兼容
--------

随着 1.0 版本的发布，`just` 明确承诺保持向后兼容与稳定性。

未来的版本不会引入会让现有 `justfile`s 停止工作的向后不兼容改动，也不会破坏命令行界面中原本正常工作的调用。

不过，这并不排除修复彻底 bug 的可能，即使这样做可能破坏依赖其原有行为的 `justfiles`。

永远不会有 `just` 2.0。任何理想的向后不兼容改动都将按每个 `justfile` 逐个选择启用，因此用户可以从容迁移。

尚未准备好稳定的特性会被标记为不稳定，并且可能随时被更改或移除。默认情况下，使用不稳定特性会产生一个错误，可以传入 `--unstable` 标志、 `set unstable`，或者把环境变量 `JUST_UNSTABLE` 设置为除 `false`、`0` 或空字符串以外的任意值来抑制该错误。

### 要求最低 Just 版本

如果你使用了 `just` 中需要特定版本才支持的特性，可以使用 `minimum-version`<sup>1.55.0</sup> 设置，让使用较旧版本的 `just` 变成一个错误：

```justfile
set minimum-version := '1.55.0'
```

如果 `just` 遇到的最低版本要求高于它自身的版本，它会打印一条包含所需版本的错误信息，这总归比它原本会产生的那条让人摸不着头脑的错误信息要好。

`minimum-version` 设置应当放在 `justfile` 的最顶部，位于任何使用它所守护的新特性之前。

任何以向前不兼容的方式改变词法分析器的特性，仍会给出无用的错误信息，因为最低版本检查是在解析器中实现的，而解析器运行在词法分析器之后。

编辑器支持
----------

`justfile` 的语法与 `make` 相当接近，你可能会想让编辑器对 `just` 使用 `make` 的语法高亮。

### Vim 和 Neovim

得益于 [pbnj](https://github.com/pbnj)，Vim 9.1.1042 及更高版本、 Neovim 0.11 及更高版本开箱即支持 Justfile 语法高亮。

#### `vim-just`

[vim-just](https://github.com/NoahTheDuke/vim-just) 插件为 `justfile` 提供语法高亮。

用你喜欢的包管理器安装它，比如 [Plug](https://github.com/junegunn/vim-plug)：

```vim
call plug#begin()

Plug 'NoahTheDuke/vim-just'

call plug#end()
```

或者使用 Vim 内置的包支持：

```console
mkdir -p ~/.vim/pack/vendor/start
cd ~/.vim/pack/vendor/start
git clone https://github.com/NoahTheDuke/vim-just.git
```

#### `tree-sitter-just`

[tree-sitter-just](https://github.com/IndianBoy42/tree-sitter-just) 是 Neovim 的一个 [Nvim Treesitter](https://github.com/nvim-treesitter/nvim-treesitter) 插件。

### Emacs

[just-mode](https://github.com/leon-barrett/just-mode.el) 为 `justfile` 提供语法高亮和自动缩进。它在 [MELPA](https://melpa.org/) 上的名字是 [just-mode](https://melpa.org/#/just-mode)。

[justl](https://github.com/psibi/justl.el) 提供了执行和列出配方的命令。

你可以把下面的内容添加到某个具体的 `justfile` 中，以便按文件启用 `make` 模式：

```text
# Local Variables:
# mode: makefile
# End:
```

### Visual Studio Code

有一个 VS Code 扩展[可在此获取](https://github.com/nefrob/vscode-just)。

无人维护的 VS Code 扩展包括 [skellock/vscode-just](https://github.com/skellock/vscode-just) 和 [sclu1034/vscode-just](https://github.com/sclu1034/vscode-just)。

### JetBrains IDE

由 [linux_china](https://github.com/linux-china) 编写的 JetBrains IDE 插件 [可在此获取](https://plugins.jetbrains.com/plugin/18658-just)。

### Kakoune

得益于 TeddyDD，Kakoune 开箱即支持 `justfile` 语法高亮。

### Helix

[Helix](https://helix-editor.com/) 从 23.05 版本起开箱即支持 `justfile` 语法高亮。

### Sublime Text

[nk9](https://github.com/nk9) 编写、带有 `just` 语法和若干其他工具的 [Just package](https://github.com/nk9/just_sublime) 可在 [PackageControl](https://packagecontrol.io/packages/Just) 上获取。

### Micro

得益于 [tomodachi94](https://github.com/tomodachi94)， [Micro](https://micro-editor.github.io/) 开箱即支持 Justfile 语法高亮。

### Zed

[jackTabsCode](https://github.com/jackTabsCode) 编写的 [zed-just](https://github.com/jackTabsCode/zed-just/) 扩展可在 [Zed 扩展页面](https://zed.dev/extensions?query=just) 上获取。

### 其他编辑器

欢迎把你所选编辑器中启用语法高亮所需的命令发给我，这样我就可以把它们收录到这里。

### 语言服务器协议

[just-lsp](https://github.com/terror/just-lsp) 提供了一个 [语言服务器协议](https://en.wikipedia.org/wiki/Language_Server_Protocol) 实现，支持转到定义、内联诊断和代码补全等特性。

### 模型上下文协议

[just-mcp](https://github.com/promptexecution/just-mcp) 提供了一个 [模型上下文协议](https://en.wikipedia.org/wiki/Model_Context_Protocol) 适配器，让大语言模型能够查询 `justfiles` 的内容并运行配方。

快速开始
---------

关于如何在你的电脑上安装 `just`，请参阅安装一节。试着运行 `just --version`，确认它已经正确安装。

想快速了解语法，可以看看 [这份速查表](https://cheatography.com/linux-china/cheat-sheets/justfile/)。

`just` 安装好并能正常运行之后，请在项目根目录创建一个名为 `justfile` 的文件，内容如下：

```just
recipe-name:
  echo 'This is a recipe!'

# 这是一条注释
another-recipe:
  @echo 'This is another recipe.'
```

当你调用 `just` 时，它会在当前目录及其上级目录中查找名为 `justfile` 的文件，因此你可以在项目的任何子目录中调用它。

查找 `justfile` 时不区分大小写，所以 `Justfile`、`JUSTFILE` 或 `JuStFiLe` 等任何大小写形式都可以。`just` 也会查找名为 `.justfile` 的文件，以防你想把 `justfile` 藏起来。

默认情况下，不带参数运行 `just` 会运行 `justfile` 中的第一个配方：

```console
$ just
echo 'This is a recipe!'
This is a recipe!
```

一个或多个参数指定要运行的配方：

```console
$ just another-recipe
This is another recipe.
```

`just` 会在运行每条命令之前把它打印到标准错误，这正是 `echo 'This is a recipe!'` 会被打印出来的原因。以 `@` 开头的行不会打印，所以 `echo 'This is another recipe.'` 没有被打印出来。

如果某条命令失败，配方就会停止运行。这里只有 `cargo test` 成功之后才会运行 `cargo publish`：

```just
publish:
  cargo test
  # 测试通过了，该发布啦！
  cargo publish
```

配方可以依赖其他配方。这里 `test` 配方依赖 `build` 配方，所以 `build` 会在 `test` 之前运行：

```just
build:
  cc main.c foo.c bar.c -o main

test: build
  ./test

sloc:
  @echo "`wc -l *.c` lines of code"
```

```console
$ just test
cc main.c foo.c bar.c -o main
./test
testing… all tests passed!
```

没有依赖的配方会按照命令行上给出的顺序运行：

```console
$ just build sloc
cc main.c foo.c bar.c -o main
1337 lines of code
```

依赖总会先运行，即使它们被写在一个依赖它们的配方之后：

```console
$ just test build
cc main.c foo.c bar.c -o main
./test
testing… all tests passed!
```

配方也可以依赖子模块中的配方：

```justfile
mod foo

baz: foo::bar
```

示例
--------

各种 `justfile`s 的示例可以在
[示例目录](https://github.com/casey/just/tree/master/examples) 和
[GitHub](https://github.com/search?q=path%3A**%2Fjustfile&type=code) 上找到。

配方
-------

### 默认配方

不带配方调用 `just` 时，它会运行带有 `[default]` 属性的配方；或者，在没有任何配方带有 `[default]` 属性时，运行 `justfile` 中的第一个配方。

这个配方可能是项目中运行频率最高的命令，比如运行测试：

```just
test:
  cargo test
```

你也可以用依赖来默认运行多个配方：

```just
default: lint build test

build:
  echo Building…

test:
  echo Testing…

lint:
  echo Linting…
```

如果没有任何配方适合作为默认配方，可以改用 `default-list`<sup>1.52.0</sup> 列出可用的配方：

```just
set default-list := true
```

### 配方参数

配方可以有参数。例如配方 `build` 有一个名为 `target` 的参数：

```just
build target:
  @echo 'Building {{target}}…'
  cd {{target}} && make
```

要在命令行上传递参数，把它们放在配方名之后：

```console
$ just build my-awesome-project
Building my-awesome-project…
cd my-awesome-project && make
```

要向依赖传递参数，把依赖和参数一起写在括号里：

```just
default: (build "main")

build target:
  @echo 'Building {{target}}…'
  cd {{target}} && make
```

变量也可以作为参数传给依赖：

```just
target := "main"

_build version:
  @echo 'Building {{version}}…'
  cd {{version}} && make

build: (_build target)
```

命令的参数也可以传给依赖，方法是把依赖和参数一起写在括号里：

```just
build target:
  @echo "Building {{target}}…"

push target: (build target)
  @echo 'Pushing {{target}}…'
```

参数可以有默认值：

```just
default := 'all'

test target tests=default:
  @echo 'Testing {{target}}:{{tests}}…'
  ./test --tests {{tests}} {{target}}
```

有默认值的参数可以省略：

```console
$ just test server
Testing server:all…
./test --tests all server
```

也可以指定：

```console
$ just test server unit
Testing server:unit…
./test --tests unit server
```

默认值可以是任意表达式，但包含 `+`、`&&`、`||` 或 `/` 运算符的表达式必须加括号：

```just
arch := "wasm"

test triple=(arch + "-unknown-unknown") input=(arch / "input.dat"):
  ./test {{triple}}
```

配方的最后一个参数可以是可变参数，在参数名前加 `+` 或 `*` 表示：

```just
backup +FILES:
  scp {{FILES}} me@server.com:
```

以 `+` 开头的可变参数接受_一个或多个_参数，并展开为用空格分隔的参数字符串：

```console
$ just backup FAQ.md GRAMMAR.md
scp FAQ.md GRAMMAR.md me@server.com:
FAQ.md                  100% 1831     1.8KB/s   00:00
GRAMMAR.md              100% 1666     1.6KB/s   00:00
```

以 `*` 开头的可变参数接受_零个或多个_参数，并展开为用空格分隔的参数字符串；如果没有任何参数，则展开为空字符串：

```just
commit MESSAGE *FLAGS:
  git commit {{FLAGS}} -m "{{MESSAGE}}"
```

可变参数可以赋默认值。命令行传入的参数会覆盖这些默认值：

```just
test +FLAGS='-q':
  cargo test {{FLAGS}}
```

可变参数接受的参数个数可以用 `[arg(ARG, min=MIN)]` 和 `[arg(ARG, max=MAX)]` 属性<sup>1.56.0</sup>限制，这需要启用 lists：

```just
set unstable
set lists

[arg('FILES', min='2', max='4')]
backup +FILES:
  scp {{FILES}} me@server.com:
```

`min` 和 `max` 同样适用于默认值。

如果 `{{…}}` 替换中含有空格，可能需要加引号。例如有如下配方：

```just
search QUERY:
  lynx https://www.google.com/?q={{QUERY}}
```

然后输入：

```console
just search "cat toupee"
```

`just` 会运行命令 `lynx https://www.google.com/?q=cat toupee`，而 `sh` 会把它解析为 `lynx`、`https://www.google.com/?q=cat` 和 `toupee`，而不是你想要的 `lynx` 和 `https://www.google.com/?q=cat toupee`。

加上引号即可解决这个问题：

```just
search QUERY:
  lynx 'https://www.google.com/?q={{QUERY}}'
```

以 `$` 开头的参数会被导出为环境变量：

```just
foo $bar:
  echo $bar
```

可以用 `[arg("name", pattern=PATTERN)]` 属性<sup>1.45.0</sup>把参数限制为匹配某个正则表达式模式：

```just
[arg('n', pattern='\d+')]
double n:
  echo $(({{n}} * 2))
```

`pattern` 的值可以是常量表达式<sup>1.55.0</sup>。

模式会自动加上开头的 `^` 和结尾的 `$`，因此它必须匹配整个参数值。

可以用 `|` 运算符把模式限制为若干候选之一：

```just
[arg('flag', pattern='--help|--version')]
info flag:
  just {{flag}}
```

正则表达式由 [Rust `regex` crate](https://docs.rs/regex/latest/regex/) 提供。用法示例请见 [语法文档](https://docs.rs/regex/latest/regex/#syntax)。

可以用 `--usage` 子命令<sup>1.46.0</sup>打印配方的用法信息：

```console
$ just --usage foo
Usage: just foo [OPTIONS] bar

Arguments:
  bar
```

可以用 `[arg(ARG, help=HELP)]` 属性为参数添加帮助文本：

```just
[arg("bar", help="hello")]
foo bar:
```

`help` 的值可以是常量表达式<sup>1.55.0</sup>。

```console
$ just --usage foo
Usage: just foo bar

Arguments:
  bar hello
```

#### 配方标志与选项

配方参数默认是位置参数。

在这个 `justfile` 中：

```just
@foo bar:
  echo bar={{bar}}
```

参数 `bar` 是位置参数：

```console
$ just foo hello
bar=hello
```

可以用 `[arg(ARG, long=OPTION)]`<sup>1.46.0</sup> 属性把参数变成长选项。

在这个 `justfile` 中：

```just
[arg("bar", long="bar")]
foo bar:
```

参数 `bar` 通过 `--bar` 选项传入：

```console
$ just foo --bar hello
bar=hello
```

选项也可以用 `--name=value` 语法传入：

```console
$ just foo --bar=hello
bar=hello
```

`long` 的值可以省略，此时选项默认使用参数的名字。在下面的 justfile 中，`bar` 可以用 `--bar` 传入：

```just
[arg("bar", long)]
foo bar:
```

可以用 `[arg(ARG, short=OPTION)]`<sup>1.46.0</sup> 属性把参数变成短选项。

在这个 `justfile` 中：

```just
[arg("bar", short="b")]
foo bar:
```

参数 `bar` 通过 `-b` 选项传入：

```console
$ just foo -b hello
bar=hello
```

`short` 的值可以省略，此时选项默认使用参数名的第一个字符。在下面的 justfile 中，`bar` 可以用 `-b` 传入：

```just
[arg("bar", short)]
foo bar:
```

如果一个参数同时有长选项和短选项，用其中任意一个传入都可以。

多个短选项可以合并<sup>1.55.0</sup>，例如 `-abc` 等价于 `-a -b -c`。带值的短选项必须放在最后，例如 `-abcd VALUE`。

可变参数 `*` 和 `+` 也可以是选项，此时该选项可以重复出现，每次出现贡献一个值：

```just
[arg('file', long)]
backup +file:
  scp {{file}} me@server.com:
```

```console
$ just backup --file FAQ.md --file GRAMMAR.md
scp FAQ.md GRAMMAR.md me@server.com:
```

和位置可变参数一样，`+` 选项必须至少传一次，而 `*` 选项可以省略。

`[arg(ARG, value=VALUE, …)]`<sup>1.46.0</sup> 属性可与 `long` 或 `short` 一起使用，把参数变成不取值的标志。 `VALUE` 可以是表达式<sup>1.54.0</sup>。

在这个 `justfile` 中：

```just
[arg("bar", long="bar", value="hello")]
foo bar:
```

参数 `bar` 通过 `--bar` 选项传入，但它不取值，而是取 `[arg]` 属性中给出的值：

```console
$ just foo --bar
bar=hello
```

这对于在危险命令上无条件要求 `--force` 之类的标志很有用。

如果参数有默认值，那么该标志是可选的：

```just
[arg("bar", long="bar", value="hello")]
foo bar="goodbye":
```

调用时没有传入，就会使用默认值：

```console
$ just foo
bar=goodbye
```

如果给没有定义该选项的配方传入 `--help` 或 `-h`，就会打印该配方的帮助文本并停止执行<sup>1.60.0</sup>。

### 避免参数被拆分

给定这个 `justfile`：

```just
foo argument:
  touch {{argument}}
```

下面的命令会创建两个文件：`some` 和 `argument.txt`：

```console
just foo "some argument.txt"
```

用户的 shell 会把 `"some argument.txt"` 解析为单个参数，但当 `just` 把 `touch {{argument}}` 替换成 `touch some argument.txt` 时，引号不会被保留，于是 `touch` 会收到两个参数。

有几种方法可以避免这种情况：加引号、使用位置参数，以及导出参数。

#### 加引号

可以在 `{{argument}}` 插值外面加上引号：

```just
foo argument:
  touch '{{argument}}'
```

这样能保留 `just` 在运行前发现变量名拼写错误的能力，例如你本想写 `{{argument}}` 却写错了的情况；但如果 `argument` 的值中含有单引号，这种做法就不管用了。

#### 位置参数

`positional-arguments` 设置会让所有参数都作为位置参数传入，从而可以用 `$1`、`$2`、…… 和 `$@` 访问，并且可以给它们加上双引号，以免被 shell 进一步拆分：

```just
set positional-arguments

foo argument:
  touch "$1"
```

这种做法会让 `just` 无法发现拼写错误，例如把 `$1` 误写成 `$2`；但它对 `argument` 的所有可能取值都有效，包括含双引号的值。

#### 导出参数

设置 `export` 后，所有参数都会被导出：

```just
set export

foo argument:
  touch "$argument"
```

也可以只导出个别参数，方法是在参数名前加 `$`：

```just
foo $argument:
  touch "$argument"
```

这种做法会让 `just` 无法发现拼写错误，例如你输入了 `$argument`；
但它对 `argument` 的所有可能取值都有效，包括
含双引号的值。

### 位置参数

如果 `positional-arguments` 为 `true`，配方参数将作为位置参数传递给命令。对于 shell 配方，参数 `$0` 将是配方的名称。

例如，运行这个配方：

```just
set positional-arguments

@foo bar:
  echo $0
  echo $1
```

将产生以下输出：

```console
$ just foo hello
foo
hello
```

在使用兼容 `sh` 的 shell（例如 `bash` 或 `zsh`）时，`$@` 会展开为传给该配方的位置参数，从第一个开始。当在双引号内以 `"$@"` 的形式使用时，包含空白字符的参数会像被双引号包裹那样传下去。也就是说，`"$@"` 等价于 `"$1" "$2"`…当没有位置参数时，`"$@"` 和 `$@` 展开为空（即被移除）。

这个示例配方会把参数逐行打印出来：

```just
set positional-arguments

@test *args='':
  bash -c 'while (( "$#" )); do echo - $1; shift; done' -- "$@"
```

用_两个_参数运行它：

```console
$ just test foo "bar baz"
- foo
- bar baz
```

位置参数也可以通过 `[positional-arguments]` 属性<sup>1.29.0</sup> 逐个配方开启：

```just
[positional-arguments]
@foo bar:
  echo $0
  echo $1
```

注意，PowerShell 处理位置参数的方式与其他 shell 不同，因此开启位置参数很可能会破坏使用 PowerShell 的配方。

如果使用 PowerShell 7.4 或更高版本，`-CommandWithArgs` 标志会让位置参数按预期工作：

```just
set shell := ['pwsh.exe', '-CommandWithArgs']
set positional-arguments

print-args a b c:
  Write-Output @($args[1..($args.Count - 1)])
```

### 依赖

依赖会在依赖它们的配方之前运行：

```just
a: b
  @echo A

b:
  @echo B
```

```
$ just a
B
A
```

在 `just` 的一次调用中，参数相同的配方只会运行一次，无论它在命令行调用中出现多少次，或作为依赖出现多少次：

```just
a:
  @echo A

b: a
  @echo B

c: a
  @echo C
```

```
$ just a a a a a
A
$ just b c
A
B
C
```

多个配方可以依赖某个执行某种初始化工作的配方，而当这些配方运行时，该初始化只会执行一次：

```just
build:
  cc main.c

test-foo: build
  ./a.out --test foo

test-bar: build
  ./a.out --test bar
```

```
$ just test-foo test-bar
cc main.c
./a.out --test foo
./a.out --test bar
```

在一次运行中，只有当配方收到相同参数时才会被跳过：

```just
build:
  cc main.c

test TEST: build
  ./a.out --test {{TEST}}
```

```
$ just test foo test bar
cc main.c
./a.out --test foo
./a.out --test bar
```

#### 在配方的末尾运行配方

配方的普通依赖总是在配方开始之前运行。也就是说，被依赖者总是先于依赖者运行。这些依赖称为“先决依赖”。

配方也可以有后续依赖，它们紧接在该配方之后运行，并用 `&&` 引入：

```just
a:
  echo 'A!'

b: a && c d
  echo 'B!'

c:
  echo 'C!'

d:
  echo 'D!'
```

…运行 _b_ 会打印：

```console
$ just b
echo 'A!'
A!
echo 'B!'
B!
echo 'C!'
C!
echo 'D!'
D!
```

#### 在配方的中间运行配方

`just` 不支持在另一个配方中间运行配方，但你可以在配方中间递归调用 `just`。给定如下 `justfile`：

```just
a:
  echo 'A!'

b: a
  echo 'B start!'
  just c
  echo 'B end!'

c:
  echo 'C!'
```

…运行 _b_ 会打印：

```console
$ just b
echo 'A!'
A!
echo 'B start!'
B start!
echo 'C!'
C!
echo 'B end!'
B end!
```

这有一定限制，因为配方 `c` 是以一次全新的 `just` 调用运行的：赋值会被重新计算，依赖可能会运行两次，命令行参数也不会传递给子 `just` 进程。

### 并行

通过 `[parallel]` 属性，依赖可以并行运行。

在这个 `justfile` 中，运行 `main` 时 `foo`、`bar` 和 `baz` 将并行执行：

```just
[parallel]
main: foo bar baz

foo:
  sleep 1

bar:
  sleep 1

baz:
  sleep 1
```

同时运行的配方数量可以用 `--jobs` 选项<sup>1.56.0</sup>限制。 `num_jobs()` 函数返回作业数量，如果没有传入 `--jobs`，则回退为空列表。

也可以用 GNU `parallel` 并发运行配方行：

```just
parallel:
  #!/usr/bin/env -S parallel --shebang --ungroup --jobs {{ num_cpus() }}
  echo task 1 start; sleep 3; echo task 1 done
  echo task 2 start; sleep 3; echo task 2 done
  echo task 3 start; sleep 3; echo task 3 done
  echo task 4 start; sleep 3; echo task 4 done
```

### 文档注释

紧接在配方之前的注释会出现在 `just --list` 中：

```just
# 构建代码
build:
  ./bin/build

# 测试代码
test:
  ./bin/test
```

```console
$ just --list
Available recipes:
    build # build stuff
    test # test stuff
```

`[doc]` 属性可用于设置或抑制配方的文档注释：

```just
# 这条注释不会出现
[doc('Build stuff')]
build:
  ./bin/build

# 这条同样不会出现
[doc]
test:
  ./bin/test
```

```console
$ just --list
Available recipes:
    build # Build stuff
    test
```

`[doc]` 的值可以是常量表达式<sup>1.56.0</sup>。

### 分组

配方和模块可以用一个或多个分组名称标注：

```just
[group('lint')]
js-lint:
    echo 'Running JS linter…'

[group('rust recipes')]
[group('lint')]
rust-lint:
    echo 'Running Rust linter…'

[group('lint')]
cpp-lint:
  echo 'Running C++ linter…'

# 不属于任何分组
email-everyone:
    echo 'Sending mass email…'
```

配方按分组列出：

```
$ just --list
Available recipes:
    email-everyone # not in any group

    [lint]
    cpp-lint
    js-lint
    rust-lint

    [rust recipes]
    rust-lint
```

`just --list --unsorted` 会在每个分组内按 justfile 中的顺序打印配方：

```
$ just --list --unsorted
Available recipes:
    (no group)
    email-everyone # not in any group

    [lint]
    js-lint
    rust-lint
    cpp-lint

    [rust recipes]
    rust-lint
```

可以用 `--groups` 列出分组：

```
$ just --groups
Recipe groups:
  lint
  rust recipes
```

使用 `just --groups --unsorted` 可以按 justfile 中的顺序打印分组。

### 别名

别名允许在命令行上用其他名称调用配方：

```just
alias b := build

build:
  echo 'Building!'
```

```console
$ just b
echo 'Building!'
Building!
```

别名的目标可以是子模块中的配方：

```justfile
mod foo

alias baz := foo::bar
```

或者是一个模块<sup>1.55.0</sup>：

```justfile
mod frontend

alias f := frontend
```

```console
just f build
```

### 私有配方

名称以 `_` 开头的配方和别名不会出现在 `just --list` 中：

```just
test: _test-helper
  ./bin/test

_test-helper:
  ./bin/super-secret-test-helper-stuff
```

```console
$ just --list
Available recipes:
    test
```

在 `just --summary` 中也一样：

```console
$ just --summary
test
```

也可以用 `[private]` 属性<sup>1.10.0</sup>隐藏配方或别名，而无需修改名称：

```just
[private]
foo:

[private]
alias b := bar

bar:
```

```console
$ just --list
Available recipes:
    bar
```

这对于仅打算用作其他配方依赖的辅助配方很有用。

使用 `--include-private` 可以在列表中包含私有配方：

```console
$ just --list --include-private
Available recipes:
    bar # [alias: b]
    foo
```

### 启用和禁用条目

`[android]`、`[dragonfly]`、`[freebsd]`、`[linux]`、`[macos]`、`[netbsd]`、 `[openbsd]`、`[unix]` 和 `[windows]` 属性是条件属性。默认情况下，条目总是启用的。带有一个或多个条件属性的条目，只有在其中至少一个条件属性处于激活状态时才会被启用。

条件属性最初只适用于配方，但现在也可以应用于所有顶层条目<sup>1.56.0</sup>。

这可以用来编写根据所运行的操作系统而行为各异的 `justfile`。下面这个 `justfile` 中的 `run` 配方会编译并运行 `main.c`，根据操作系统使用不同的 C 编译器，并使用该编译器对应的正确输出二进制文件名：

```just
[unix]
run:
  cc main.c
  ./a.out

[windows]
run:
  cl main.c
  main.exe
```

同样地，设置也可以根据当前操作系统变为条件性的：

```just
[unix]
set shell := ['sh', '-cu']

[windows]
set shell := ['cmd', '/c']
```

### 允许重复的配方

如果 `allow-duplicate-recipes` 被设置为 `true`，定义多个同名配方就不是错误，而是使用最后一个定义。默认为 `false`。

```just
set allow-duplicate-recipes

@foo:
  echo foo

@foo:
  echo bar
```

```console
$ just foo
bar
```

表达式
-----------

### 变量与赋值

模块级变量可以通过用 `:=` 赋值来创建：

```just
foo := "hello"
bar := "world"

baz:
  echo {{ foo + " " + bar }}
```

模块中的所有变量都可以打印：

```console
$ just --evaluate
bar := "world"
foo := "hello"
```

或者只打印单个变量的值：

```console
$ just --evaluate foo
hello
```

子模块中的所有变量，或子模块中的单个变量，可以带上到该子模块或变量的路径来打印<sup>1.49.0</sup>：

```console
$ just --evaluate bob::bar
x := "world"
y := "hello"
$ just --evaluate bob::bar::y
hello
```

导出变量的格式可以用 `--evaluate-format`<sup>1.49.0</sup> 控制：

```console
$ just --evaluate --evaluate-format shell
bar="world"
foo="hello"
```

默认格式是 `--evaluate-format just`：

```console
$ just --evaluate --evaluate-format just
bar := "world"
foo := "hello"
```

### 允许重复变量

如果把 `allow-duplicate-variables` 设置为 `true`，定义多个同名变量就不算错误，而是使用最后一次定义。默认为 `false`。

```just
set allow-duplicate-variables

a := "foo"
a := "bar"

@foo:
  echo {{a}}
```

```console
$ just foo
bar
```

### 惰性求值

`lazy` 设置<sup>1.47.0</sup> 会让求值器跳过未使用的变量。当 `justfile` 中含有求值代价很高、却只是偶尔才会用到的变量时，这会很有用。

在下面的 `justfile` 中，只调用 `bar` 时会跳过 `token`：

```just
set lazy

token := `expensive-script-to-get-credentials`

foo:
  curl -H "Authorization: Bearer {{ token }}" https://example.com/foo

bar:
  cargo test
```

由于 `just` 无法判断导出的变量何时会被使用，带 `export` 的赋值以及在启用 `set export` 的模块中的赋值总是会被求值。

带 `eager`<sup>1.47.1</sup> 关键字的赋值总是会被求值。

在下面的 `justfile` 中，无论 `setup` 是否被用到，都会被求值。

```just
set lazy

eager setup := `echo 'setup: yes' > config.yaml`

test:
  cargo test
```

### 表达式与替换

表达式支持各种运算符和函数调用，它们可以用在赋值、配方的默认参数，以及配方主体中的 `{{…}}` 替换。

```just
tmpdir  := `mktemp -d`
version := "0.2.7"
tardir  := tmpdir / "awesomesauce-" + version
tarball := tardir + ".tar.gz"
config  := quote(config_dir() / ".project-config")

publish:
  rm -f {{tarball}}
  mkdir {{tardir}}
  cp README.md *.c {{ config }} {{tardir}}
  tar zcvf {{tarball}} {{tardir}}
  scp {{tarball}} me@server.com:release/
  rm -rf {{tarball}} {{tardir}}
```

#### 拼接

`+` 运算符返回左侧参数与右侧参数拼接后的结果：

```just
foobar := 'foo' + 'bar'
```

#### 逻辑运算符

逻辑运算符 `&&` 和 `||` 可以像 Python 的 `and` 与 `or` 那样用于合并值<sup>1.37.0</sup>。唯一的假值是空列表 `[]`；其他所有值，包括空字符串 `''`，都是真。

这两个运算符需要 `set lists`<sup>1.53.0</sup>，目前仍不稳定。

如果左侧参数为假，`&&` 运算符返回空列表，否则返回右侧参数：

```justfile
foo := [] && 'goodbye'      # []
bar := 'hello' && 'goodbye' # 'goodbye'
```

如果左侧参数为真，`||` 运算符返回左侧参数，否则返回右侧参数：

```justfile
foo := [] || 'goodbye'      # 'goodbye'
bar := 'hello' || 'goodbye' # 'hello'
```

#### 拼接路径

`/` 运算符可以用斜杠连接两个字符串：

```just
foo := "a" / "b"
```

```
$ just --evaluate foo
a/b
```

注意，即使已经存在一个 `/`，仍会再添加一个：

```just
foo := "a/"
bar := foo / "b"
```

```
$ just --evaluate bar
a//b
```

也可以构造绝对路径<sup>1.5.0</sup>：

```just
foo := / "b"
```

```
$ just --evaluate foo
/b
```

即使在 Windows 上，`/` 运算符使用的也是 `/` 字符。因此，对于使用通用命名约定（UNC）的路径，即那些以 `\\` 开头的路径，应避免使用 `/` 运算符，因为 UNC 路径不支持正斜杠。

#### 转义 `{{`

要写出包含 `{{` 的配方，请使用 `{{{{`：

```just
braces:
  echo 'I {{{{LOVE}} curly braces!'
```

（未配对的 `}}` 会被忽略，因此不需要转义。）

另一个办法是把所有想转义的文本放进一个插值里：

```just
braces:
  echo '{{'I {{LOVE}} curly braces!'}}'
```

还可以使用 `{{ "{{" }}`：

```just
braces:
  echo 'I {{ "{{" }}LOVE}} curly braces!'
```

### 字符串

支持用 `'single'`、`"double"` 和 `'''triple'''` 引用的字符串字面量。与配方主体不同，字符串内部不支持 `{{…}}` 插值。

双引号字符串支持转义序列：

```just
carriage-return   := "\r"
double-quote      := "\""
newline           := "\n"
no-newline        := "\
"
slash             := "\\"
tab               := "\t"
unicode-codepoint := "\u{1F916}"
```

```console
$ just --evaluate
"arriage-return   := "
double-quote      := """
newline           := "
"
no-newline        := ""
slash             := "\"
tab               := "     "
unicode-codepoint := "🤖"
```

Unicode 字符转义序列 `\u{…}`<sup>1.36.0</sup> 最多接受六位十六进制数字。

字符串可以包含换行：

```just
single := '
hello
'

double := "
goodbye
"
```

单引号字符串不识别转义序列：

```just
escapes := '\t\n\r\"\\'
```

```console
$ just --evaluate
escapes := "\t\n\r\"\\"
```

单引号和双引号字符串都有缩进版本，用三单引号或三双引号界定。缩进字符串的行会去掉开头的换行，以及所有非空行共有的前导空白：

```just
# 该字符串求值为 `foo\nbar\n`
x := '''
  foo
  bar
'''

# 该字符串求值为 `abc\n  wuv\nxyz\n`
y := """
  abc
    wuv
  xyz
"""
```

与未缩进的字符串类似，缩进的双引号字符串会处理转义序列，缩进的单引号字符串会忽略转义序列。转义序列的处理发生在去缩进之后。去缩进算法不会考虑由转义序列产生的空白或换行。

#### Shell 展开字符串

以 `x` 为前缀的字符串会被 shell 展开<sup>1.27.0</sup>：

```justfile
foobar := x'~/$FOO/${BAR}'
```

| 值 | 替换 |
| ------ | ------------- |
| `$VAR` | 环境变量 `VAR` 的值 |
| `${VAR}` | 环境变量 `VAR` 的值 |
| `${VAR:-DEFAULT}` | 环境变量 `VAR` 的值，若 `VAR` 未设置则为 `DEFAULT` |
| 前导 `~` | 当前用户主目录的路径 |
| 前导 `~USER` | `USER` 主目录的路径 |

这种展开在编译期完成，因此无法使用来自 `.env` 文件的变量和导出的 `just` 变量。不过，这也让 shell 展开字符串可以用于设置和导入路径这类不依赖 `just` 变量和 `.env` 文件的地方。

#### 格式字符串

以 `f` 为前缀的字符串是格式字符串<sup>1.44.0</sup>：

```justfile
name := "world"
message := f'Hello, {{name}}!'
```

格式字符串可以包含以 `{{…}}` 界定的插值，其中是表达式。格式字符串求值的结果是字符串片段与表达式求值结果拼接而成。

要在格式字符串中包含字面量 `{{`，请使用 `{{{{`：

```justfile
foo := f'I {{{{LOVE} curly braces!'
```

### 列表

`lists` 设置<sup>1.53.0</sup> 允许值为字符串列表的值。它目前仍不稳定，将来可能以不向后兼容的方式发生变化。本节记录启用 `set lists` 时的行为变化。

许多内置函数应该如何处理列表，目前还没有定论。已更新为接受列表的函数会在本节中提到。把列表用于其他任何函数都是错误。`join_list()` 函数可以把列表转换成以空格分隔的字符串，供尚未升级的函数使用。关于内置函数应该如何处理列表、以及列表本身，非常欢迎反馈！欢迎在 [`set lists` 跟踪 issue](https://github.com/casey/just/issues/3377) 中开 issue 或留言。

可变参数的配方参数是字符串列表，而不是单个以空格分隔的字符串。

列表字面量写作 `[a, b, c]`。列表字面量会摊平自己的参数，因为列表只能包含字符串，不能包含其他列表。例如， `[["a", "b"], [], "c"]` 求值为 `["a", "b", "c"]`。

配方插值和 `f` 字符串插值中的列表会用空格连接成一个字符串。

依赖的每个实参恰好绑定一个形参，向可变参数依赖传入额外的实参是错误。

可以用 `*(recipe *argument)` 为列表中的每个元素分别调用一次依赖。

当实参为空列表时，参数求值为默认值。

把空列表传给没有默认值的非 `*` 参数是错误。

`if` 的 `else` 可以省略，此时条件为假时 `if` 求值为 `[]`。

`assert(condition, message)` 和 `[confirm(message)]` 中的消息值会用空格连接后显示。

`+` 和 `/` 运算符可以组合字符串和列表。字符串与非空列表组合时，会把该字符串与列表中的每个元素分别拼接。两个长度相同的列表组合后，得到一个列表，其中的元素是两个操作数对应元素两两拼接的结果。合并两个长度不同的列表是错误。

`++` 运算符执行列表拼接。

#### 布尔值

规范的布尔真值是字符串 `"true"`，规范的布尔假值是空列表 `[]`。除空列表之外的所有值都是真值，包括 `''`。

`if` 或 `assert()` 的条件可以是任意表达式，会按真值来求值。

比较运算符 `==`、`!=`、`=~` 和 `!~` 可以用在任何地方，不只是 `if` 和 `assert()`，求值结果为 `"true"` 或 `[]`。

如果 `value` 中有任一元素匹配 `regexes` 中的任一正则，则 `value =~ regexes` 为真。如果 `value` 或 `regexes` 为空，则为假。

如果 `value` 中没有任何元素匹配 `regexes` 中的任何正则，则 `value !~ regexes` 为真。如果 `value` 或 `regexes` 为空，则为真。

可以用 `!` 对值取反。如果 `expression` 是 `[]`， `!expression` 求值为 `"true"`，否则求值为 `[]`。

#### 设置

`script-interpreter`、`shell` 和 `windows-shell` 设置会像列表字面量一样摊平自己的元素。

设置 `positional-arguments` 后，列表参数会用空格连接，除非它们是可变参数，此时每个元素会作为一个位置参数传入。

`--dotenv-filename` 和 `--dotenv-path` 选项可以多次传入， `dotenv-filename` 和 `dotenv-path` 设置也接受列表，这样就能加载多个环境文件。首先尝试 `dotenv-path` 中的值。如果没有找到，就在当前目录中查找 `dotenv-filename` 中的名称，然后依次查找它的上级目录，在第一个包含其中任意名称的目录停下，并加载该目录下所有匹配的文件。如果加载了多个环境文件，列表中靠后文件里的变量优先于靠前的。

`set dotenv-command` 的值中的每个元素都会作为一条命令执行，列表中靠后命令产生的变量优先于靠前命令产生的变量。

#### 属性

`[arg(flag)]` 属性会让该参数成为一个在命令行上不接受值的开关。例如，使用 `[arg('foo', long, flag)]` 时，传入 `--foo` 则 `foo` 为 `"true"`，否则为 `[]`。开关参数不能有默认值。

`[arg(multiple)]` 属性允许某个选项或开关传入多次，并把传入的值列表赋给该参数。与 `flag` 或 `value=VALUE` 组合使用时，每次出现该开关都会重复 `"true"` 或 `VALUE`。

`[arg(min=MIN)]` 和 `[arg(max=MAX)]` 属性<sup>1.56.0</sup> 可以用来限制某个选项或开关可接受的值数量。

`[arg(help)]` 的值可以是列表，此时帮助文本是列表元素用空格连接的结果。如果列表为空，该参数就没有帮助文本。

`[arg(pattern)]` 的值可以是列表，此时只要实参匹配列表中的任一模式就会被接受。如果该值为空列表，则接受任何实参。例如，使用 `[arg('foo', pattern=['--help', '--version'])]` 时， `foo` 可以是 `--help` 或 `--version`。

在 `[env(variable, value)]` 中，如果 `value` 是 `[]`，则不设置 `variable`；否则将其设置为用空格连接后的 `value`。

#### 函数

- `absolute_path()` - 对列表中的每个元素分别应用。
- `append()` - 对列表中的每个元素分别应用，且不会按空白拆分元素。
- `assert(condition, message)` - 求值为 `condition`。
- `bool(value)` 把 `value` 转换为规范的布尔值。当 `value` 是 `""` `"0"` `"false"` 或 `[]` 时返回 `[]`，当 `value` 是 `"1"` 或 `"true"` 时返回 `"true"`。其他所有值都是错误。可用于解析作为参数或环境变量传入的布尔值。
- `env(keys, default)` 按顺序检查 `keys` 中命名的环境变量，返回第一个已设置变量的值。如果都没有设置则返回 `default`，若省略 `default` 则报错。
- `is_dependency()` - 返回规范的布尔值。
- `join_list(value, separator)` - 把 `value` 连接成单个字符串。元素用 `separator` 连接；若省略 `separator`，则用一个空格连接。
- `len(value)` - 返回 `value` 中元素的数量。
- `path_exists()` - 返回规范的布尔值。
- `prepend()` - 对列表中的每个元素分别应用，且不会按空白拆分元素。
- `quote()` - 对列表中的每个元素分别应用。
- `semver_matches()` - 返回规范的布尔值。
- `show(value)` - 把 `value` 转换成包含其字面表示的字符串。空列表和多元素列表会使用方括号，例如 `"[]"` 和 `"["foo", "bar"]"`，但单元素列表不会，例如 `"foo"`。
- `split(string, separator)` - 按 `separator` 的每次出现把 `string` 拆分成列表。若省略 `separator`，则按空白拆分 `string`，并去掉首尾空白。
- `which()` - 找不到可执行文件时返回空列表。

#### 示例

每个列表元素会单独经过 `quote()`：

```just
set unstable
set lists

@foo *args:
  printf '%s\n' {{ quote(args) }}
```

```console
$ just foo bar 'baz bob'
bar
baz bob
```

在启用 `set lists` 的情况下，`quote(args)` 的返回值是 `'bar' 'baz bob'`，而不是不启用时的 `'bar baz bob'`。

可变参数的位置参数：

```just
set unstable
set lists
set positional-arguments

foo *args: (bar args 'bob') (baz args)

@bar first second:
  echo first=$1
  echo second=$2

@baz *args:
  echo '$1='$1
  echo '$2='$2
```

```console
$ just foo one two
first=one two
second=bob
$1=one
$2=two
```

带星号的实参中每个元素都会触发一次映射依赖调用，配合 `[parallel]` 可以并行运行：

```just
set unstable
set lists

[parallel]
build target *platform: *(compile target *platform)

@compile target platform:
  echo compiling {{ target }} for {{ platform }}…
```

```console
$ just build x86 foo bar
compiling foo for x86…
compiling bar for x86…
```

建议把规范的假值 `[]` 作为选项的默认值：

```just
set unstable
set lists

[arg('bar', long)]
foo bar=[]:
```

### 条件表达式

`if`/`else` 表达式会根据两个表达式的求值结果是否相同来选择不同的分支：

```just
foo := if "2" == "2" { "Good!" } else { "1984" }

bar:
  @echo "{{foo}}"
```

```console
$ just bar
Good!
```

也可以测试是否不相等：

```just
foo := if "hello" != "goodbye" { "xyz" } else { "abc" }

bar:
  @echo {{foo}}
```

```console
$ just bar
xyz
```

还可以与正则表达式匹配：

```just
foo := if "hello" =~ 'hel+o' { "match" } else { "mismatch" }

bar:
  @echo {{foo}}
```

```console
$ just bar
match
```

正则表达式由 [regex crate](https://github.com/rust-lang/regex) 提供，其语法记录在 [docs.rs](https://docs.rs/regex/1.5.4/regex/#syntax) 上。由于正则表达式通常会使用反斜杠转义序列，建议改用单引号字符串字面量，这样斜杠就能原封不动地传给正则解析器。

条件表达式会短路求值，也就是说它们只对其中一个分支求值。可以利用这一点，确保反引号表达式在不该运行的时候不会被运行。

```just
foo := if env_var("RELEASE") == "true" { `get-something-from-release-database` } else { "dummy-value" }
```

条件表达式可以用在配方内部：

```just
bar foo:
  echo {{ if foo == "bar" { "hello" } else { "goodbye" } }}
```

多个条件表达式可以串联起来：

```just
foo := if "hello" == "goodbye" {
  "xyz"
} else if "a" == "a" {
  "abc"
} else {
  "123"
}

bar:
  @echo {{foo}}
```

```console
$ just bar
abc
```

### 使用反引号的命令求值

反引号可以用来保存命令的结果：

```just
localhost := `dumpinterfaces | cut -d: -f2 | sed 's/\/.*//' | sed 's/ //g'`

serve:
  ./serve {{localhost}} 8080
```

以三个反引号分隔的缩进反引号，会像缩进字符串一样被去除缩进：

````just
# 这个反引号会求值命令 `echo foo\necho bar\n`，其结果为 `foo\nbar\n`。
stuff := ```
    echo foo
    echo bar
  ```
````

关于去除缩进，参见 [字符串](#字符串) 一节。

反引号不能以 `#!` 开头。该语法保留给未来的升级使用。

[`shell(…)` 函数](#外部命令) 提供了调用外部命令的更通用机制，包括把变量的内容当作命令执行，以及向命令传递参数的能力。

### 出错时停止执行

可以使用 `error` 函数中止执行。例如：

```just
foo := if "hello" == "goodbye" {
  "xyz"
} else if "a" == "b" {
  "abc"
} else {
  error("123")
}
```

运行时会产生以下错误：

```
error: Call to function `error` failed: 123
   |
16 |   error("123")
```

### 内置函数

`just` 提供了许多内置函数，可在表达式中使用，包括配方主体中的 `{{…}}` 替换、赋值以及参数默认值。

所有以 `_directory` 结尾的函数都可以缩写为 `_dir`。因此 `home_directory()` 也可以写作 `home_dir()`。此外， `invocation_directory_native()` 可以缩写为 `invocation_dir_native()`。

### 用户自定义函数

可以定义新的函数<sup>1.49.0</sup>：

```just
set unstable

hello(name) := f"Hello, {{ name }}!"

foo:
  echo '{{ hello("World") }}'
```

用户自定义函数目前仍是不稳定的。

函数可以引用同一模块中的赋值：

```just
set unstable

base := "foo"

join(extension) := base + "." + extension

create:
  touch {{ join("c") }}
  touch {{ join("html") }}
  touch {{ join("txt") }}
```

执行
------

### 符号

shell 配方中的命令可以加上 `-`、`@` 和 `?` 中任意组合的前缀。

`@` 符号用于切换命令回显：

```just
foo:
  @echo "This line won't be echoed!"
  echo "This line will be echoed!"

@bar:
  @echo "This line will be echoed!"
  echo "This line won't be echoed!"
```

`-` 符号使得即使命令返回非零退出状态，配方执行也会继续：

```just
# 即使 bar 不存在，执行也会继续
foo:
  -rmdir bar
  mkdir bar
  echo 'so much good stuff' > bar/stuff.txt
```

`?` 符号<sup>1.47.0</sup>会使得命令以状态码 `1` 退出时，当前配方会停止执行，不过其他配方的执行仍会继续。退出状态 `0` 会让当前配方照常继续执行。其他所有退出码都是保留的，不应使用，因为它们可能会在 `just` 的未来版本中被赋予含义。

如果 `guards` 设置未设置或为 false，`?` 符号会被忽略，并被视为命令的一部分。

```just
set guards

@foo: bar
  echo FOO

@bar:
  ?[[ -f baz ]]
  echo BAR
```

```console
$ just foo
FOO
$ touch baz
$ just foo
BAR
FOO
```

### 静默配方

配方名称前可以加上 `@`，以反转每行前面 `@` 的含义：

```just
@quiet:
  echo hello
  echo goodbye
  @# all done!
```

现在只有以 `@` 开头的行会被回显：

```console
$ just quiet
hello
goodbye
# all done!
```

justfile 中的所有配方都可以用 `set quiet` 设为静默：

```just
set quiet

foo:
  echo "This is quiet"

@foo2:
  echo "This is also quiet"
```

`[no-quiet]` 属性会覆盖该设置：

```just
set quiet

foo:
  echo "This is quiet"

[no-quiet]
foo2:
  echo "This is not quiet"
```

shebang 配方默认是静默的：

```just
foo:
  #!/usr/bin/env bash
  echo 'Foo!'
```

```console
$ just foo
Foo!
```

给 shebang 配方名称加上 `@` 会让 `just` 在执行前打印该配方：

```just
@bar:
  #!/usr/bin/env bash
  echo 'Bar!'
```

```console
$ just bar
#!/usr/bin/env bash
echo 'Bar!'
Bar!
```

`just` 通常会在配方的某一行失败时打印错误信息。这些错误信息可以用 `[no-exit-message]`<sup>1.7.0</sup>属性在单个配方上抑制，也可以用 `set no-exit-message`<sup>1.39.0</sup>在整个模块范围内抑制。对于包装某个工具的配方，这尤其有用：

```just
git *args:
    @git {{args}}
```

```console
$ just git status
fatal: not a git repository (or any of the parent directories): .git
error: Recipe `git` failed on line 2 with exit code 128
```

加上该属性后，当工具以非零状态码退出时就不会再打印退出错误信息：

```just
[no-exit-message]
git *args:
    @git {{args}}
```

```console
$ just git status
fatal: not a git repository (or any of the parent directories): .git
```

### Shebang 配方

以 `#!` 开头的配方称为 shebang 配方，它们的执行方式是把配方主体保存到文件中再运行。这让你可以用不同的语言编写配方：

```just
polyglot: python js perl sh ruby nu

python:
  #!/usr/bin/env python3
  print('Hello from python!')

js:
  #!/usr/bin/env node
  console.log('Greetings from JavaScript!')

perl:
  #!/usr/bin/env perl
  print "Larry Wall says Hi!\n";

sh:
  #!/usr/bin/env sh
  hello='Yo'
  echo "$hello from a shell script!"

nu:
  #!/usr/bin/env nu
  let hello = 'Hola'
  echo $"($hello) from a nushell script!"

ruby:
  #!/usr/bin/env ruby
  puts "Hello from ruby!"
```

```console
$ just polyglot
Hello from python!
Greetings from JavaScript!
Larry Wall says Hi!
Yo from a shell script!
Hola from a nushell script!
Hello from ruby!
```

在包括 Linux 和 macOS 在内的类 Unix 操作系统上，shebang 配方的执行方式是把配方主体保存到临时目录下的一个文件中，将该文件标记为可执行文件，然后执行它。操作系统随后会把 shebang 行解析成命令行并调用它，其中包括该文件的路径。例如，如果一个配方以 `#!/usr/bin/env bash` 开头，操作系统最终运行的命令会类似于 `/usr/bin/env bash /tmp/PATH_TO_SAVED_RECIPE_BODY`。

shebang 行的分割方式取决于操作系统。在传递带参数的命令时，你可能需要用 `-S` 标志让 `env` 显式地分割它们：

```just
run:
  #!/usr/bin/env -S bash -x
  ls
```

Windows 不支持 shebang 行。在 Windows 上，`just` 会把 shebang 行分割成命令和参数，把配方主体保存到文件中，然后调用分割后的命令和参数，并把保存的配方主体的路径作为最后一个参数添加进去。例如，在 Windows 上，如果一个配方以 `#! py` 开头，操作系统最终运行的命令会类似于 `py C:\Temp\PATH_TO_SAVED_RECIPE_BODY`。

### 脚本配方

带有 `[script(COMMAND)]`<sup>1.32.0</sup> 属性的配方会作为脚本运行，由 `COMMAND` 解释。这样可以避免 shebang 配方的某些问题，比如在 Windows 上使用 `cygpath`、必须使用 `/usr/bin/env`、不同 Unix 系统之间 shebang 行分割方式不一致，以及需要一个可以从其中执行文件的临时目录。

带有空的 `[script]` 属性的配方会使用 `set script-interpreter := […]`<sup>1.33.0</sup> 的值执行，默认为 `sh -eu`，而_不是_ `set shell` 的值。

配方主体会被求值、写入磁盘上的临时目录，并通过把它的路径作为参数传给 `COMMAND` 来运行。

使用 `set default-script := true`<sup>1.52.0</sup> 后，配方默认是脚本配方而不是 shell 配方，除非用 `[shell]` 属性<sup>1.52.0</sup>覆盖。

### 脚本和 Shebang 配方的临时文件

脚本配方和 shebang 配方都会把配方主体写入临时文件以供执行。脚本配方通过把该文件传给命令来执行它，而 shebang 配方则直接执行该文件。如果临时文件所在的文件系统以 `noexec` 方式挂载，或以其他方式不可执行，shebang 配方的执行将会失败。

`just` 写入临时文件的目录有多种配置方式，按优先级从高到低排列：

- 全局：使用 `--tempdir` 命令行选项或 `JUST_TEMPDIR` 环境变量<sup>1.41.0</sup>。

- 按模块：使用 `tempdir` 设置。

- 在 Linux 上全局：使用 `XDG_RUNTIME_DIR` 环境变量。

- 回退到 [std::env::temp_dir](https://doc.rust-lang.org/std/env/fn.temp_dir.html) 返回的目录。

### 更安全的 Bash Shebang 配方

如果你在编写 `bash` shebang 配方，可以考虑加上 `set -euxo pipefail`：

```just
foo:
  #!/usr/bin/env bash
  set -euxo pipefail
  hello='Yo'
  echo "$hello from Bash!"
```

这并非严格必需，但 `set -euxo pipefail` 会开启一些有用的特性，使 `bash` shebang 配方的行为更接近普通的 shell `just` 配方：

- `set -e` 让 `bash` 在命令失败时退出。

- `set -u` 让 `bash` 在变量未定义时退出。

- `set -x` 让 `bash` 在运行每一行脚本前打印它。

- `set -o pipefail` 让 `bash` 在管道中的某个命令失败时退出。这是 `bash` 特有的，所以在普通的 shell `just` 配方中不会开启。

这些设置合在一起避免了很多 shell 脚本中的坑。

#### 在 Windows 上执行 Shebang 配方

在 Windows 上，包含 `/` 的 shebang 解释器路径会使用 `cygpath` 从 Unix 风格的路径转换为 Windows 风格的路径，`cygpath` 是随 [Cygwin](http://www.cygwin.com) 一起提供的工具。

例如，要在 Windows 上执行这个配方：

```just
echo:
  #!/bin/sh
  echo "Hello!"
```

解释器路径 `/bin/sh` 会在执行前通过 `cygpath` 转换为 Windows 风格的路径。

如果解释器路径不包含 `/`，则会直接执行而不做转换。当 `cygpath` 不可用，或者你希望向解释器传递 Windows 风格的路径时，这会很有用。

### 缩进

配方行可以用空格或制表符缩进，但两者不能混用。同一配方的所有行必须使用相同类型的缩进，但同一个 `justfile` 中的不同配方可以使用不同的缩进。

每个配方至少要比 `recipe-name` 多缩进一级，但之后还可以继续缩进。

下面这个 justfile 中，一个配方用空格缩进（以 `·` 表示），另一个用制表符缩进（以 `→` 表示）。

```justfile
[windows]
set shell := ["pwsh", "-NoLogo", "-NoProfileLoadTime", "-Command"]

set ignore-comments

list-space directory:
··#!pwsh
··foreach ($item in $(Get-ChildItem {{directory}} )) {
····echo $item.Name
··}
··echo ""

# 即使换行符被转义，缩进嵌套也能正常工作
list-tab directory:
→ @foreach ($item in $(Get-ChildItem {{directory}} )) { \
→ → echo $item.Name \
→ }
→ @echo ""
```

```pwsh
PS > just list-space ~
Desktop
Documents
Downloads

PS > just list-tab ~
Desktop
Documents
Downloads
```

### 多行结构

没有初始 shebang 的配方会逐行求值和运行，这意味着多行结构可能不会按你期望的方式工作。

例如，对于下面这个 `justfile`：

```justfile
conditional:
  if true; then
    echo 'True!'
  fi
```

`conditional` 配方第二行之前多出的前导空白会导致解析错误：

```console
$ just conditional
error: Recipe line has extra leading whitespace
  |
3 |         echo 'True!'
  |     ^^^^^^^^^^^^^^^^
```

要绕过这一点，你可以把条件语句写在同一行、用反斜杠转义换行，或者给配方加上 shebang。下面给出一些多行结构的示例供参考。

#### `if` 语句

```just
conditional:
  if true; then echo 'True!'; fi
```

```just
conditional:
  if true; then \
    echo 'True!'; \
  fi
```

```just
conditional:
  #!/usr/bin/env sh
  if true; then
    echo 'True!'
  fi
```

#### `for` 循环

```just
for:
  for file in `ls .`; do echo $file; done
```

```just
for:
  for file in `ls .`; do \
    echo $file; \
  done
```

```just
for:
  #!/usr/bin/env sh
  for file in `ls .`; do
    echo $file
  done
```

#### `while` 循环

```just
while:
  while `server-is-dead`; do ping -c 1 server; done
```

```just
while:
  while `server-is-dead`; do \
    ping -c 1 server; \
  done
```

```just
while:
  #!/usr/bin/env sh
  while `server-is-dead`; do
    ping -c 1 server
  done
```

#### 配方主体之外

带括号的表达式可以跨多行：

```just
abc := ('a' +
        'b'
         + 'c')

abc2 := (
  'a' +
  'b' +
  'c'
)

foo param=('foo'
      + 'bar'
    ):
  echo {{param}}

bar: (foo
        'Foo'
     )
  echo 'Bar!'
```

以反斜杠结尾的行会像用空白连接起来一样延续到下一行
<sup>1.15.0</sup>：

```just
a := 'foo' + \
     'bar'

foo param1 \
  param2='foo' \
  *varparam='': dep1 \
                (dep2 'foo')
  echo {{param1}} {{param2}} {{varparam}}

dep1: \
    # this comment is not part of the recipe body
  echo 'dep1'

dep2 \
  param:
    echo 'Dependency with parameter {{param}}'
```

反斜杠续行也可以用在插值中。反斜杠之后的行必须缩进。

```just
recipe:
  echo '{{ \
  "This interpolation " + \
    "has a lot of text." \
  }}'
  echo 'back to recipe body'
```

### 在配方中设置变量

配方行由 shell 解释，而不是 `just`，因此无法在配方中间设置 `just` 变量：

```justfile
foo:
  x := "hello" # 这样行不通！
  echo {{x}}
```

可以使用 shell 变量，但还有一个问题。每一行配方都由一个新的 shell 实例运行，所以在一行中设置的变量在下一行中不会生效：

```just
foo:
  x=hello && echo $x # 这样可行！
  y=bye
  echo $y            # 这样不行，这里的 `y` 未定义！
```

最好的解决办法是使用 shebang 配方。shebang 配方的主体会被提取出来作为脚本运行，因此整个配方都由同一个 shell 实例运行：

```just
foo:
  #!/usr/bin/env bash
  set -euxo pipefail
  x=hello
  echo $x
```

### 配置 Shell

配置 shell 配方所使用的 shell 有多种方式；当配方不以 `#!` shebang 开头时，默认使用 shell 配方。它们的优先级从高到低排列如下：

1. `--shell` 和 `--shell-arg` 命令行选项。传入其中任何一个都会让 `just` 忽略当前 justfile 中的所有设置。
2. `set windows-shell := [...]`（已废弃）
3. `set windows-powershell`（已废弃）
4. `set shell := [...]`

将 `[windows]` 和 `[unix]` 属性与 `set shell` 配合使用，以便在 Windows 上使用不同的 shell。

### Shell

`shell` 设置控制用于调用配方行和反引号的命令。shebang 配方不受影响。默认 shell 是 `sh -cu`。

```just
# 使用 python3 来执行配方行和反引号
set shell := ["python3", "-c"]

# 使用 print 捕获求值结果
foos := `print("foo" * 4)`

foo:
  print("Snake snake snake snake.")
  print("{{foos}}")
```

`just` 会把要执行的命令作为一个参数传入。许多 shell 需要额外的标志，通常是 `-c`，才能让它们对第一个参数求值。

#### Windows Shell

`just` 在 Windows 上默认使用 `sh`。要在 Windows 上使用其他 shell，请在 `shell` 设置上使用 `[windows]` 属性：

```just
[windows]
set shell := ["powershell.exe", "-NoLogo", "-Command"]

hello:
  Write-Host "Hello, world!"
```

参见 [powershell.just](https://github.com/casey/just/blob/master/examples/powershell.just)，这是一个在所有平台上都使用 PowerShell 的 justfile。

#### Python 3

```just
set shell := ["python3", "-c"]
```

#### Bash

```just
set shell := ["bash", "-uc"]
```

#### Z Shell

```just
set shell := ["zsh", "-uc"]
```

#### Fish

```just
set shell := ["fish", "-c"]
```

#### Nushell

```just
set shell := ["nu", "-c"]
```

如果你想把默认的表格模式改为 `light`：

```just
set shell := ['nu', '-m', 'light', '-c']
```

_[Nushell](https://github.com/nushell/nushell) 是用 Rust 编写的，**并且支持跨平台
运行于 Windows / macOS 和 Linux**。_

环境变量
---------------------

### 获取和设置环境变量

#### 导出 `just` 变量

以 `export` 关键字为前缀的赋值将作为环境变量导出到配方中：

```just
export RUST_BACKTRACE := "1"

test:
  # 如果崩溃将打印堆栈跟踪
  cargo test
```

以 `$` 为前缀的参数将被作为环境变量导出：

```just
test $RUST_BACKTRACE="1":
  # 如果崩溃将打印堆栈跟踪
  cargo test
```

你也可以使用 `[env(NAME, VALUE)]` 属性把环境变量导出到特定的配方中：

```just
[env("RUST_BACKTRACE", "1")]
test:
  # 如果崩溃将打印堆栈跟踪
  cargo test
```

导出的变量和参数不会导出到同一作用域内的反引号表达式中。

```just
export WORLD := "world"
# 这个反引号调用将失败："WORLD: unbound variable"
BAR := `echo hello $WORLD`
```

```just
# 运行 `just a foo` 将失败："A: unbound variable"
a $A $B=`echo $A`:
  echo $A $B
```

当 [export](#导出) 被设置时，所有的 `just` 变量都会被导出为环境变量。

#### 取消导出环境变量

环境变量可以用 `unexport` 关键字<sup>1.29.0</sup>取消导出：

```just
unexport FOO

@foo:
  echo $FOO
```

```
$ export FOO=bar
$ just foo
sh: FOO: unbound variable
```

#### 从环境中获取环境变量

来自环境的环境变量会自动传递给配方。

```just
print_home_folder:
  @echo "HOME is: '${HOME}'"
```

```console
$ just
HOME is: '/home/myuser'
```

#### 从环境变量中设置 `just` 变量

可以使用 `env()` 函数把环境变量传递给 `just` 变量。参见 [环境变量](#环境变量)。

### Dotenv

#### 设置

如果设置了 `dotenv-load`、`dotenv-filename`、`dotenv-override`、`dotenv-path` 或 `dotenv-required` 这些设置中的任何一项，`just` 就会尝试为当前模块从文件中加载环境变量。

如果设置了 `dotenv-path`，`just` 会在给定路径下查找文件，该路径可以是绝对路径，也可以是相对于工作目录的路径。

命令行选项 `--dotenv-path`（简写为 `-E`）可用于在运行时设置或覆盖 `dotenv-path`。

如果设置了 `dotenv-filename`，`just` 会在给定路径下查找文件，该路径相对于工作目录及其各级上级目录。

命令行选项 `--dotenv-filename`（简写为 `-F`）可用于在运行时设置或覆盖 `dotenv-filename`。

如果没有设置 `dotenv-filename`，但设置了 `dotenv-load` 或 `dotenv-required`， `just` 会查找名为 `.env` 的文件，该路径相对于工作目录及其各级上级目录。

`dotenv-filename` 与 `dotenv-path` 很相似，但 `dotenv-path` 只相对于工作目录检查，而 `dotenv-filename` 则相对于工作目录及其各级上级目录检查。

除非设置了 `dotenv-required`，否则找不到环境文件并不算错误。

加载的变量是环境变量，而不是 `just` 变量，因此必须在配方和反引号表达式中使用 `$VARIABLE_NAME` 访问。

如果设置了 `dotenv-override`，环境文件中的变量将覆盖已有的环境变量。

如果设置了 `dotenv-command`，`just` 会用配置好的 `shell` 运行它，并把它的标准输出当作环境文件加载。

这对于从密钥管理器或密钥库中获取机密信息很有用：

```just
set dotenv-command := 'sops -d .enc.env'
```

命令行选项 `--dotenv-command` 可用于在运行时设置或覆盖 `dotenv-command`，而且可以多次传入。每个值都会作为一条命令运行，后面的命令所定义的变量优先于前面命令所定义的变量。

例如，如果你的 `.env` 文件包含：

```dotenv
# 一条注释，将被忽略
DATABASE_ADDRESS=localhost:6379
SERVER_PORT=1337
```

而你的 `justfile` 包含：

```just
set dotenv-load

serve:
  @echo "Starting server with database $DATABASE_ADDRESS on port $SERVER_PORT…"
  ./server --database $DATABASE_ADDRESS --port $SERVER_PORT
```

`just serve` 将输出：

```console
$ just serve
Starting server with database localhost:6379 on port 1337…
./server --database $DATABASE_ADDRESS --port $SERVER_PORT
```

在父模块中加载的环境文件里的变量会被子模块继承。

子模块中也会加载环境文件<sup>1.49.0</sup>，并且可能覆盖父模块环境文件中定义的变量。

#### 属性

`[dotenv]`<sup>1.60.0</sup> 配方属性可以为单个配方加载环境变量。

`path`<sup>1.60.0</sup> 键接受一个求值为 dotenv 文件路径的表达式：

```just
[dotenv(path=".env")]
foo:
  echo $VAR
```

该路径可以是绝对路径，也可以是相对路径；相对路径相对于模块的工作目录求值。如果 dotenv 文件不存在，则会报错。

#### 语法

环境文件使用自定义的递归下降解析器和求值器进行解析与求值。在 `just` 1.60.0 之前，环境文件由 [dotenvy](https://github.com/allan2/dotenvy) 解析和求值。递归下降解析器在某些情况下更为严格，因此先前被接受的环境文件现在可能被拒绝。

```dotenv
# 把 `value` 赋给 `FOO`
FOO=value

# 值可以为空
EMPTY=

# 为了与 shell 兼容，`export` 会被接受并忽略
export EXPORT=value

# 值后面可以跟注释
INLINE=value # comment

# `$NAME` 求值为 `NAME` 的值，它可以定义在环境中，
# 也可以定义在文件中更早的位置
SUB=$FOO

# 也可以用 `${NAME}` 代替 `$NAME`
BRACE=${FOO}_suffix

# 单引号值中的特殊字符会被忽略
SINGLE='two words # $FOOBAR \n'

# 双引号值中可以使用特殊字符
DOUBLE="${FOO} and \$"

# 未加引号和双引号的值中可以使用转义序列
ESCAPE=\'\"\$\ \\

# 带引号的值可以跨越多行
MULTILINE='hello
my friend'

# 如果 `$NAME` 为空或未定义，`${NAME:-FOO}` 求值为 `FOO`
DEFAULT=${UNDEFINED:-default}
```

### 导出

`export` 设置会使所有 `just` 变量都作为环境变量导出。默认值为 `false`。

```just
set export

a := "hello"

@foo b:
  echo $a
  echo $b
```

```console
$ just foo goodbye
hello
goodbye
```

### 在配方之间共享环境变量

每个配方的每一行都由一个全新的 shell 执行，因此无法在配方之间共享环境变量。

#### 使用 Python 虚拟环境

有些工具，比如 [Python 的 venv](https://docs.python.org/3/library/venv.html)，需要加载环境变量才能工作，这使得它们很难与 `just` 一起使用。作为一种变通办法，你可以直接执行虚拟环境中的可执行文件：

```just
venv:
  [ -d foo ] || python3 -m venv foo

run: venv
  ./foo/bin/python3 main.py
```

工作目录
-----------------

默认情况下，配方运行时的工作目录被设置为包含 `justfile` 的目录。

`[no-cd]` 属性可以让配方运行时的工作目录设置为调用 `just` 时所在的目录。

```just
@foo:
  pwd

[no-cd]
@bar:
  pwd
```

```console
$ cd subdir
$ just foo
/
$ just bar
/subdir
```

注意，这不会影响 dotenv 文件的查找，也不会影响反引号表达式和 `shell()` 调用的工作目录。

使用 `set no-cd`<sup>1.51.0</sup> 可以让当前模块中的所有配方默认采用相同的行为。

`set no-cd` 和 `set working-directory` 可以在单个配方的基础上用 `[no-cd]` 和 `[working-directory]` 属性覆盖。

你可以通过 `set working-directory := '…'` 为所有配方覆盖工作目录：

```just
set working-directory := 'bar'

@foo:
  pwd
```

```console
$ pwd
/home/bob
$ just foo
/home/bob/bar
```

你也可以用 `working-directory` 属性<sup>1.38.0</sup> 为特定的配方覆盖工作目录：

```just
[working-directory: 'bar']
@foo:
  pwd
```

```console
$ pwd
/home/bob
$ just foo
/home/bob/bar
```

`working-directory` 设置或 `working-directory` 属性的参数可以是一个表达式<sup>1.51.0</sup>，其值既可以是绝对路径，也可以是相对路径。如果是相对路径，就相对于默认工作目录来解释。

### 改变配方中的工作目录

配方的每一行都由一个新的 shell 执行，所以如果你在某一行改变了工作目录，它不会对后面的行产生影响：

```just
foo:
  pwd    # 这个 `pwd` 会打印相同的目录…
  cd bar
  pwd    # …就像这个 `pwd` 一样！
```

有几种方法可以绕过这一点。一种是在你想运行的命令所在的同一行调用 `cd`：

```just
foo:
  cd bar && pwd
```

另一种方法是使用 shebang 配方。shebang 配方的正文会被提取出来作为脚本运行，因此整个配方由同一个 shell 实例执行，于是某一行的 `cd` 会影响后面的行，就像在 shell 脚本中一样：

```just
foo:
  #!/usr/bin/env bash
  set -euxo pipefail
  cd bar
  pwd
```

### 禁用变更目录

`just` 默认在执行配方时把当前目录设置为包含
`justfile` 的目录。可以使用 `[no-cd]` 属性
<sup>1.9.0</sup>禁用这一行为。这样就可以创建使用
相对于调用目录的路径的配方，或者对当前目录
进行操作的配方。

例如，下面这个 `commit` 配方：

```just
[no-cd]
commit file:
  git add {{file}}
  git commit
```

可以用于相对于当前目录的路径，因为 `[no-cd]` 会阻止 `just` 在执行 `commit` 时改变当前目录。

注意，这不会影响 dotenv 文件的查找，也不会影响反引号表达式和 `shell()` 调用的工作目录。

组织结构
------------

### 导入

一个 `justfile` 可以通过 `import` 语句包含另一个 `justfile` 的内容。

如果你有下面这个 `justfile`：

```justfile
import 'foo/bar.just'

a: b
  @echo A
```

而 `foo/bar.just` 中有以下内容：

```just
b:
  @echo B
```

`foo/bar.just` 将被包含进 `justfile`，配方 `b` 也就被定义了：

```console
$ just b
B
$ just a
B
A
```

`import` 路径可以是绝对路径，也可以相对于包含它的那个 justfile 的位置。导入路径开头的 `~/` 会被替换为当前用户的主目录。

Justfile 对顺序并不敏感，因此被包含的文件可以引用在 `import` 语句之后定义的变量和配方。

被导入的文件本身也可以包含 `import`，它们会被递归处理。

`allow-duplicate-recipes` 和 `allow-duplicate-variables` 分别允许重复的配方和变量相互覆盖，而不是产生错误。

在同一个模块内，后面的定义会覆盖前面的定义：

```just
set allow-duplicate-recipes

foo:

foo:
  echo 'yes'
```

不过，一旦涉及 `import`，情况就变得复杂得多，也很难解释清楚。

层级更浅的定义总是覆盖层级更深的定义，所以顶层的配方会覆盖导入文件中的配方，而一个导入中的配方又会覆盖另一个导入中的配方——后者本身也导入了这些配方。

当两个重复的定义来自导入且处于同一层级时，先前导入的那个会覆盖后导入的那个。

这是因为 `just` 在处理导入时使用一个栈，按源码顺序把导入压入栈中，并总是先处理栈顶，因此较早的导入实际上由编译器在较晚的时候处理。

这肯定是一个 bug，但由于 `just` 有非常强的向后兼容性保证，而且我们竭尽全力不破坏任何人的 `justfile`，关于能否真正修复它的讨论，请参见 issue [#2540](https://github.com/casey/just/issues/2540)。

在 `import` 关键字后面加上 `?` 可以让导入变为可选的：

```just
import? 'foo/bar.just'
```

多次导入同一个源文件不算错误<sup>1.37.0</sup>。这允许导入多个 justfile，例如 `foo.just` 和 `bar.just`，它们都导入了一个包含共享配方的第三个 justfile，例如 `baz.just`，而不会因为重复导入 `baz.just` 而报错：

```justfile
# justfile
import 'foo.just'
import 'bar.just'
```

```justfile
# foo.just
import 'baz.just'
foo: baz
```

```justfile
# bar.just
import 'baz.just'
bar: baz
```

```just
# baz
baz:
```

#### Glob 导入

`glob` 关键字<sup>1.60.0</sup> 目前仍不稳定，可用于导入一个或多个文件：

```just
set unstable

import glob 'foo/*.just'
```

或者配合 `?` 导入零个或多个文件：

```just
set unstable

import? glob 'plugins/*.just'
```

Glob 模式相对于执行导入的那个文件所在的目录。

`*` 匹配零个或多个字符，但不包括 `/`。以 `*` 开头的路径分量不会匹配以 `.` 开头的路径分量。若要匹配以 `.` 开头的文件，请使用 `.*`。开头的 `~/` 会被展开。

在 glob 模式中，唯一允许的路径分隔符是 `/`，而字符 `?`、`[`、`]`、`{`、`}` 和 `\`，以及 `**`，都是保留的。

Glob 模式不会匹配非 Unicode 路径。

### 模块

`justfile` 可以使用 `mod` 语句声明模块<sup>1.19.0</sup>。

`mod` 语句在 `just`<sup>1.31.0</sup> 中稳定下来。

如果你有下面这个 `justfile`：

```justfile
mod bar

a:
  @echo A
```

而 `bar.just` 中有以下内容：

```just
b:
  @echo B
```

`bar.just` 将作为子模块被包含进 `justfile`。在一个子模块中定义的配方、别名和变量不能在另一个子模块中使用，而且每个模块使用各自的设置。

子模块中的配方可以像子命令一样调用：

```console
$ just bar b
B
```

也可以用路径语法：

```console
$ just bar::b
B
```

如果模块名为 `foo`，`just` 会在 `foo.just`、 `foo/mod.just`、`foo/justfile` 和 `foo/.justfile` 中查找模块文件。在后两种情况下，模块文件名的大小写任意。

模块语句也可以写成这样：

```justfile
mod foo 'PATH'
```

这样会从 `PATH` 加载模块的源文件，而不是从常规位置加载。`PATH` 开头的 `~/` 会被替换为当前用户的主目录。`PATH` 可以指向模块源文件本身，也可以指向一个包含模块源文件的目录，该模块源文件名为 `mod.just`、 `justfile` 或 `.justfile`。在后两种情况下，模块文件名的大小写任意。

每个模块都会加载环境文件，并遵循该模块的相关设置。父模块中的环境变量在子模块中可见。

没有 `[no-cd]` 属性的子模块配方运行时，工作目录会被设置为包含子模块源文件的目录。

即使从子模块配方中调用，`justfile()` 和 `justfile_directory()` 也会始终返回根 justfile 的路径以及包含它的目录。

在 `mod` 关键字后面加上 `?` 可以让模块变为可选的：

```just
mod? foo
```

可选模块缺少源文件不会产生错误。如果某个配方或别名直接或间接依赖于一个缺失的可选模块，它就会被禁用。尝试调用被禁用的配方或别名会报错，但其它未被禁用的配方仍然可以运行。<sup>1.52.0</sup>

没有源文件的可选模块之间不会冲突，所以你可以写多条同名但源文件路径不同的 `mod` 语句，只要最多只有一个源文件存在：

```just
mod? foo 'bar.just'
mod? foo 'baz.just'
```

可以给模块加上文档注释，它们会出现在 `--list` 输出中<sup>1.30.0</sup>：

```justfile
# foo 是一个很棒的模块！
mod foo
```

```console
$ just --list
Available recipes:
    foo ... # foo is a great module!
```

模块仍然缺少很多功能，比如引用其它模块中变量的能力。更多信息请参见[模块改进跟踪问题](https://github.com/casey/just/issues/2252)。

### 在其他目录下调用 `justfile`

如果传给 `just` 的第一个参数包含 `/`，那么会发生以下情况：

1. 参数在最后一个 `/` 处被分割。

2. 最后一个 `/` 之前的部分被视为一个目录。`just` 将从那里开始搜索 `justfile`，而不是在当前目录中。

3. 最后一个斜杠之后的部分被视为普通参数，如果为空则被忽略。

这看起来可能有点奇怪，但如果你想在子目录中的 `justfile` 里运行命令，它就很有用。

例如，如果你当前所在的目录包含一个名为 `foo` 的子目录，该子目录中包含一个带有配方 `build` 的 `justfile`，而 `build` 同时也是默认配方，那么以下写法都是等价的：

```console
(cd foo && just build)
just foo/build
just foo/
```

第一个之后的额外配方会在同一个 `justfile` 中查找。例如，下面两种写法是等价的：

```console
just foo/a b
(cd foo && just a b)
```

两者都会调用 `foo/justfile` 中的配方 `a` 和 `b`。

### 回退到父 `justfile`

如果在某个 `justfile` 中没有找到配方，并且设置了 `fallback` 设置， `just` 就会在父目录及其上级目录中查找 `justfile`，直到到达根目录。当 `just` 找到一个 `fallback` 设置为 `false` 或未设置的 `justfile` 时就会停止。

举个例子，假设当前目录包含下面这个 `justfile`：

```just
set fallback
foo:
  echo foo
```

而父目录包含下面这个 `justfile`：

```just
bar:
  echo bar
```

```console
$ just bar
Trying ../justfile
echo bar
bar
```

### 全局回退 justfile

可以通过 `--global-fallback-justfile <PATH>` 设置全局回退 justfile，也可以通过设置 `JUST_GLOBAL_FALLBACK_JUSTFILE` 环境变量来设置。

如果没有找到 justfile，或者回退查找没有成功，就改用全局回退 justfile。工作目录会被设置为当前项目的根目录，以是否存在 `.git` 之类的目录为准；如果没有这样的目录，则使用调用目录。全局回退 justfile 本身也可以使用 `set fallback`。

当传入 `--justfile`、`--global-justfile` 或 `--working-directory` 时，全局回退 justfile 会被忽略。

### 远程 justfile

如果你想在许多 `justfile` 中包含同一个 `mod` 或 `import` 源文件，又不想重复它，可以使用可选的 `mod` 或 `import`，并配一个用来获取模块源码的配方：

```just
import? 'foo.just'

fetch:
  curl https://raw.githubusercontent.com/casey/just/master/justfile > foo.just
```

对于上面这个 `justfile`，运行 `just fetch` 之后， `foo.just` 中的配方就可以使用了。

### 全局和用户 `justfile`

如果你想让一些配方在任何地方都能使用，有几个选择。

#### 全局 justfile

`just --global-justfile`（简写为 `just -g`）会按以下顺序搜索 justfile：

- `$XDG_CONFIG_HOME/just/justfile`
- `$HOME/.config/just/justfile`
- `$HOME/justfile`
- `$HOME/.justfile`

你可以把许多项目都会用到的配方放进全局 justfile，这样就能从任意目录方便地调用它们。

#### 用户 justfile 提示

你也可以采用下面的一些工作流。这些提示假设你已经在 `~/.user.justfile` 处创建了一个 `justfile`，当然你也可以把这个 `justfile` 放在系统上任何方便的位置。

##### 配方别名

如果你想按名称调用 `~/.user.justfile` 中的配方，并且不介意为每个配方创建一个别名，可以把下面的内容添加到你的 shell 的初始化脚本中：

```console
for recipe in `just --justfile ~/.user.justfile --summary`; do
  alias $recipe="just --justfile ~/.user.justfile --working-directory . $recipe"
done
```

现在，如果你在 `~/.user.justfile` 中有一个名为 `foo` 的配方，只需在命令行输入 `foo` 就能运行它。

我花了太长时间才意识到可以这样创建配方别名。尽管醒悟得太迟，我还是很高兴为你带来这项 `justfile` 技术的重大进步。

##### 别名转发

如果你不想为每个配方都创建别名，可以只创建一个别名：

```console
alias .j='just --justfile ~/.user.justfile --working-directory .'
```

现在，如果你在 `~/.user.justfile` 中有一个名为 `foo` 的配方，只需在命令行输入 `.j foo` 就能运行它。

我敢肯定其实没人真的用这个功能，但它确实存在。

¯\\\_(ツ)\_/¯

##### 定制化

你可以通过额外的选项来定制上面的别名。例如，如果你更希望让 `justfile` 中的配方在你的主目录中运行，而不是在当前目录中运行：

```console
alias .j='just --justfile ~/.user.justfile --working-directory ~'
```

### Markdown `justfile`

如果传给 `--justfile` 的参数以 `.md` 结尾，`just` 会提取其中未缩进的 `just` 围栏代码块的内容，并把它们写入临时目录中的一个 `justfile`<sup>1.53.0</sup>：

````markdown
# 项目

构建项目：

```just
build:
  echo Building…
```
````

```console
$ just --justfile README.md build
echo Building…
Building…
```

### Just 脚本

只要在 `justfile` 顶部加一行 shebang 并使其可执行， `just` 就可以作为脚本的解释器来使用：

```console
$ cat > script <<EOF
#!/usr/bin/env just --justfile

foo:
  echo foo
EOF
$ chmod +x script
$ ./script foo
echo foo
foo
```

当执行带 shebang 的脚本时，系统会把脚本路径作为参数传给 shebang 中的命令。所以，对于 `#!/usr/bin/env just --justfile` 这样的 shebang，实际执行的命令是 `/usr/bin/env just --justfile PATH_TO_SCRIPT`。

使用上面这个 shebang 时，`just` 会把工作目录改为脚本所在的位置。如果你更希望工作目录保持不变，请使用 `#!/usr/bin/env just --working-directory . --justfile`。

注意：不同操作系统对 shebang 行的分割处理并不一致。前面的例子只在 macOS 上测试过。在 Linux 上，你可能需要给 `env` 传入 `-S` 标志：

```just
#!/usr/bin/env -S just --justfile

default:
  echo foo
```

### 隐藏 `justfile`

`just` 会查找名为 `justfile` 和 `.justfile` 的 `justfile`，
因此可以用它来隐藏 `justfile`。

命令行
------------

### 列出可用的配方

可以用 `just --list` 按字母顺序列出配方：

```console
$ just --list
Available recipes:
    build
    test
    deploy
    lint
```

[子模块](#模块)中的配方可以用 `just --list PATH` 列出，其中 `PATH` 是以空格或 `::` 分隔的模块路径：

```
$ cat justfile
mod foo
$ cat foo.just
mod bar
$ cat bar.just
baz:
$ just --list foo bar
Available recipes:
    baz
$ just --list foo::bar
Available recipes:
    baz
```

`just --summary` 更简洁：

```console
$ just --summary
build test deploy lint
```

传入 `--unsorted` 可以按配方在 `justfile` 中出现的顺序打印：

```just
test:
  echo 'Testing!'

build:
  echo 'Building!'
```

```console
$ just --list --unsorted
Available recipes:
    test
    build
```

```console
$ just --summary --unsorted
test build
```

如果你希望 `just` 默认列出 `justfile` 中的配方，请设置 `default-list`<sup>1.52.0</sup>：

```just
set default-list := true
```

该设置按模块生效，因此调用启用了 `default-list` 的模块路径时，列出的是该模块的配方。

你也可以设置环境变量 `JUST_DEFAULT_LIST=true` 或传入 `--default-list`<sup>1.52.0</sup>，让 `just` 默认列出配方。

标题文字可以用 `--list-heading` 自定义：

```console
$ just --list --list-heading $'Cool stuff…\n'
Cool stuff…
    test
    build
```

缩进可以用 `--list-prefix` 自定义：

```console
$ just --list --list-prefix ····
Available recipes:
····test
····build
```

`--list-heading` 的参数会同时替换标题本身和其后的换行符，因此非空时应包含换行符。这样设计是为了让你可以传入空字符串，完全去掉标题行：

```console
$ just --list --list-heading ''
    test
    build
```

### 调用多个配方

可以在命令行一次调用多个配方：

```just
build:
  make web

serve:
  python3 -m http.server -d out 8000
```

```console
$ just build serve
make web
python3 -m http.server -d out 8000
```

请注意，带参数的配方会吞掉参数，即使这些参数与其他配方的名字相同：

```just
build project:
  make {{project}}

serve:
  python3 -m http.server -d out 8000
```

```console
$ just build serve
make: *** No rule to make target `serve'.  Stop.
```

可以用 `--one` 标志把命令行调用限制为单个配方：

```console
$ just --one build serve
error: Expected 1 command-line recipe invocation but found 2.
```

### 从命令行设置变量

变量可以从命令行覆盖。

```just
os := "linux"

test: build
  ./test --test {{os}}

build:
  ./build {{os}}
```

```console
$ just
./build linux
./test --test linux
```

可以在配方之前传入任意多个 `NAME=VALUE` 形式的参数：

```console
$ just os=plan9
./build plan9
./test --test plan9
```

或者使用 `--set` 标志：

```console
$ just --set os bsd
./build bsd
./test --test bsd
```

子模块中的变量可以用到该变量的 `::` 分隔路径来覆盖。名为 `foo` 的子模块中名为 `bar` 的变量，可以用 `foo::bar=VALUE` 或 `--set foo::bar VALUE` 覆盖。

### 命令行选项

`just` 支持若干有用的命令行选项，用于列出、导出和调试配方与变量：

```console
$ just --list
Available recipes:
  js
  perl
  polyglot
  python
  ruby
$ just --show perl
perl:
  #!/usr/bin/env perl
  print "Larry Wall says Hi!\n";
$ just --show polyglot
polyglot: python js perl sh ruby
```

#### 用环境变量设置命令行选项

一些命令行选项可以通过环境变量设置

例如，不稳定特性既可以用 `--unstable` 标志启用：

```console
just --unstable
```

也可以通过设置 `JUST_UNSTABLE` 环境变量启用：

```console
export JUST_UNSTABLE=1
just
```

由于环境变量会被子进程继承，用环境变量设置的命令行选项会被 `just` 的递归调用继承，而用参数设置的命令行选项则不会。

哪些选项可以用环境变量设置，请查阅 `just --help`。

### 用交互式选择器选择要运行的配方

`--choose` 子命令会让 `just` 调用一个选择器来选择要运行的配方。选择器应当从标准输入读取包含配方名的行，并把其中一个或多个名字以空格分隔输出到标准输出。

由于目前没有办法用 `--choose` 运行需要参数的配方，这类配方不会交给选择器。私有配方和别名同样会被跳过。

可以用 `--chooser` 标志覆盖选择器。如果没有指定 `--chooser`，`just` 会先检查是否设置了 `$JUST_CHOOSER`。如果没有设置，选择器默认为 `fzf`，一个流行的模糊查找器。

可以给选择器带上参数，例如 `fzf --exact`。

选择器的调用方式与配方行相同。例如，选择器是 `fzf` 时，会以 `sh -cu 'fzf'` 的方式调用；如果覆盖了 shell 或 shell 参数，选择器的调用也会遵循这些覆盖。

如果你希望 `just` 默认用选择器来选择配方，可以把下面这行作为默认配方：

```just
default:
  @just --choose
```

### 配方的运行确认

`just` 通常会执行所有配方，除非出现错误。`[confirm]` 属性<sup>1.17.0</sup>允许配方在运行前要求在终端中确认。给 `just` 传入 `--yes` 可以覆盖这一点，它会自动确认所有带该属性的配方。

依赖需要确认的配方的配方，在所依赖的配方未被确认时不会运行；同样，排在任何需要确认的配方之后的配方也不会运行。

```just
[confirm]
delete-all:
  rm -rf *
```

#### 自定义确认提示

默认的确认提示可以用 `[confirm(PROMPT)]`<sup>1.23.0</sup>覆盖：

```just
[confirm("Are you sure you want to delete everything?")]
delete-everything:
  rm -rf *
```

确认提示也可以是一个表达式<sup>1.49.0</sup>，其中可以引用赋值或配方参数：

```just
[confirm("Deploy to " + env + "?")]
deploy env:
  echo 'Deploying to {{env}}...'
```

### 时间戳

`just` 可以在每条配方命令前打印时间戳：

```just
recipe:
  echo one
  sleep 2
  echo two
```

```
$ just --timestamp recipe
[07:28:46] echo one
one
[07:28:46] sleep 2
[07:28:48] echo two
two
```

默认时间戳格式为 `HH:MM:SS`，可以用 `--timestamp-format` 更改格式：

```
$ just --timestamp recipe --timestamp-format '%H:%M:%S%.3f %z'
[07:32:11.349 +0000] echo one
one
[07:32:11.350 +0000] sleep 2
[07:32:13.352 +0000] echo two
two
```

`--timestamp-format` 的参数是一个 `strftime` 风格的格式字符串，详见 [`chrono` 库文档](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) 中的说明。

`[timestamp]` 属性<sup>1.58.0</sup>可以为特定配方启用时间戳：

```just
[timestamp]
foo:
  echo hello
```

```
$ just foo
[07:28:46] echo hello
hello
```

也可以在属性中包含格式字符串：

```just
[timestamp('%H:%M:%S%.3f')]
foo:
  echo hello
```

```
$ just foo
[07:28:46.487] echo hello
hello
```

### 信号处理

[信号](https://en.wikipedia.org/wiki/Signal_(IPC))是发送给正在运行的程序、用于触发特定行为的消息。例如，在终端中按下 `ctrl-c` 时，`SIGINT` 会发送给前台进程组中的所有进程。

`just` 会在收到信号请求时尝试退出，但也尽量避免留下仍在运行的子进程，这两个目标之间有些冲突。

如果 `just` 退出时留下了子进程，用户除了用 `ps aux | grep` 找出这些子进程再手动 `kill` 掉之外别无他法，这是一项繁琐的工作。

#### 致命信号

当用户关闭终端、输入 `ctrl-c` 或输入 `ctrl-\` 时，会分别产生 `SIGHUP`、`SIGINT` 和 `SIGQUIT`，并发送给前台进程组中的所有进程。

`SIGTERM` 是 `kill` 命令默认发送的信号，只会被送达它所针对的那个进程。

当没有子进程在运行时，`just` 收到上述任一信号都会立即退出。

当子进程_确实_在运行时，`just` 会等待它结束，以免把它留在后台。

此外，在收到 `SIGTERM` 时，`just` 会把 `SIGTERM` 转发给正在运行的子进程<sup>1.41.0</sup>，因为与其他致命信号不同，`SIGTERM` 很可能是单独发给 `just` 的。

无论 `just` 收到致命信号之后子进程是否成功结束，`just` 都会停止执行。

#### 继续执行

`[continue]`<sup>1.54.0</sup>属性可以让 `just` 在收到致命信号后仍然继续执行，只要它正在运行的子进程成功退出。

不带参数时，`[continue]` 处理 `SIGINT`（`ctrl-c`），因此仍可以用 `SIGQUIT`（`ctrl-\`）停止执行。

带参数时，可以显式指定要处理的一个或多个信号，例如 `"SIGHUP"`、 `"SIGINT"` 和 `"SIGQUIT"`。

在下面的例子中，如果 `main.py` 捕获 `SIGINT` 并成功退出，`cleanup` 仍会运行，`just` 也会成功退出：

```just
[continue]
test: && cleanup
  python3 main.py

cleanup:
  echo cleanup
```

#### `SIGINFO`

`SIGINFO` 会在用户于源自 [BSD](https://en.wikipedia.org/wiki/Berkeley_Software_Distribution)的操作系统（包括 macOS）上输入 `ctrl-t` 时，发送给前台进程组中的所有进程，但在 Linux 上并非如此。

`just` 的响应方式是打印所有子进程的进程 ID 和命令列表<sup>1.41.0</sup>。

#### Windows

在 Windows 上，用户输入 `ctrl-c` 时，`just` 的行为等同于收到了 `SIGINT`。其他信号不受支持。

### Shell 补全脚本

Bash、Elvish、Fish、Nushell、PowerShell 和 Zsh 的 Shell 补全脚本可以在 [发布归档](https://github.com/casey/just/releases)中获取。

`just` 二进制文件也可以在运行时用 `just --completions SHELL` 生成同样的补全脚本：

```console
just --completions bash > just
```

#### Bash

推荐的做法是使用 `bash-completion` 包来惰性加载补全脚本：

```bash
mkdir -p ~/.local/share/bash-completion/completions
just --completions bash > ~/.local/share/bash-completion/completions/just
```

如果没有安装 `bash-completion`，你可以在 `.bashrc` 中 source 补全脚本：

```bash
source <(just --completions bash)
```

如果你用了 `alias j=just` 这样的别名，惰性加载时也应当把补全脚本保存为 `j`：

```bash
just --completions bash > ~/.local/share/bash-completion/completions/j
```

或者不用惰性加载，在 `.bashrc` 中 source 补全脚本之后添加这一行：

```bash
complete -F _clap_complete_just -o bashdefault -o default j
```

#### Elvish

在你的 `rc.elv` 中：

```elvish
set edit:completion:arg-completer[just] = { |@args|
  eval (just --completions elvish | slurp)
  set @result = (edit:completion:arg-completer[just] $@args)
  put $@result
}
```

#### Fish

把补全脚本保存到 completions 目录即可惰性加载：

```fish
mkdir -p ~/.config/fish/completions
just --completions fish > ~/.config/fish/completions/just.fish
```

#### Nushell

先保存补全脚本：

```nu
just --completions nushell | save -f ($nu.default-config-dir | path join just.nu)
```

然后在 `config.nu` 中：

```nu
source just.nu
```

#### PowerShell

在你的 PowerShell `$PROFILE` 中：

```powershell
just --completions powershell | Out-String | Invoke-Expression
```

#### Zsh

先保存补全脚本：

```zsh
mkdir -p ~/.zsh/completions
just --completions zsh > ~/.zsh/completions/_just
```

然后在你的 `.zshrc` 中：

```zsh
fpath=(~/.zsh/completions $fpath)
autoload -U compinit
compinit
```

### 手册页

`just` 可以用 `just --man` 打印自己的手册页。手册页用 [`roff`](https://en.wikipedia.org/wiki/Roff_%28software%29) 编写，这是一种历史悠久的标记语言，也是 Unix 最早的实际应用之一。如果你安装了 [`groff`](https://www.gnu.org/software/groff/)，可以用 `just --man | groff -mandoc -Tascii | less` 查看手册页。

### 格式化与导出 `justfile`

每个 `justfile` 在空白和换行方面都有一种规范格式。

你可以用 `--fmt` 标志用规范格式的版本覆盖当前 justfile：

```console
$ cat justfile
# 很多空行





some-recipe:
  echo "foo"
$ just --fmt
$ cat justfile
# 很多空行

some-recipe:
    echo "foo"
```

当 `justfile` 通过 `--justfile -` 从标准输入读取，或从 markdown 文件中提取时，`--fmt` 会把格式化后的 `justfile` 打印到标准输出。

注意，格式化的行为不受任何向后兼容性保证，可能会不时发生变化。

配方体默认缩进四个空格。可以用 `--indentation` 命令行选项、`JUST_INDENTATION` 环境变量或 `indentation` 设置来更改：

```just
set indentation := "  "
```

执行 `just --fmt --check` 会以检查模式运行 `--fmt`。`just` 不会覆盖 `justfile`：格式正确时以退出码 0 退出，格式不正确时以退出码 1 退出并打印差异。

你可以用 `--dump` 命令把格式化后的 `justfile` 输出到标准输出：

```console
just --dump > formatted-justfile
```

`--dump` 命令还可以配合 `--dump-format json` 使用，打印 `justfile` 的 JSON 表示。

定界符（如 `[]` 和 `()`）内部的注释会被忽略。<sup>1.60.0</sup> 不过格式化工具并不会保留它们。为了避免注释被悄悄丢弃，如果 justfile 中存在格式化工具无法保留的注释，格式化工具会返回错误。

除当前 justfile 之外的其他文件，可以通过把它们作为参数传给 `--fmt-files`<sup>1.60.0</sup>来格式化：

```console
$ just --fmt-files foo bar
wrote justfile to `foo`
wrote justfile to `bar`
```

缓存配方
--------------

`just` 如果在缓存中找到与本次调用匹配的条目，就会跳过带 `[cache]` 属性<sup>1.54.0</sup>的配方。 `[cache]` 属性只能用于脚本配方，目前仍不稳定。

例如，如果 `image.png` 和 `image.jpg` 的内容以及 `convert -version` 的输出自上次运行以来都没有变化，下面的配方就会被跳过：

```just
set unstable

[script]
[cache(inputs = "image.png", outputs = "image.jpg", extra = `convert -version`)]
convert:
  convert image.png image.jpg
```

与 `just` 的许多其他特性（希望它们都经过了深思熟虑、对用户友好）不同，缓存配方天生脆弱。在依赖它们之前，务必了解它们的局限。请完整阅读本节，包括下面这些善意的提醒。

### 善意的提醒

`just` 会欣然跳过缓存配方，但你有责任确保这样做是安全的，并确保缓存键的内容足以刻画配方调用，让缓存这件事本身说得通。

尤其是，关于配方运行环境的许多细节并没有被缓存键捕获。

这些细节包括时间、未列出的输入和输出文件、系统二进制文件、操作系统版本、数据库、网络上的系统、DNS，以及其他所有可能改变计算机程序执行方式的其他东西。

试图基于 `just` 所用的这类粗糙启发式规则来跳过执行，有一段漫长而不光彩的历史。不过，它确实是一个极其方便且强大的工具，提供它是希望你觉得它有用。

### 实现

缓存是一个名为 `.justcache` 的目录，与 `justfile` 并列存放，不应提交到版本控制系统。它包含以 `HASH.json` 命名的缓存条目，其中 `HASH` 是序列化后的缓存键 JSON 对象的 BLAKE3 哈希值。

缓存键对象的键包括：

- `body`：求值后的配方体
- `environment`：环境变量名到值的映射
- `executor`：脚本解释器或 shebang
- `extension`：脚本文件扩展名
- `extra`：用户提供的值
- `inputs`：文件路径到内容哈希的映射
- `positional`：位置参数
- `recipe`：被调用配方的 `::` 分隔模块路径
- `working_directory`：当前工作目录

除 `extra` 和 `inputs` 外，所有键都是自动填充的。

被调用配方的缓存键对象可以用 `just -vv` 打印到标准错误。

`environment` 中包含的环境变量可以用 `[cache(environment = EXPRESSION)]`<sup>1.59.0</sup>控制。

`extra` 的值可以用 `[cache(extra = EXPRESSION)]` 提供，其中 `EXPRESSION` 是一个任意表达式，求值时配方参数在作用域内。`extra` 的值发生变化会导致缓存未命中。

在 `just` 运行缓存配方之前，它会创建缓存键、对它求哈希，然后查找对应的缓存条目。

如果缓存条目非空，且条目中的输出与当前状态匹配，它就跳过这次调用。否则它会执行这次调用，并写入一个包含以下键的 JSON 对象：

- `outputs`：输出路径到状态的映射
- `recipe`：配方路径

缓存条目会加文件锁，因此多个 `just` 进程并发执行缓存配方是安全的。如果两个进程用相同的缓存键运行同一次配方调用，第一个会获取锁、运行配方、写入缓存条目，然后释放锁。第二个会阻塞等待第一个释放锁，然后发现该条目非空且条目中的输出与当前状态匹配，于是跳过这次调用。

可以用 `--no-cache` 标志完全绕过缓存。

### 清除缓存

配方缓存存放在名为 `.justcache` 的目录中，与 `justfile` 并列。删除它就会清空缓存。

也可以用 `just --clean` 清除缓存，它可以选择性地清除缓存条目：

```sh
# 清除所有缓存条目
just --clean

# 清除配方 `foo` 的缓存条目
just --clean foo

# 清除子模块 `bar` 中配方 `baz` 的缓存条目
just --clean bar baz

# 清除子模块 `bar` 中所有配方的缓存条目
just --clean bar

# 清除子模块 `bar::bob` 中所有配方的缓存条目
just --clean bar bob

# 也可以使用 `::` 分隔的路径
just --clean bar::bob
```

### 添加和移除环境变量

默认情况下，在 `justfile` 中导出或取消导出的环境变量会包含在缓存键中，而在 `justfile` 之外导出并被 `just` 继承的环境变量则不包含在内。

可以用 `[cache(environment = EXPRESSION)]`<sup>1.59.0</sup>把环境变量添加到缓存键中或从中移除。

在下面的例子中，环境变量 `foo` 不会包含在缓存键中，而 `PATH` 会：

```just
set unstable
set lists

export foo := 'bar'

[script]
[cache(environment = ['PATH'])]
build:
  cc lib.c main.c -o main
```

### 输入文件

可以用 `[cache(inputs = FILES)]` 提供输入文件，其中 `FILES` 是一个表达式，求值时配方参数在作用域内，其求值结果是路径。路径可以是绝对路径，也可以相对于配方的工作目录。

每个输入文件都用 BLAKE3 求哈希，并加入 `inputs` 缓存键，后者是一个路径到哈希的映射。

输入文件内容的任何变化都会改变缓存键，导致下次调用未命中缓存并重新运行。

缺失的输入和指向目录的路径都是错误。

在下面的例子中，如果 `lib.c` 或 `main.c` 发生变化，`build` 配方就会重新运行：

```just
set unstable
set lists

[script]
[cache(inputs = ["lib.c", "main.c"])]
build:
  cc lib.c main.c -o main
```

### 输出文件

可以用 `[cache(outputs = FILES)]` 提供输出文件，其中 `FILES` 是一个表达式，求值时配方参数在作用域内，其求值结果是路径。路径可以是绝对路径，也可以相对于配方的工作目录。

一次调用结束后，输出的当前状态会被记录在该次调用的缓存条目中。这包括它们是文件还是目录，以及对于文件，其内容的 BLAKE3 哈希值。

所有输出都必须存在且与缓存条目中记录的状态匹配，这次调用才会被跳过；并且在一次调用成功运行之后，若有任何输出不存在，就是错误。

在下面的例子中，只要 `main` 缺失或被修改，`build` 就会重新运行；如果运行时没有产出 `main`，就会报错：

```just
set unstable
set lists

[script]
[cache(inputs = ["lib.c", "main.c"], outputs = "main")]
build:
  cc lib.c main.c -o main

clean:
  rm -f main
```

这就强制 `build` 在 `main` 被 `clean` 删除后重新运行。

参考
---------

### 属性

配方、`mod` 语句和别名可以用属性标注，这些属性会改变它们的行为。

| 名称 | 类型 | 说明 |
| ------ | ------ | ------------- |
| `[arg(ARG, help="HELP")]`<sup>1.46.0</sup> | recipe | 在用法消息中为参数 `ARG` 打印帮助字符串 `HELP`。可以是常量表达式<sup>1.55.0</sup>。 |
| `[arg(ARG, long="LONG")]`<sup>1.46.0</sup> | recipe | 要求参数 `ARG` 的值必须以 `--LONG` 选项的形式传入。如果该参数是可变参数，该选项可以重复使用<sup>1.55.0master</sup>。 |
| `[arg(ARG, max="MAX")]`<sup>1.56.0</sup> | recipe | 允许最多向参数 `ARG` 传入 `MAX` 个值。需要 `multiple` 或可变参数。 |
| `[arg(ARG, min="MIN")]`<sup>1.56.0</sup> | recipe | 要求至少向参数 `ARG` 传入 `MIN` 个值。需要 `multiple` 或可变参数。 |
| `[arg(ARG, pattern="PATTERN")]`<sup>1.45.0</sup> | recipe | 要求参数 `ARG` 的值必须匹配正则表达式 `PATTERN`。可以是常量表达式<sup>1.55.0</sup>。 |
| `[arg(ARG, short="S")]`<sup>1.46.0</sup> | recipe | 要求参数 `ARG` 的值必须以短选项 `-S` 的形式传入。如果该参数是可变参数，该选项可以重复使用<sup>1.55.0master</sup>。 |
| `[arg(ARG, value=VALUE)]`<sup>1.46.0</sup> | recipe | 使选项 `ARG` 成为一个不取值的标志。 |
| `[cache]`<sup>1.54.0</sup> | recipe | 当缓存中存在匹配的条目时，跳过配方调用。详见[缓存配方](#缓存配方)。目前不稳定。 |
| `[confirm(PROMPT)]`<sup>1.23.0</sup> | recipe | 使用自定义提示语，在执行配方前要求确认。 |
| `[confirm]`<sup>1.17.0</sup> | recipe | 在执行配方前要求确认。 |
| `[continue(SIGNALS)]`<sup>1.54.0</sup> | recipe | 如果命令被 `SIGNALS` 中的任一信号中断，则继续正常执行并成功退出。默认为 `SIGINT`。 |
| `[default]`<sup>1.43.0</sup> | recipe | 将该配方用作模块的默认配方。 |
| `[doc(DOC)]`<sup>1.27.0</sup> | module, recipe | 将配方或模块的[文档注释](#文档注释)设为 `DOC`。可以是常量表达式<sup>1.56.0</sup>。 |
| `[dotenv(path=PATH)]`<sup>1.60.0</sup> | recipe | 从路径 `PATH` 处的 dotenv 文件加载环境变量。 |
| `[dragonfly]`<sup>1.47.0</sup> | any<sup>1.56.0</sup> | 在 DragonFly BSD 上启用该项。 |
| `[env(NAME, VALUE)]` <sup>1.47.0</sup> | recipe | 为配方把环境变量 `NAME` 设为 `VALUE`。`NAME` 和 `VALUE` 可以是表达式<sup>1.51.0</sup>。 |
| `[extension(EXT)]`<sup>1.32.0</sup> | recipe | 将 shebang 配方脚本的文件扩展名设为 `EXT`。如果需要带点的扩展名，`EXT` 中应包含该点。 |
| `[exit-message]`<sup>1.39.0</sup> | recipe | 无论是否设置了 `set no-exit-message`，配方失败时都打印错误消息。 |
| `[freebsd]`<sup>1.47.0</sup> | any<sup>1.56.0</sup> | 在 FreeBSD 上启用该项。 |
| `[group(NAME)]`<sup>1.27.0</sup> | module, recipe | 将配方或模块放入[分组](#分组) `NAME`。 |
| `[android]`<sup>1.50.0</sup> | any<sup>1.56.0</sup> | 在 Android 上启用该项。 |
| `[linux]`<sup>1.8.0</sup> | any<sup>1.56.0</sup> | 在 Linux 上启用该项。 |
| `[macos]`<sup>1.8.0</sup> | any<sup>1.56.0</sup> | 在 macOS 上启用该项。 |
| `[metadata(METADATA)]`<sup>1.42.0</sup> | recipe | 为配方附加 `METADATA`。 |
| `[netbsd]`<sup>1.47.0</sup> | any<sup>1.56.0</sup> | 在 NetBSD 上启用该项。 |
| `[no-cd]`<sup>1.9.0</sup> | recipe | 执行配方前不切换目录。 |
| `[no-exit-message]`<sup>1.7.0</sup> | recipe | 配方失败时不打印错误消息。 |
| `[no-quiet]`<sup>1.23.0</sup> | recipe | 覆盖全局的 quiet 配方，始终回显该配方。 |
| `[openbsd]`<sup>1.38.0</sup> | any<sup>1.56.0</sup> | 在 OpenBSD 上启用该项。 |
| `[parallel]`<sup>1.42.0</sup> | recipe | 并行运行该配方的依赖。 |
| `[positional-arguments]`<sup>1.29.0</sup> | recipe | 为该配方启用[位置参数](#位置参数)。 |
| `[private]`<sup>1.10.0</sup> | alias, recipe | 将配方、别名或变量设为私有。参见[私有配方](#私有配方)。 |
| `[script(COMMAND)]`<sup>1.32.0</sup> | recipe | 将配方作为由 `COMMAND` 解释的脚本执行。更多细节参见[脚本配方](#脚本配方)。 |
| `[script]`<sup>1.33.0</sup> | recipe | 将配方作为脚本执行。更多细节参见[脚本配方](#脚本配方)。 |
| `[shell]`<sup>1.52.0</sup> | recipe | 将配方作为 shell 配方执行，覆盖 `set default-script`。 |
| `[timestamp(FORMAT)]`<sup>1.58.0</sup> | recipe | 以格式 `FORMAT` 打印命令时间戳。`FORMAT` 可以是表达式。 |
| `[timestamp]`<sup>1.58.0</sup> | recipe | 打印命令时间戳。 |
| `[unix]`<sup>1.8.0</sup> | any<sup>1.56.0</sup> | 在类 Unix 系统上启用该项。（包括 macOS） |
| `[windows]`<sup>1.8.0</sup> | any<sup>1.56.0</sup> | 在 Windows 上启用该项。 |
| `[working-directory(PATH)]`<sup>1.38.0</sup> | recipe | 设置配方的工作目录。`PATH` 可以是表达式<sup>1.51.0</sup>，其值可以是相对路径或绝对路径。如果是相对路径，则相对于默认工作目录解析。 |

一个配方可以有多个属性，可以分行书写：

```just
[no-cd]
[private]
foo:
    echo "foo"
```

也可以用逗号分隔写在同一行<sup>1.14.0</sup>：

```just
[no-cd, private]
foo:
    echo "foo"
```

带单个参数的属性可以用冒号书写：

```just
[group: 'bar']
foo:
```

### 设置

设置控制解析和执行方式。每项设置在 `justfile` 中的任何位置最多只能指定一次。

例如：

```just
set shell := ["zsh", "-cu"]

foo:
  # 这一行将作为 `zsh -cu 'ls **/*.txt'` 运行
  ls **/*.txt
```

#### 设置一览表

| 名称 | 取值类型 | 默认值 | 说明 |
| ------ | ------- | --------- | ------------- |
| `allow-duplicate-recipes` | boolean | `false` | 允许 `justfile` 中靠后出现的配方覆盖同名的靠前配方。 |
| `allow-duplicate-variables` | boolean | `false` | 允许 `justfile` 中靠后出现的变量覆盖同名的靠前变量。 |
| `default-list` | boolean | `false` | 列出配方，而不是运行默认配方。 |
| `default-script`<sup>1.52.0</sup> | boolean | `false` | 默认以脚本而不是 shell 的形式运行配方。 |
| `dotenv-command`<sup>1.54.0</sup> | string | - | 运行一条命令，并将其输出作为环境文件加载。 |
| `dotenv-filename` | string | - | 如果存在，则加载一个自定义名称的 `.env` 文件。 |
| `dotenv-load` | boolean | `false` | 如果存在，则加载 `.env` 文件。 |
| `dotenv-override` | boolean | `false` | 用 `.env` 文件中的值覆盖已有的环境变量。 |
| `dotenv-path` | string | - | 从自定义路径加载 `.env` 文件，如果不存在则报错。覆盖 `dotenv-filename`。 |
| `dotenv-required` | boolean | `false` | 找不到 `.env` 文件时报错。 |
| `dry-run`<sup>1.60.0</sup> | string | `"all"` | 使用 `--dry-run` 调用时要跳过哪些内容。`"all"` 跳过配方主体、反引号、`shell()` 和 `dotenv-command`。`"recipes"` 只跳过配方主体。 |
| `export` | boolean | `false` | 将所有变量导出为环境变量。 |
| `fallback` | boolean | `false` | 如果在命令行上找不到第一个配方，就在父目录中搜索 `justfile`。 |
| `guards`<sup>1.47.0</sup> | boolean | `false` | 在配方行上启用 `?` 守卫标记。参见[标记](#符号)。 |
| `ignore-comments` | boolean | `false` | 忽略以 `#` 开头的 shell 配方行。不适用于脚本配方。 |
| `indentation`<sup>1.56.0</sup> | string | - | 设置用 `--fmt` 或 `--dump` 格式化时使用的配方主体缩进。 |
| `lazy`<sup>1.47.0</sup> | boolean | `false` | 不对未使用的变量求值。 |
| `lists`<sup>1.53.0</sup> | boolean | `false` | 取值可以是字符串列表，而不是单个字符串。目前不稳定。 |
| `minimum-version`<sup>1.55.0</sup> | string | - | 如果 `just` 的版本早于 `minimum-version` 则报错。接受形如 `MAJOR.MINOR.PATCH` 的字符串，例如 `"1.55.0"`。 |
| `no-cd`<sup>1.51.0</sup> | boolean | `false` | 通过配方属性执行配方时不切换目录。 |
| `no-exit-message`<sup>1.39.0</sup> | boolean | `false` | 配方失败时不打印退出消息。 |
| `positional-arguments` | boolean | `false` | 传入位置参数。 |
| `quiet` | boolean | `false` | 执行前不回显配方行。 |
| `script-interpreter`<sup>1.33.0</sup> | `[COMMAND, ARGS…]` | `['sh', '-eu']` | 设置用于调用带有空 `[script]` 属性的配方的命令。 |
| `shell` | `[COMMAND, ARGS…]` | - | 设置用于调用配方和求值反引号的命令。 |
| `tempdir` | string | - | 在 `tempdir` 中创建临时目录，而不是系统的默认临时目录。 |
| `unstable`<sup>1.31.0</sup> | boolean | `false` | 启用不稳定特性。 |
| `windows-powershell` | boolean | `false` | 在 Windows 上使用 PowerShell 作为默认 shell。（已弃用。请在 `set shell` 上使用 `[windows]` 属性。） |
| `windows-shell` | `[COMMAND, ARGS…]` | - | 设置用于调用配方和求值反引号的命令。（已弃用。请在 `set shell` 上使用 `[windows]` 属性。） |
| `working-directory`<sup>1.33.0</sup> | string | - | 设置配方和反引号的工作目录，相对于默认工作目录。 |

布尔设置可以这样写：

```justfile
set NAME
```

等价于：

```justfile
set NAME := true
```

非布尔设置既可以设置为字符串，也可以设置为表达式<sup>1.46.0</sup>。

但是，由于设置会影响反引号和许多函数的行为，这些表达式不能包含反引号或函数调用，无论是直接包含还是通过引用间接包含。

### 函数

#### 系统信息

- `arch()` — 指令集架构。可能的值为：`"aarch64"`、 `"arm"`、`"asmjs"`、`"hexagon"`、`"mips"`、`"msp430"`、`"powerpc"`、 `"powerpc64"`、`"s390x"`、`"sparc"`、`"wasm32"`、`"x86"`、`"x86_64"`，以及 `"xcore"`。
- `num_cpus()`<sup>1.15.0</sup> — 逻辑 CPU 的数量。
- `os()` — 操作系统。可能的值为：`"android"`、`"bitrig"`、 `"dragonfly"`、`"emscripten"`、`"freebsd"`、`"haiku"`、`"ios"`、`"linux"`、 `"macos"`、`"netbsd"`、`"openbsd"`、`"solaris"`，以及 `"windows"`。
- `os_family()` — 操作系统家族；可能的值为：`"unix"` 和 `"windows"`。

例如：

```just
system-info:
  @echo "This is an {{arch()}} machine."
```

```console
$ just system-info
This is an x86_64 machine.
```

`os_family()` 函数可以用来创建能在各种操作系统上运行的跨平台 `justfile`。示例参见 [cross-platform.just](https://github.com/casey/just/blob/master/examples/cross-platform.just) 文件。

#### 外部命令

- `shell(command, args...)`<sup>1.27.0</sup> 返回 shell 脚本 `command` 在零个或多个位置参数 `args` 下的标准输出。用于解释 `command` 的 shell 与用于求值配方行的 shell 相同，并且可以通过 `set shell := […]` 更改。

  `command` 作为第一个参数传入，因此如果命令是 `'echo $@'`，在默认的 shell 命令 `sh -cu` 以及参数 `'foo'` 和 `'bar'` 下，完整的命令行将是：

  ```
  'sh' '-cu' 'echo $@' 'echo $@' 'foo' 'bar'
  ```

  这样做是为了让 `$@` 按预期工作，并使 `$1` 指向第一个参数。 `$@` 不包含第一个位置参数，因为第一个位置参数应当是被运行程序的名称。

```just
# 参数可以是变量或表达式
file := '/sys/class/power_supply/BAT0/status'
bat0stat := shell('cat $1', file)

# 命令可以是变量或表达式
command := 'wc -l'
output := shell(command + ' "$1"', 'main.c')

# shell 命令引用的参数必须被使用
empty := shell('echo', 'foo')
full := shell('echo $1', 'foo')
error := shell('echo $1')
```

```just
# 使用 python 作为 shell。由于 `python -c` 会把 `sys.argv[0]` 设为 `'-c'`，
# 第一个"真正的"位置参数是 `sys.argv[2]`。
set shell := ["python3", "-c"]
olleh := shell('import sys; print(sys.argv[2][::-1])', 'hello')
```

#### 环境变量

- `env(key)`<sup>1.15.0</sup> — 获取名为 `key` 的环境变量，若不存在则中止。

```just
home_dir := env('HOME')

test:
  echo "{{home_dir}}"
```

```console
$ just
/home/user1
```

- `env(key, default)`<sup>1.15.0</sup> — 获取名为 `key` 的环境变量，若不存在则返回 `default`。
- `env_var(key)` — `env(key)` 的已弃用别名。
- `env_var_or_default(key, default)` — `env(key, default)` 的已弃用别名。

#### 可执行文件

- `require(name)`<sup>1.39.0</sup> — 在 `PATH` 环境变量的各个目录中查找名为 `name` 的可执行文件并返回其完整路径；如果不存在名为 `name` 的可执行文件，则报错并中止。

  ```just
  bash := require("bash")

  @test:
      echo "bash: '{{bash}}'"
  ```

  ```console
  $ just
  bash: '/bin/bash'
  ```

- `which(name)`<sup>1.39.0</sup> — 在 `PATH` 环境变量的各个目录中查找名为 `name` 的可执行文件并返回其完整路径；如果未找到，则返回空列表。需要 `set lists`<sup>1.53.0</sup>。

  ```just
  set unstable
  set lists

  bosh := which("bosh")

  @test:
      echo "bosh: '{{bosh}}'"
  ```

  ```console
  $ just
  bosh: ''
  ```

#### 调用信息

- `is_dependency()` - 如果当前配方是作为另一个配方的依赖运行的，而不是被直接运行，则返回字符串 `true`，否则返回字符串 `false`。

- `num_jobs()`<sup>1.56.0</sup> — `--jobs` 的值；如果没有传入，则为空列表 `[]`。

- `recipe_name()`<sup>1.53.0</sup> - 返回当前配方的名称。

#### 调用目录

- `invocation_directory()` - 获取调用 `just` 时的当前目录的绝对路径，即 `just` 在执行命令前切换目录（chdir）之前的路径。在 Windows 上， `invocation_directory()` 使用 `cygpath` 把调用目录转换为兼容 Cygwin 的以 `/` 分隔的路径。若要在所有平台上返回原样的调用目录，请使用 `invocation_directory_native()`。

例如，要对恰好位于“当前目录”（从用户/调用者的角度看）之下的文件运行 `rustfmt`，可以使用如下配方：

```just
rustfmt:
  find {{invocation_directory()}} -name \*.rs -exec rustfmt {} \;
```

或者，如果你的命令需要在当前目录下运行，也可以这样写（例如）：

```just
build:
  cd {{invocation_directory()}}; ./some_script_that_needs_to_be_run_from_here
```

- `invocation_directory_native()` - 获取调用 `just` 时的当前目录的绝对路径，即 `just` 在执行命令前切换目录（chdir）之前的路径。

#### Justfile 与 Justfile 目录

- `justfile()` - 获取当前 `justfile` 的路径。

- `justfile_directory()` - 获取当前 `justfile` 的父目录路径。

例如，要相对于当前 `justfile` 所在的位置运行命令：

```just
script:
  {{justfile_directory()}}/scripts/some_script
```

#### 源文件与源目录

- `source_file()`<sup>1.27.0</sup> - 获取当前源文件的路径。

- `source_directory()`<sup>1.27.0</sup> - 获取当前源文件的父目录路径。

在根 `justfile` 中，`source_file()` 和 `source_directory()` 的行为与 `justfile()` 和 `justfile_directory()` 相同，但在导入或子模块内部调用时，它们分别返回当前 `import` 或 `mod` 源文件的路径和目录。

#### 模块与模块目录

- `module_file()` - 返回当前模块文件的路径。

- `module_directory()` - 返回当前模块文件的父目录路径。

- `module_path()` - 返回以 `::` 分隔的当前模块路径。

在根 `justfile` 中，`module_file()` 和 `module_directory()` 的行为与 `justfile()` 和 `justfile_directory()` 相同，但在子模块内部调用时，它们分别返回当前 `mod` 源文件的路径和目录。

#### just 进程与可执行文件

- `just_executable()` - `just` 可执行文件的绝对路径。
- `just_pid()` - `just` 可执行文件的进程 ID。
- `just_version()`<sup>1.55.0</sup> - `just` 可执行文件的版本。

例如：

```just
just-info:
  @echo The executable is at: {{just_executable()}}
  @echo The process ID is: {{ just_pid() }}
  @echo The version is: {{ just_version() }}
```

```console
$ just
The executable is at: /bin/just
The process ID is: 420
The version is: 1.54.0
```

#### 字符串操作

- `append(suffix, s)`<sup>1.27.0</sup> - 在 `s` 中以空白分隔的每个字符串后追加 `suffix`。`append('/src', 'foo bar baz')` → `'foo/src bar/src baz/src'`
- `prepend(prefix, s)`<sup>1.27.0</sup> - 在 `s` 中以空白分隔的每个字符串前添加 `prefix`。`prepend('src/', 'foo bar baz')` → `'src/foo src/bar src/baz'`
- `encode_uri_component(s)`<sup>1.27.0</sup> - 对 `s` 中的字符进行百分号编码，但 `[A-Za-z0-9_.!~*'()-]` 除外，其行为与 [JavaScript `encodeURIComponent` 函数](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) 一致。
- `quote(s)` - 将所有单引号替换为 `'\''`，并在 `s` 前后各加上单引号。这足以转义许多 shell 中的特殊字符，包括大多数 Bourne shell 的衍生版本。
- `replace(s, from, to)` - 将 `s` 中所有出现的 `from` 替换为 `to`。
- `replace_regex(s, regex, replacement)` - 将 `s` 中所有出现的 `regex` 替换为 `replacement`。正则表达式由 [Rust `regex` crate](https://docs.rs/regex/latest/regex/) 提供。用法示例参见[语法文档](https://docs.rs/regex/latest/regex/#syntax)。支持捕获组。 `replacement` 字符串使用[替换字符串语法](https://docs.rs/regex/latest/regex/struct.Regex.html#replacement-string-syntax)。
- `trim(s)` - 移除 `s` 前后的空白字符。
- `trim_end(s)` - 移除 `s` 末尾的空白字符。
- `trim_end_match(s, substring)` - 移除 `s` 中匹配 `substring` 的后缀。
- `trim_end_matches(s, substring)` - 反复移除 `s` 中匹配 `substring` 的后缀。
- `trim_start(s)` - 移除 `s` 开头的空白字符。
- `trim_start_match(s, substring)` - 移除 `s` 中匹配 `substring` 的前缀。
- `trim_start_matches(s, substring)` - 反复移除 `s` 中匹配 `substring` 的前缀。

#### 大小写转换

- `capitalize(s)`<sup>1.7.0</sup> - 将 `s` 的首字符转为大写，其余字符转为小写。
- `kebabcase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `kebab-case`。
- `lowercamelcase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `lowerCamelCase`。
- `lowercase(s)` - 将 `s` 转换为小写。
- `shoutykebabcase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `SHOUTY-KEBAB-CASE`。
- `shoutysnakecase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `SHOUTY_SNAKE_CASE`。
- `snakecase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `snake_case`。
- `titlecase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `Title Case`。
- `uppercamelcase(s)`<sup>1.7.0</sup> - 将 `s` 转换为 `UpperCamelCase`。
- `uppercase(s)` - 将 `s` 转换为大写。

#### 路径操作

##### 可能失败

- `absolute_path(path)` - 工作目录中相对路径 `path` 的绝对路径。在目录 `/foo` 中，`absolute_path("./bar.txt")` 是 `/foo/bar.txt`。
- `canonicalize(path)`<sup>1.24.0</sup> - 通过解析符号链接并尽可能移除 `.`、`..` 和多余的 `/` 来规范化 `path`。
- `extension(path)` - `path` 的扩展名。`extension("/foo/bar.txt")` 是 `txt`。
- `file_name(path)` - 去掉前导目录部分后 `path` 的文件名。 `file_name("/foo/bar.txt")` 是 `bar.txt`。
- `file_stem(path)` - 去掉扩展名后 `path` 的文件名。 `file_stem("/foo/bar.txt")` 是 `bar`。
- `parent_directory(path)` - `path` 的父目录。 `parent_directory("/foo/bar.txt")` 是 `/foo`。
- `without_extension(path)` - 去掉扩展名的 `path`。 `without_extension("/foo/bar.txt")` 是 `/foo/bar`。

这些函数可能失败，例如路径没有扩展名时，这会中止执行。

##### 不会失败

- `clean(path)` - 通过移除多余的路径分隔符、中间的 `.` 组件以及尽可能移除 `..` 来简化 `path`。`clean("foo//bar")` 是 `foo/bar`，`clean("foo/..")` 是 `.`，`clean("foo/./bar")` 是 `foo/bar`。
- `join(a, b…)` - _该函数在 Unix 上使用 `/`，在 Windows 上使用 `\`，这可能导致非预期的行为。除非确实需要在 Windows 上使用 `\`，否则应考虑用始终使用 `/` 的 `/` 运算符（例如 `a / b`）来代替。_ 将路径 `a` 与路径 `b` 连接起来。`join("foo/bar", "baz")` 是 `foo/bar/baz`。接受两个或更多参数。

#### 文件系统访问

- `path_exists(path)` - 如果路径指向一个已存在的实体，则返回字符串 `true`，否则返回字符串 `false`。会遍历符号链接，如果路径不可访问或指向损坏的符号链接，则返回字符串 `false`。
- `read(path)`<sup>1.39.0</sup> - 以字符串形式返回 `path` 处文件的内容。

#### 断言与错误报告

- `assert(CONDITION, EXPRESSION)`<sup>1.27.0</sup> - 如果 `CONDITION` 为假，则以消息 `EXPRESSION` 报错。`EXPRESSION` 可以省略<sup>1.53.0</sup>，
- `error(message)` - 中止执行，并向用户报告错误 `message`。

#### UUID 与哈希生成

- `blake3(string)`<sup>1.25.0</sup> - 以十六进制字符串返回 `string` 的 [BLAKE3] 哈希。
- `blake3_file(path)`<sup>1.25.0</sup> - 以十六进制字符串返回 `path` 处文件的 [BLAKE3] 哈希。
- `sha256(string)` - 以十六进制字符串返回 `string` 的 SHA-256 哈希。
- `sha256_file(path)` - 以十六进制字符串返回 `path` 处文件的 SHA-256 哈希。
- `uuid()` - 生成一个随机的第 4 版 UUID。

[BLAKE3]: https://github.com/BLAKE3-team/BLAKE3/

#### 随机

- `choose(n, alphabet)`<sup>1.27.0</sup> - 生成一个由 `alphabet` 中随机选取的 `n` 个字符组成的字符串，`alphabet` 中不能包含重复字符。例如，`choose('64', HEX)` 会生成一个随机的 64 字符小写十六进制字符串。

#### 日期时间

- `datetime(format)`<sup>1.30.0</sup> - 以 `format` 返回本地时间。
- `datetime_utc(format)`<sup>1.30.0</sup> - 以 `format` 返回 UTC 时间。

`datetime` 和 `datetime_utc` 的参数是 `strftime` 风格的格式字符串，详见 [`chrono` 库文档](https://docs.rs/chrono/latest/chrono/format/strftime/index.html) 以了解详情。

#### 语义化版本

- `semver_matches(version, requirement)`<sup>1.16.0</sup> - 检查 [语义化 `version`](https://semver.org)（例如 `"0.1.0"`）是否满足 `requirement`（例如 `">=0.1.0"`），满足则返回字符串 `"true"`，否则返回字符串 `"false"`。

#### 样式

- `style(styles)`<sup>1.37.0</sup> - 返回一个由 `styles` 中所列样式组合而成的终端转义序列。

  1.37.0 及更高版本支持的样式可以用来复现 `just` 自身的样式：

  - `command`: 回显的配方行
  - `error`: 错误
  - `warning`: 警告

  <sup>1.55.0</sup> 及更高版本支持的样式还包括具名颜色：

  - `black`
  - `blue`
  - `cyan`
  - `green`
  - `magenta`
  - `red`
  - `white`
  - `yellow`

  256 种索引颜色，写成 `0` 到 `255` 之间的整数，例如 `1` 或 `67`。

  24 位颜色，写成 `#RRGGBB` 或 `#RGB` 形式的十六进制代码，例如 `#065535` 或 `#AAA`。

  以及显示属性：

  - `blink`
  - `bold`
  - `dim`
  - `hidden`
  - `italic`
  - `reverse`
  - `strikethrough`
  - `underline`

  两个流名称<sup>1.55.0</sup>用于控制样式是否应用于 `just` 会着色的输出流，这由 `--color`、`JUST_COLOR` 以及该流是否连接到终端决定：

  - `stdout`
  - `stderr`

  所有颜色样式默认作用于前景色，并且提供以 `fg:` 为前缀的显式前景变体和以 `bg:` 为前缀的背景变体，例如 `bg:blue`、 `fg:133` 和 `#FFF`。

  `styles` 可以是样式列表，此时所有列出的样式会被组合成最终的转义序列。

  注意，`style(styles)` 返回的转义序列是前缀。你可以在使用后用 `NORMAL` 常量重置样式：

  ```just
  error message:
    echo '{{style("error") + message + NORMAL}}'
  ```

- `style(styles, text)`<sup>1.55.0</sup> 按单参数形式的方式用 `styles` 设置 `text` 的样式。样式会自动重置，因此不需要再用 `NORMAL` 重置终端：

  ```just
  error message:
    echo '{{style("error", message)}}'
  ```

##### 用户目录

这些函数<sup>1.23.0</sup>返回用户专属目录的路径，例如配置、数据、缓存、可执行文件以及用户的主目录。

在 Unix 上，这些函数遵循 [XDG 基础目录规范](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html)。

在 macOS 和 Windows 上，这些函数返回系统指定的用户专属目录。例如，`cache_directory()` 在 macOS 上返回 `~/Library/Caches`，在 Windows 上返回 `{FOLDERID_LocalAppData}`。

更多细节参见 [`dirs`](https://docs.rs/dirs/latest/dirs/index.html) crate。

- `cache_directory()` - 用户专属的缓存目录。
- `config_directory()` - 用户专属的配置目录。
- `config_local_directory()` - 本地的用户专属配置目录。
- `data_directory()` - 用户专属的数据目录。
- `data_local_directory()` - 本地的用户专属数据目录。
- `executable_directory()` - 用户专属的可执行文件目录。
- `home_directory()` - 用户的主目录。
- `runtime_directory()` - 用户专属的运行时目录。仅在 Linux 上有定义。

如果你想在所有平台上使用 XDG 基础目录，可以使用 `env(…)` 函数并配上相应的环境变量和回退值，但要注意 XDG 规范要求忽略非绝对路径，因此若要完全兼容遵循该规范的应用，你需要这样写：

```just
xdg_config_dir := if env('XDG_CONFIG_HOME', '') =~ '^/' {
  env('XDG_CONFIG_HOME')
} else {
  home_directory() / '.config'
}
```

### 常量

预定义了若干常量：

| 名称 | 取值 | Windows 上的取值 |
| --- | --- | --- |
| `HEX`<sup>1.27.0</sup> | `"0123456789abcdef"` | |
| `HEXLOWER`<sup>1.27.0</sup> | `"0123456789abcdef"` | |
| `HEXUPPER`<sup>1.27.0</sup> | `"0123456789ABCDEF"` | |
| `PATH_SEP`<sup>1.41.0</sup> | `"/"` | `"\"` |
| `PATH_VAR_SEP`<sup>1.41.0</sup> | `":"` | `";"` |
| `CLEAR`<sup>1.37.0</sup> | `"\ec"` | |
| `NORMAL`<sup>1.37.0</sup> | `"\e[0m"` | |
| `BOLD`<sup>1.37.0</sup> | `"\e[1m"` | |
| `ITALIC`<sup>1.37.0</sup> | `"\e[3m"` | |
| `UNDERLINE`<sup>1.37.0</sup> | `"\e[4m"` | |
| `INVERT`<sup>1.37.0</sup> | `"\e[7m"` | |
| `HIDE`<sup>1.37.0</sup> | `"\e[8m"` | |
| `STRIKETHROUGH`<sup>1.37.0</sup> | `"\e[9m"` | |
| `BLACK`<sup>1.37.0</sup> | `"\e[30m"` | |
| `RED`<sup>1.37.0</sup> | `"\e[31m"` | |
| `GREEN`<sup>1.37.0</sup> | `"\e[32m"` | |
| `YELLOW`<sup>1.37.0</sup> | `"\e[33m"` | |
| `BLUE`<sup>1.37.0</sup> | `"\e[34m"` | |
| `MAGENTA`<sup>1.37.0</sup> | `"\e[35m"` | |
| `CYAN`<sup>1.37.0</sup> | `"\e[36m"` | |
| `WHITE`<sup>1.37.0</sup> | `"\e[37m"` | |
| `BG_BLACK`<sup>1.37.0</sup> | `"\e[40m"` | |
| `BG_RED`<sup>1.37.0</sup> | `"\e[41m"` | |
| `BG_GREEN`<sup>1.37.0</sup> | `"\e[42m"` | |
| `BG_YELLOW`<sup>1.37.0</sup> | `"\e[43m"` | |
| `BG_BLUE`<sup>1.37.0</sup> | `"\e[44m"` | |
| `BG_MAGENTA`<sup>1.37.0</sup> | `"\e[45m"` | |
| `BG_CYAN`<sup>1.37.0</sup> | `"\e[46m"` | |
| `BG_WHITE`<sup>1.37.0</sup> | `"\e[47m"` | |

```just
@foo:
  echo {{HEX}}
```

```console
$ just foo
0123456789abcdef
```

以 `\e` 开头的常量是 [ANSI 转义序列](https://en.wikipedia.org/wiki/ANSI_escape_code)。

`CLEAR` 用于清屏，类似于 `clear` 命令。其余常量的形式为 `\e[Nm`，其中 `N` 是整数，用于设置终端显示属性。

终端显示属性的转义序列可以组合使用，例如文字粗细 `BOLD`、文字样式 `STRIKETHROUGH`、前景色 `CYAN` 和背景色 `BG_BLUE`。它们后面应当跟 `NORMAL`，以把终端重置为正常状态。

转义序列应当加上引号，因为某些 shell 会把 `[` 视为特殊字符。

```just
@foo:
  echo '{{BOLD + STRIKETHROUGH + CYAN + BG_BLUE}}Hi!{{NORMAL}}'
```

变更日志
---------

最新版本的变更日志见 [CHANGELOG.md](https://raw.githubusercontent.com/casey/just/master/CHANGELOG.md)。早期版本的变更日志见 [发布页面](https://github.com/casey/just/releases)。也可以用 `just --changelog` 让 `just` 二进制程序打印自己的变更日志。

杂项
---------

### 文件变化时重新运行配方

[`watchexec`](https://github.com/mattgreen/watchexec) 可以在文件变化时重新运行任意命令。

要在任意文件发生变化时重新运行 `foo` 配方：

```console
watchexec just foo
```

更多信息见 `watchexec --help`，其中包括如何指定要监视哪些文件的变化。

### Shell 别名

若想以极快的速度运行命令，把 `alias j=just` 写进你的 shell 配置文件里。

### 语法

`justfile` 的非规范性语法参见 [GRAMMAR.md](https://github.com/casey/just/blob/master/GRAMMAR.md)。

### just.sh

在 `just` 还是一个花哨的 Rust 程序之前，它是一个调用 `make` 的小 shell 脚本。旧版本见 [contrib/just.sh](https://github.com/casey/just/blob/master/contrib/just.sh)。

### Node.js `package.json` 脚本兼容性

下面的导出语句让 `just` 配方可以访问本地的 Node 模块二进制文件，也让 `just` 配方的命令行为更接近 Node.js `package.json` 文件里的 `script` 条目：

```just
export PATH := "./node_modules/.bin:" + env_var('PATH')
```

### Windows 上的路径

在 Windows 上，除了 `invocation_directory()` 之外，所有返回路径的函数都会返回以 `\` 分隔的路径。在不使用 PowerShell 或 `cmd.exe` 时，这些路径应当加上引号，以免 `\` 被当作字符转义序列来解释：

```just
ls:
    echo '{{absolute_path(".")}}'
```

`cygpath.exe` 是 Windows 上某些 Unix 用户空间发行版所附带的可执行文件，包括 [Cygwin](https://www.cygwin.com/) 和适用于 Windows 的 [Git](https://git-scm.com/downloads)。

`just` 在两处使用了 `cygpath.exe`：

出于向后兼容的考虑，`invocation_directory()` 使用 `cygpath.exe` 把调用目录转换成以 `/` 分隔的 Unix 风格路径。使用 `invocation_directory_native()` 可以获得原生的 Windows 风格路径。在 unix 上，`invocation_directory()` 和 `invocation_directory_native()` 返回的都是同样的 Unix 风格路径。

`cygpath.exe` 还用于把 Unix 风格的 shebang 行转换成 Windows 路径。作为替代方案，你也可以使用 `[script]` 属性，它不依赖于 `cygpath.exe`。

如果 `cygpath.exe` 可用，你可以用它来转换路径风格：

```just
foo_unix := '/hello/world'
foo_windows := shell('cygpath --windows $1', foo_unix)

bar_windows := 'C:\hello\world'
bar_unix := shell('cygpath --unix $1', bar_windows)
```

### 打印复杂字符串

`echo` 可以用来打印字符串，但因为它会处理 `\n` 之类的转义序列，而不同的 `echo` 实现所识别的转义序列又各不相同，所以通常用 `printf` 是更好的选择。

`printf` 接受一个 C 风格的格式字符串以及任意多个参数，这些参数会被插入到格式字符串中。

它可以与缩进的三引号字符串结合使用，以模拟 shell 的 heredoc。

用 `{{…}}` 把复杂字符串替换进配方正文也可能带来麻烦，因为 shell 可能因为空白和引号的存在而把它拆成多个参数。把复杂字符串导出为环境变量，再用 `"$NAME"` （注意是双引号）引用，同样会有所帮助。

综合以上几点，要原样把一个字符串连同它各式各样的转义序列和引号一并输出到标准输出：

```just
export FOO := '''
  a complicated string with
  some dis\tur\bi\ng escape sequences
  and "quotes" of 'different' kinds
'''

bar:
  printf %s "$FOO"
```

### 面向智能体的技能

面向智能体的技能见 [skills/just](https://github.com/casey/just/blob/master/skills/just/)，可以手动安装，也可以用 `npx skills add casey/just --global` 安装。

### 替代品与前作

命令运行器从来不缺！与 `just` 或多或少相似的替代品包括：

- [make](https://en.wikipedia.org/wiki/Make_(software) )：启发 `just` 的 Unix 构建工具。最初的 `make` 如今有几个不同的后代，包括 [FreeBSD Make](https://www.freebsd.org/cgi/man.cgi?make(1) ) 和[GNU Make](https://www.gnu.org/software/make/)。
- [task](https://github.com/go-task/task)：用 Go 编写的基于 YAML 的命令运行器。
- [maid](https://github.com/egoist/maid)：用 JavaScript 编写的基于 Markdown 的命令运行器。
- [microsoft/just](https://github.com/microsoft/just)：用 JavaScript 编写的基于 JavaScript 的命令运行器。
- [cargo-make](https://github.com/sagiegurari/cargo-make)：面向 Rust 项目的命令运行器。
- [mmake](https://github.com/tj/mmake)：对 `make` 的封装，做了多项改进，包括远程 include。
- [robo](https://github.com/tj/robo)：用 Go 编写的基于 YAML 的命令运行器。
- [mask](https://github.com/jakedeichert/mask)：用 Rust 编写的基于 Markdown 的命令运行器。
- [makesure](https://github.com/xonixx/makesure)：用 AWK 和 shell 编写的简单可移植命令运行器。
- [haku](https://github.com/VladimirMarkelov/haku)：用 Rust 编写的类 make 命令运行器。
- [mise](https://mise.jdx.dev/)：用 Rust 编写的开发环境工具管理器，支持 TOML 文件中的任务和独立脚本。

### 元数据

可以通过 `[metadata(METADATA)]` 属性<sup>1.42.0</sup>给配方附加字符串列表形式的元数据：

```just
[metadata("hello", "goodbye")]
foo:
```

可以用 `just --dump --dump-format json` 读取元数据。

### 用 `uv` 运行 Python 配方

[`uv`](https://github.com/astral-sh/uv) 是一个用 Rust 编写的优秀的跨平台 Python 项目管理器。

借助 `[script]` 属性和 `script-interpreter` 设置，可以轻松地把 `just` 配置成用 `uv` 运行 Python 配方：

```just
set script-interpreter := ['uv', 'run', '--script']

[script]
hello:
  print("Hello from Python!")

[script]
goodbye:
  # /// script
  # requires-python = ">=3.11"
  # dependencies=["sh"]
  # ///
  import sh
  print(sh.echo("Goodbye from Python!"), end='')
```

当然，shebang 同样可行：

```just
hello:
  #!/usr/bin/env -S uv run --script
  print("Hello from Python!")
```

### 与 `mise` 集成

[`mise`](https://mise.jdx.dev/) 是一个用于安装开发工具、管理环境和运行任务的工具。

`just` 与 `mise` 配合得很好：`just` 负责定义和运行任务，`mise` 负责安装和管理开发工具。

要在 `just` 中加载 `mise` 环境：

```just
set dotenv-command := 'mise env'
set dotenv-override

test:
  node --version
  echo $FOO
```

环境在 `just` 启动时加载一次，对所有配方都可用。这里必须写 `set dotenv-override`，因为 `mise env` 会返回 `PATH` 变量的值，而 `PATH` 总是早就被设置好了。

`mise` 会以交互方式提示询问是否信任 `mise.toml`。在非交互式环境中，应先运行 `mise trust`。

`mise env` 不会安装缺失的工具，因此要先运行 `mise install`，或者用下面的方式自动安装缺失的工具：

```just
set dotenv-command := 'mise install -q && mise env'
```

可以为整个 justfile 覆盖工具版本：

```just
set dotenv-command := 'mise env node@22'
```

也可以只针对单个配方：

```just
[script('mise', 'exec', 'node@22', '--', 'node')]
version:
  console.log(process.version);

[script('mise', 'exec', 'python@3.13', '--', 'sh', '-eu')]
test:
  python -m pytest
```

另外，也可以用 `set shell` 让每个 shell 配方的每一行都用 `mise exec` 运行：

```just
set shell := ['mise', 'exec', '--', 'sh', '-cu']

test:
  node --version
```

还可以用 `[env]` 属性按配方覆盖工具版本：

```just
set shell := ['mise', 'exec', '--', 'sh', '-cu']

[env('MISE_NODE_VERSION', '22')]
test:
  node --version
```

注意 `mise exec` 比 `sh` 跑得慢，所以 `set shell` 可能会让包含许多命令的 shell 配方明显变慢。

### 激活环境

有些工具需要执行激活步骤，比如 Python 虚拟环境：

```sh
. .venv/bin/activate
```

由于这些工具修改的是正在运行的 shell 的环境，`just` 无法替你完成这个激活步骤。不过有一些变通办法。

管理 Python 环境的最佳变通办法是改用 [`uv`](https://docs.astral.sh/uv/)。`uv` 会为每条命令准备好正确的环境，因此不需要激活步骤。

如果做不到这一点，或者对于其他工具，你可以创建一个共享的前置脚本，并在需要它的脚本配方中引入它。它可以跨多行，包含任意多步：

```just
prelude := '''
  set -eux
  . .venv/bin/activate
'''

[script]
run:
  {{ prelude }}
  python script.py
```

这个变通办法对 shell 配方不起作用，因为 shell 配方会为每条命令启动一个新的 shell。

贡献
------------

> [!NOTE]
> `just` 目前不接受拉取请求（pull
> request）。本贡献章节仅为存档而保留。

`just` 欢迎你的贡献！ `just` 采用最宽松的 [CC0](https://creativecommons.org/publicdomain/zero/1.0/legalcode.txt) 公共领域贡献与豁免许可协议发布，因此你的改动也必须以该许可协议发布。

### 入门

`just` 用 Rust 编写。使用 [rustup](https://www.rust-lang.org/tools/install) 来安装 Rust 工具链。

`just` 有充分的测试。所有新特性都必须有单元测试或集成测试覆盖。单元测试位于 [src](https://github.com/casey/just/blob/master/src)，与被测代码放在一起，单独测试代码。集成测试位于 [tests 目录](https://github.com/casey/just/blob/master/tests)，从外部测试 `just` 二进制程序：给定一个 `justfile` 和一组命令行参数来调用 `just`，然后检查输出。

你应该为自己的特性选择最容易编写的那种测试，同时保持良好的测试覆盖率。

单元测试适合测试内部使用的新 Rust 函数，也有助于开发。一个很好的例子是覆盖 [`unindent() 函数`](https://github.com/casey/just/blob/master/src/unindent.rs) 的单元测试，该函数用于去掉三引号字符串和反引号的缩进。`unindent()` 有不少棘手的边界情况，用直接调用 `unindent()` 的单元测试很容易就能覆盖到。

集成测试适合确保 `just` 二进制程序的最终行为正确。`unindent()` 也有集成测试覆盖，用来确保对三引号字符串求值能得到正确的去掉缩进后的值。不过，并非所有可能的情况都有集成测试；这些情况由更快、更简洁、直接调用 `unindent()` 的单元测试来覆盖。

集成测试使用 `Test` 结构体，这是一个构建器，可以方便地用一个给定的 `justfile`、参数和环境变量调用 `just`，并检查程序的标准输出、标准错误和退出码。

### 贡献流程

1. 确认这个特性是大家想要的。应该有一个关于该特性的开放 issue，并有[@casey](https://github.com/casey) 的评论表示它是个好主意或看起来合理。如果没有，就新建一个 issue 并征求意见。

   有很多好特性无法被合并，或是因为它们不向后兼容，或是因为实现方式会让代码库变得过于复杂，或是因为违背了 `just` 的设计理念。

2. 确定该特性的设计。如果这个特性有多种可能的实现方式或语法，务必在 issue 中把细节敲定。

3. 克隆 `just` 然后开始动手。注意，`just` 自己的 justfile 中的配方需要[cargo-limit](https://github.com/cargo-limit/cargo-limit)。最好的工作方式是把你正在改的代码放在编辑器里，同时跑一个在文件变化时自动重跑测试的任务。装上 [cargo-watch](https://github.com/watchexec/cargo-watch)（用 `cargo install cargo-watch`）并运行 `just watch test` 就能跑起这样一个任务。

4. 为你的特性添加一个失败的测试。多数情况下这会是一个端到端演练该特性的集成测试。在 [tests](https://github.com/casey/just/blob/master/tests) 中找一个合适的文件来放这个测试，或者在 [tests](https://github.com/casey/just/blob/master/tests) 中新建一个文件，并在[tests/lib.rs](https://github.com/casey/just/blob/master/tests/lib.rs) 中添加一条 `mod` 语句来导入该文件。

5. 实现该特性。

6. 运行 `just ci`，确保所有测试、lint 和检查都通过。这需要 [mdBook](https://github.com/rust-lang/mdBook) 和 [mdbook-linkcheck2](https://github.com/marxin/mdbook-linkcheck2)。

7. 提交一个维护者可以编辑的 PR。PR 常常需要变基（rebase）和少量调整。如果 PR 不能被维护者编辑，那么每次变基和调整都得来回走一遍代码评审。若 PR 不能被维护者编辑，可能会被直接关闭。

8. 采纳收到的反馈。

9. 享受 PR 被合并时的那份甜美的感觉吧！

随时都可以开一个草稿 PR 来讨论和征求意见。

### 提示

下面是一些针对特定类型新特性的入门提示，可以配合上面的贡献流程一起使用。

#### 添加新属性

1. 在[tests/attributes.rs](https://github.com/casey/just/blob/master/tests/attributes.rs) 中写一个新的集成测试。

2. 给 [`Attribute`](https://github.com/casey/just/blob/master/src/attribute.rs) 枚举添加一个新变体。

3. 实现新属性的功能。

4. 运行 `just ci`，确保所有测试都通过。

### Janus

[Janus](https://github.com/casey/janus) 是一个工具，用来检查对 `just` 的改动是否会破坏或改变现有 `justfile` 的解析方式。它会收集并分析 GitHub 上的公开 `justfile`。

在合并特别大或特别棘手的改动之前，应该运行一下 Janus，确保没有东西被破坏。不用自己操心去运行 Janus，需要的时候 Casey 很乐意帮你跑。

### 最低支持的 Rust 版本

最低支持的 Rust 版本（MSRV）就是当前的 Rust 稳定版。它也许能在更老的 Rust 版本上构建，但不做保证。

### 新版本发布

`just` 的新版本发布得很频繁，以便用户能尽快用上新特性。

发布提交的提交信息使用以下模板：

```
Release x.y.z

- Bump version: x.y.z → x.y.z
- Update changelog
- Update changelog contributor credits
- Update dependencies
- Update version references in readme
```

常见问题
--------------------------

### Just 避开了 Make 的哪些怪癖？

`make` 有些行为令人困惑、过于复杂，或者让它不适合作为通用命令运行器使用。

一个例子是，在某些情况下 `make` 实际上并不会运行配方里的命令。比如，你有一个叫 `test` 的文件，以及下面这个 makefile：

```just
test:
  ./test
```

`make` 会拒绝运行你的测试：

```console
$ make test
make: `test' is up to date.
```

`make` 假定 `test` 配方会生成一个叫 `test` 的文件。由于这个文件已经存在，而该配方又没有其他依赖，`make` 就认为自己无事可做，直接退出了。

公平地说，把 `make` 当作构建系统时这个行为是合理的，但当作命令运行器时就不好了。你可以用 `make` 内置的 [`.PHONY` 目标名](https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html) 为特定目标禁用这个行为，但语法冗长而且不好记。把假目标的列表单独写在配方定义之外，也带来了不小心定义出新的非假目标的风险。在 `just` 中，所有配方都被当作假目标。

`make` 其他怪癖的例子还包括：赋值中 `=` 和 `:=` 的区别、makefile 写错时产生的费解的错误信息、在配方中使用环境变量需要写 `$$`，以及不同版本 `make` 之间的不兼容。

### Just 与 Cargo 构建脚本是什么关系？

[`cargo` 构建脚本](http://doc.crates.io/build-script.html) 的用途相当明确，就是控制 `cargo` 如何构建你的 Rust 项目。这可能包括给 `rustc` 调用添加参数、构建外部依赖，或者运行某种代码生成步骤。

另一方面，`just` 是给你开发过程中要跑的其他各种杂七杂八的命令用的。比如以不同配置运行测试、对代码做 lint、把构建产物推送到服务器、删除临时文件等等。

另外，虽然 `just` 是用 Rust 编写的，但无论你的项目使用什么语言或构建系统，都可以使用它。

再絮叨几句
-----------------

我个人觉得，无论项目大小，几乎每个项目都写一个 `justfile` 都是非常有用的。

在有多个贡献者的大型项目里，手边有一个文件放着开发这个项目所需的全部命令，会非常方便。

项目大概会有不同的测试、构建、lint、部署之类的命令，把它们都放在一起既方便，又能省下你告诉别人该跑哪些命令、该怎么敲的时间。

而且，有了随手放命令的地方，你很可能还会想到其他一些属于项目集体智慧、却哪里都没写下来的有用东西，比如版本控制工作流中某个环节所需的神秘命令、安装项目所有依赖的命令，或者你可能需要传给构建系统的各种零散参数。

一些配法的点子：

- 部署/发布项目

- 以发布模式还是调试模式构建

- 以调试模式运行，或启用日志

- 复杂的 git 工作流

- 更新依赖

- 运行不同的测试集，例如快速测试与慢速测试，或者以详细输出运行它们

- 任何一组复杂到你真该写下来的命令，哪怕只是为了以后能记得住

即便是小的个人项目，能按名字记住命令、而不是靠 ^反向搜索 shell 历史，也很不错；而能够走进一个用随机语言写成、构建系统神秘兮兮的老项目，知道你做各种事情所需的命令全都在 `justfile` 里，而且只要你输入 `just`，大概率就会有有用的（至少是有趣的！）事情发生，那就更棒了。

想找配法的点子，可以看看 [这个项目的 `justfile`](https://github.com/casey/just/blob/master/justfile)，或者 [外面的一些 `justfile`s](https://github.com/search?q=path%3A**%2Fjustfile&type=code)。

总之，对于这份冗长得令人难以置信的 README，我想也就这些了。

希望你使用 `just` 时乐在其中，并在你的每一次计算探索中都取得巨大的成功与满足！

😸

[🔼 回到顶部！](#just)
