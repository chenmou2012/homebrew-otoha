# homebrew-otoha

[Otoha 音羽输入法（macOS 社区维护发行版）](https://github.com/chenmou2012/otoha-mac) 的官方 Homebrew Tap，基于上游 [sakura-madoromi/otoha-ime](https://github.com/sakura-madoromi/otoha-ime) 持续同步核心引擎与 OMP v2.0 模型。

## 安装（Apple Silicon）

```bash
# 1. 添加并信任社区 Homebrew Tap（新版 Homebrew 首次需 trust）
brew tap chenmou2012/otoha
brew trust chenmou2012/otoha

# 2. 一键安装 Otoha.app（输入法）+ Otoha Studio.app（控制面板）
# 当前版本使用 ad-hoc 签名，首次安装建议附加 --no-quarantine
brew install --cask --no-quarantine chenmou2012/otoha/otoha
```

## 升级与卸载

```bash
# 升级至最新版
brew upgrade --cask chenmou2012/otoha/otoha

# 卸载（保留用户模型与学习记录）
brew uninstall --cask chenmou2012/otoha/otoha

# 彻底卸载并清理本地数据目录
brew uninstall --cask --zap chenmou2012/otoha/otoha
```
