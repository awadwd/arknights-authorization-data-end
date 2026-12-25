# arknights-authorization-data-end

《明日方舟：终末地》通行证盒号数据仓库（GitHub 镜像 / 主用源）。

- 原始数据上游：<https://gitcode.com/huangjinzhou1/ArknightsAuthorization_Series_End>
- 主仓库（方舟本家）：<https://github.com/awadwd/arknights-authorization-data>
- 客户端：`awadwd/arknights-authorization-tool`（`package_ArknightEnds` 分包）

## 文件

| 文件 | 说明 |
| --- | --- |
| `Box_Id.json` | 盒号 / 干员 / 官方大图 / 发售日期 / 类型 |
| `image/` | 干员头像缓存（`avatar-<n>.<hash>.png`） |

## 可用直链

```
https://raw.githubusercontent.com/awadwd/arknights-authorization-data-end/refs/heads/main/Box_Id.json
https://cdn.jsdelivr.net/gh/awadwd/arknights-authorization-data-end@main/Box_Id.json
```

## 字段约定

- `Box_id`：盒号（`1.0`~`4.0` 为白名单凭证；`管理员凭证*` 为管理员凭证；`*SP` 为 SP 系列）
- `Box_type`：`normal` 常规款 / `whitelist` 白名单凭证 / `sp` SP 系列款 / `special` 特别通行认证 / `cooperation` 联动款 / `ambience` 音律联觉通行证
- `Box_ImageUrl`：官方盒号大图，暂无时留空字符串
- `characterN`：`name` / `imageUrl` / `hotcharacter` / `market_price`

## 维护约定

- `Box_Id.json` 不要出现重复 `Box_id`。
- 旧仓库名 `awadwd/ArknightsAuthorization_Series_End` 不再维护，请勿使用。
