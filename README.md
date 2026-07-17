# EuroSpring 前端部署说明

## 文件
- `index.html` — 单文件前端（30KB），直接部署即可

## Cloudflare Pages 部署步骤

### 1. 上传文件到 GitHub
```bash
# 在你的 GitHub 仓库中
git add index.html
git commit -m "EuroSpring trial frontend"
git push origin main
```

### 2. Cloudflare Pages 连接仓库
1. 登录 Cloudflare Dashboard → Pages
2. Create a project → Connect to Git
3. 选择你的仓库和分支
4. Build settings:
   - Framework preset: None
   - Build command: (留空)
   - Build output directory: /
5. Save and Deploy

### 3. 获取域名
部署完成后得到：`https://xxx.pages.dev`

## 试用链接格式
```
https://xxx.pages.dev?token=eurospring-trial-2026&api=https://your-tunnel-domain.trycloudflare.com
```

## 参数说明
| 参数 | 值 | 说明 |
|------|-----|------|
| token | eurospring-trial-2026 | 固定试用 token |
| api | https://xxx.trycloudflare.com | 后端 API 地址（cloudflared tunnel 生成） |

## 本地测试
```bash
# 直接打开文件测试（无 API）
open index.html

# 带参数测试
open "index.html?token=eurospring-trial-2026&api=http://localhost:8866"
```
