# 🌱植物养护本 Supabase‑PWA
功能：
- 大类‑子品种管理，支持重命名
- 每日页面列出全部植物，无待办也可以记一笔日志
- 养护待办计划，完成标记
- 每个品种独立日志，图片上传到 Supabase `PlantImages` 存储桶
- PWA，手机添加到桌面；账号登录，多设备同步
- JSON备份导出

## 部署步骤
1. Supabase后台
   - 手动建立存储桶：`PlantImages`，开启 Make public
   - 执行完整SQL脚本（RLS建表与权限）
2. GitHub：新建仓库，上传 index.html、README.md；**不要上传 .env.example**
3. Vercel导入该GitHub仓库
   环境变量（Vercel Environment Variables）填入：
