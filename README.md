# Claude Code 配置仓库

用于同步 Claude Code 的个性化配置到不同设备。

## 包含内容

- `.claude/CLAUDE.md` - 个性化设定（称呼、性格、工作风格）
- `.gitignore` - 排除敏感信息（API 密钥、会话历史等）

## 使用方法

### 首次设置（新设备）

```bash
# 克隆配置
git clone git@github.com:Reaching/claude-config.git

# 复制到 Claude Code 配置目录
cp -r claude-config/.claude/* ~/.claude/
```

### 更新配置

```bash
cd claude-config
git pull
cp -r .claude/* ~/.claude/
```

### 保存配置更改

```bash
cd claude-config
git add .
git commit -m "更新配置说明"
git push
```

## 注意

- API 密钥等敏感信息已排除，需手动设置
- 会话历史不同步
