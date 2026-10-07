# WXRKZ Todo List · 番茄钟待办小程序

一个微信小程序：**番茄钟专注计时 + 待办清单 + 任务记录统计**，数据保存在本地缓存中，无需后端。

## 功能

| 页面 | 说明 |
| --- | --- |
| **专注**（`pages/index`） | 圆环进度的番茄钟，可自定义任务名，支持工作 / 休息两种计时 |
| **待办**（`pages/todos`） | 添加、完成 / 重开、删除待办，显示剩余数量，一键全部完成 |
| **记录**（`pages/logs`） | 专注记录列表，用 wxCharts 环形图统计工作与休息次数 |
| **我**（`pages/setting`） | 个人页；`setmore` 子页可用滑块设置工作（1–60 分钟）与休息（1–30 分钟）时长，关于页（`about`） |

## 技术栈

- 微信小程序原生框架（WXML / WXSS / JS）
- [WeUI](https://github.com/Tencent/weui-wxss) 扩展库（`useExtendedLib`）
- [wxCharts](https://github.com/xiaolin3303/wx-charts) 图表
- 数据存储：`wx.setStorageSync` / `wx.getStorageSync`

## 目录结构

```
WXRKZ_todo_list/
├── app.js / app.json / app.wxss    全局入口、页面与 tabBar 配置、全局样式
├── pages/
│   ├── index/      专注计时
│   ├── todos/      待办清单
│   ├── logs/       任务记录
│   ├── setting/    我的 / 设置（含 setmore 子页）
│   └── about/      关于
├── utils/          util.js、wxcharts.js
├── image/          tabBar 图标等
└── project.config.json
```

## 运行

1. 安装 [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)。
2. 导入项目，目录选择仓库里的 `WXRKZ_todo_list/` 文件夹。
3. AppID 可使用自己的，或选择「测试号」。
4. 点击「编译」即可在模拟器中预览。
