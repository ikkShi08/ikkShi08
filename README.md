# ikkShi08 项目索引

按产品线分类管理。每个项目独立仓库，发布仓只放正式成品与校验信息。

## 项目分类索引

| 分类 | 仓库 | 用途 | 状态 |
|---|---|---|---|
| 盘讯 Panxun | [panxun-releases](https://github.com/ikkShi08/panxun-releases) | 盘讯 Android 版正式发布包与版本存档 | 维护中 |

## 分类与命名规范

- 命名：`<项目>-releases` 为发布仓，`<项目>-docs` 为公开文档，`<项目>-pc-releases` 为电脑版发布仓；实验项目加 `exp-` 前缀，归档项目在描述和 Topics 标明 archived。
- Topics：每个仓库至少标项目名、平台、类型，例如 panxun / android / apk / release；电脑版用 windows / release。
- 发布仓只放正式成品、版本说明和 SHA-256 校验值；不放源码密钥、签名文件、发码工具、激活码和内部资料。
- 新项目上线时在本索引登记分类、用途和状态；下线项目改为“已归档”不直接删除。
