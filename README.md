# 实验一：Flutter 环境搭建与入门

## 项目描述
Flutter 增强版计数器应用，在默认计数器模板基础上添加了缩放动画、重置功能和状态信息展示。

## 运行方式
```bash
flutter pub get
flutter run -d linux
```

## 技术栈
- Flutter 3.27.0 / Dart 3.6.0
- Material Design 3
- AnimationController + Tween 动画
- StatefulWidget 状态管理

## 功能
- 计数器增减（+/- 按钮）
- 缩放脉冲动画（easeInOut 曲线）
- 重置功能
- 状态信息卡片（奇偶性、质数判断）

## 项目结构
```
experiment1_flutter/
├── lib/main.dart          # 主程序
├── pubspec.yaml           # 依赖配置
└── test/widget_test.dart  # 单元测试
```
