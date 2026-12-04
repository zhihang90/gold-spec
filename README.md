# gold-spec · 黄金销售项目需求文档（唯一真相源）

用户端（H5）与管理端共用同一套需求文档。两个原型项目通过 git submodule 引用本仓，各自构建时都渲染**完整文档**（含对端内容）。

## 目录结构

```
gold-spec/
  业务全景与状态机目录_V1.0.md   # 需求文档本体（主入口，根目录）
  content/                        # 各模块需求文档（按业务域划分，不按端划分）
  shell/panel.css                 # 评审面板样式（两端共用）
  vendor/mermaid.min.js           # 流程图渲染（两端共用）
  pre-render.mjs                  # mermaid 预渲染（两端共用）
```

> `panel.js` 与 `build.mjs` 因两端有差异，保留在各原型项目内，不在此共享。

## front matter 端归属约定

一篇模块文档可同时覆盖用户端与管理端。路由按端声明，构建/校验时只校验当前项目对应端的路由是否真实存在，对端路由不参与校验但正文照常完整渲染：

```yaml
id: auth
title: 认证（个人实名与企业认证）
group: 认证
order: 20
routes:                # 两端共用路由（无则省略）
routes.user:           # 仅用户端原型存在的路由
  - /me/enterprise/base-info
routes.admin:          # 仅管理端原型存在的路由
  - /admin/enterprise-verify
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
9. 黄金回收
10. 行情资讯与金价提醒
11. 我的、消息与客服
12. 系统管理（管理端专属）
13. 营销中心（管理端专属）
14. 风控管理（管理端专属）
15. 运营报表（管理端专属）

业务状态机（SM-xx）与跨域事件（E-xx）只在主文档定义一次，各模块引用不重写。

## 原型项目引用方式

```bash
# 首次克隆原型项目后
git submodule update --init --recursive
# 拉取文档最新
git submodule update --remote docs/spec
```
