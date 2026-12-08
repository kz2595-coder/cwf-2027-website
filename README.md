# CWF 2027 网站

Columbia SIPA China and the World Forum 2027 官网（中英双语）。

- `index.html`：整个网站（首页 / 关于我们 / 往届嘉宾 / 如何资助），用 `#home` `#about` `#speakers` `#support` 切换页面。
- `data/speakers.csv`：往届嘉宾名单。改名单只改这个文件，网站自动更新。
  - 列：region, name, name_en（英文版显示的姓名）, title, title_en（英文版头衔）, bio, panel, panel_en, event, notable（填 ✅ 即进入精选区）, photo（可选，填照片路径如 images/xxx.jpg，精选卡片会显示黑白照片）

## 待补充
- 赞助档位名称、金额、权益（目前为占位）
- 联系邮箱、公众号
- 合作伙伴 logo
- 嘉宾英文头衔

## 本地预览
在本目录运行 `python3 -m http.server`，打开 http://localhost:8000 （直接双击 index.html 读不到 CSV）。

## 嘉宾照片
- 照片在 `images/speakers/`，文件名对应 `speakers.csv` 中的行号（从 00 开始），并填在 `photo` 列。
- 每张照片的原始来源见 `data/photo-sources.csv`。照片版权归原网站或摄影师，正式发布前建议与嘉宾确认授权。
- 没有照片的嘉宾会显示姓名卡片。补照片：放进 `images/speakers/`，再在 `photo` 列填上路径。

## 部署到 AWS（Amplify Hosting）
仓库里已带 `amplify.yml`，Amplify 会直接按它发布，不需要构建步骤。
1. 登录 AWS Console → 搜索 **Amplify** → **Create new app** → 选 **GitHub**，授权后选仓库 `cwf-2027-website`、分支 `main`。
2. 构建设置页会自动识别 `amplify.yml`，直接下一步 → **Save and deploy**。
3. 几分钟后得到 `https://main.xxxx.amplifyapp.com` 的网址。之后每次推送到 `main` 都会自动重新部署。
4. 绑定自己的域名：App → **Hosting → Custom domains** → 添加域名，按提示在域名服务商处加 DNS 记录（HTTPS 证书自动签发）。
