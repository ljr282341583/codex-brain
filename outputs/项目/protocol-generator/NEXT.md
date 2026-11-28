# NEXT — protocol-generator

最近更新 2026-11-28 23:11:42（Asia/Shanghai），Codex。

## 当前状态

方案一 v5.10.2 已交付，项目公开仓库 main 已同步并核对远端。开发基线 600b5f37f896a7c92c963f82162f8f23dd715e1f，本轮最终提交 [4ff6b3f](https://github.com/ljr282341583/protocol-generator/commit/4ff6b3fd4f0371f33441b3c172b819040b2b731f)。

保留原版界面。现在可在左侧新建和独立切换案件、归档与恢复、确认删除草稿。编辑过的条款受保护，文书输出前可定位核对，长条款可使用上下移及拖拽。

本轮更新统一方案二为「授权码版（设备绑定）」。项目公开仓库 main 已核对至 [29662dd](https://github.com/ljr282341583/protocol-generator/commit/29662dd801d300d6cd3e18bb03b8ca3997898c0c)。V6.0、V6.2、V6.3 集中保存在 README 的「授权码版版本记录」。原 HTML 路径继续使用。

## 接手入口

从项目 main 的 README.md、docs/ACCEPTANCE.md 和方案一启动码目录开始。离线打开正式 HTML。需要迁移旧案时，在旧版备份当前案件，再到新版导入。

## 验证与遗留

- 正式 HTML 的 SHA-256 为 fdb3f31fcac299bc22e5edbfba6ea41509043060cb4e215742dbdb7d85b62811。
- Edge 50 项通过，覆盖真实迁移、23 案滚动、案名更新及七种 DOCX 下载。WPS 24 页逐页与旧版一致。Microsoft Word 与移动真机尚未实测。
- 第 4 点延期。390 像素下的两处旧页面溢出和收据模板拆行为已确认遗留，详见验收表。
- 仓库保留正式单文件、README、决策与验收摘要。测试案件备份、生成文书、浏览器配置及全量材料保存在原工作区。
