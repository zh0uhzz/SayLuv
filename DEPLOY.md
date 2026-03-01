# 推送到 GitHub 并获取 App Store 用 URL

## 一、把本文件夹推送到 SayLuv 仓库

在终端执行（将 `SayLuv-repo` 推送到你的空仓库）：

```bash
cd /Users/nihao/Desktop/bullet_app/SayLuv-repo
git init
git add README.md PRIVACY.md SUPPORT.md
git commit -m "Add privacy policy and support pages for SayLuv! App"
git branch -M main
git remote add origin https://github.com/zh0uhzz/SayLuv.git
git push -u origin main
```

若使用 SSH：

```bash
git remote add origin git@github.com:zh0uhzz/SayLuv.git
git push -u origin main
```

## 二、在 App Store Connect 里填写的 URL

推送成功后，在 App 的「App 信息」或「版本信息」中填写：

| 项目 | 填写内容 |
|------|----------|
| **隐私政策 URL** | `https://github.com/zh0uhzz/SayLuv/blob/main/PRIVACY.md` |
| **支持 URL** | `https://github.com/zh0uhzz/SayLuv` |

以上链接在浏览器中可正常打开，审核可用。
