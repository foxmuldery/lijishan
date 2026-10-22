# 老y 闪光灯计算器

合并版单文件页面：单灯功率 + 三灯离机闪 + 原理参考。

线上：

- <https://ljs.foxlaoy.com/>
- <https://lijishan.pages.dev/>

同一份页面也部署在 <https://flashlight-bgp.pages.dev/>。两个仓库的 `index.html` 应保持一致。

功能、算法与修改说明见页面里的「原理与参考」页签。

## 发布

Cloudflare Pages 项目：`lijishan`。

```bash
mkdir -p dist && cp index.html dist/
npx wrangler pages deploy dist --project-name=lijishan --branch=main
```

## 隐私

计算全部在浏览器本地完成，不上传照片与参数；Cloudflare 托管环境可能统计页面访问量。

作者：老y · 小红书「老y的影像记录」
