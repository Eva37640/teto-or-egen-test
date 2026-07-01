# Egen / Teto 恋爱魅力测试网站

这是一个可直接上线的静态网站项目，入口文件为 `index.html`。

## 本地运行

在该目录中启动任意静态服务器即可访问，例如：

```powershell
python -m http.server 8080
```

然后打开：

```text
http://localhost:8080/
```

## 上线部署

可以部署到任意静态网站托管平台：

- Vercel：新建项目，选择该目录，框架选择 Other / Static。
- Netlify：将该目录拖拽到 Netlify Deploys 页面。
- GitHub Pages：上传该目录内容，并将 Pages 的入口设置为根目录。
- 传统服务器：把 `index.html` 上传到站点根目录即可。

## 网站功能

- 性别选择：女生版 / 男生版
- 28 道六档量表题
- Teto / Egen 加权计分
- 标准化 T/E 指数
- 男女版 6 类结果文案
- 模块 T/E 拆分
- 全部逻辑在浏览器端运行，不依赖后端接口
