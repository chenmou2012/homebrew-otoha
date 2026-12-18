# homebrew-otoha

[Otoha 音羽输入法（macOS 社区维护发行版）](https://github.com/chenmou2012/otoha-mac) 的官方 Homebrew Tap，基于上游 [sakura-madoromi/otoha-ime](https://github.com/sakura-madoromi/otoha-ime) 持续同步核心引擎与 OMP v2.0 模型。

## 安装（Apple Silicon）

```bash
# 首次安装（当前使用 ad-hoc 签名，建议附加 --no-quarantine）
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
