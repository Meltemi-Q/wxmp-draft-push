---
name: wxmp-draft-push
description: 微信公众号草稿推送规范。用于"推草稿箱""推公众号文章""发贴图/小绿书"这类场景，覆盖文章 news（紫色主题）、贴图 newspic 两种类型，重点避免编码乱码、图片地址失效、标题超长、重复推送、以及把 API 不支持的纯文字贴图硬推过去。
---

# 公众号草稿推送

## 何时用

- 用户说"推草稿箱"
- 需要把文章推到微信公众号草稿箱
- 需要推贴图 / 小绿书 `newspic`
- 需要检查推送为什么失败

## 先判断类型

| 类型 | 特征 | 排版 |
|------|------|------|
| **文章 `news`** | 长内容、多段落、有图 | 紫色主题 HTML |
| **贴图 `newspic`** | 短内容、朋友圈风格 | 纯文本 + 图片，无 HTML |

如果是"纯文字贴图"，先停一下：
- `newspic` 的 `image_info` 必填
- API 不支持零图片贴图
- 纯文字只能走公众号 App 前端的"文字海报"入口

## 标准步骤

1. **图片先传微信，不要直接塞本地图或第三方图**
   - 文章内图：走 `media/uploadimg`
   - 封面图：走 `material/add_material?type=image`
   - 只有微信自己的图链更稳

2. **文章用紫色主题渲染 HTML**
   紫色主题样式规范见 `wxmp-article-pipeline` SKILL。
   关键：h2 紫色标题、blockquote 紫色引用、紫色渐变背景、图片圆角+阴影。

3. **发草稿时别用会把中文转义的写法**
   稳妥写法：
   ```python
   json_str = json.dumps(payload, ensure_ascii=False)
   requests.post(url, data=json_str.encode("utf-8"),
                 headers={"Content-Type": "application/json; charset=utf-8"})
   ```

4. **标题长度控制**
   - 文章：≤ 64 个字符
   - 贴图：≤ 20 个中文字符

5. **去重检查（重要！）**
   推送前先 `draft/batchget` 检查草稿箱，同标题已存在则**告知用户等确认**，不要重复推。

6. **推完必须看真实返回**
   至少确认：`media_id` 或草稿 ID、接口成功返回。

## 别再踩的坑

- 用本地路径、相对路径、第三方图链 → 微信会吞图
- 用 `json=payload` → 中文乱码
- `thumb_media_id` 为空 → 接口直接失败
- 环境变量名写错，尤其 `WXMP_APPSECRET`
- 把纯文字贴图当成 API 能做 → 白跑一圈
- **同一篇推多次** → 草稿箱堆满重复稿

## 完成前检查

- [ ] 图片都已上传到微信素材库（mmbiz.qpic.cn）
- [ ] 类型分清了 `news` 和 `newspic`
- [ ] 标题长度在限制内
- [ ] 草稿箱无同标题重复稿
- [ ] 返回值有真实成功证据

## 本地入口

- 凭据：`/root/.openclaw/secrets/wxmp-yulong.env`
- 贴图脚本：`/root/.openclaw/workspace-main/scripts/push_imagetext_draft.py`
- 文章脚本：`/root/.openclaw/skills/wxmp-article-pipeline/scripts/push_article.py`
- 详细样式规范：`/root/.openclaw/skills/wxmp-article-pipeline/SKILL.md`
