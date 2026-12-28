# gold-spec · 黄金销售项目需求文档（唯一真相源）

用户端（H5）需求文档的唯一真相源。原型项目通过 git submodule 引用本仓，构建时渲染完整文档。管理端需求文档待管理端重写后补充。

## 目录结构

```
gold-spec/
  业务全景与状态机目录_V1.0.md   # 需求文档本体（主入口，根目录）
  content/                        # 各模块需求文档（按业务域划分）
  shell/panel.css                 # 评审面板样式
  vendor/mermaid.min.js           # 流程图渲染
  pre-render.mjs                  # mermaid 预渲染
```

> `panel.js` 与 `build.mjs` 因原型项目有差异，保留在各原型项目内，不在此共享。

## front matter 路由声明

模块文档在 front matter 中声明对应路由，构建/校验时校验声明的路由在当前原型中真实存在：

```yaml
id: auth
title: 认证（个人实名与企业认证）
group: 认证
order: 20
routes.user:           # 用户端原型存在的路由
  - /me/enterprise/base-info
```

## 模块划分（固定顺序）

1. 业务全景与状态机目录（主文档）
2. 全局约定
3. 注册登录与账号安全
4. 认证（个人实名与企业认证）
5. 买金交易
6. 订单与售后（含发票）
7. 钱包
8. 企业买金与提货核销
9. 行情资讯与金价提醒
10. 我的、消息与客服

业务状态机（SM-xx）与跨域事件（E-xx）只在主文档定义一次，各模块引用不重写。

## 原型项目引用方式

```bash
# 首次克隆原型项目后
git submodule update --init --recursive
# 拉取文档最新
git submodule update --remote docs/spec
```
