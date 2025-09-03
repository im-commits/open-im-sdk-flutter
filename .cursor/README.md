# Cursor IDE 配置说明

## FVM Flutter 配置

此项目已配置为自动使用 FVM (Flutter Version Management)。

### 配置文件说明

- **settings.json**: 项目级别设置，配置终端别名和 Flutter SDK 路径
- **tasks.json**: 预定义的 Flutter 任务，都使用 fvm 前缀
- **extensions.json**: 推荐的扩展插件

### 使用方法

1. **终端命令**: 在 Cursor 集成终端中，`flutter` 命令会自动映射为 `fvm flutter`
2. **快捷任务**: 使用 `Cmd+Shift+P` (macOS) 打开命令面板，搜索 "Tasks: Run Task" 选择预设任务
3. **调试运行**: F5 或使用调试面板启动应用

### 可用任务

- Flutter: Run - 运行应用
- Flutter: Build APK - 构建 APK
- Flutter: Clean - 清理项目
- Flutter: Pub Get - 获取依赖

### 手动命令

如果需要手动执行命令，请使用：
```bash
fvm flutter run
fvm flutter build apk
fvm flutter clean
fvm flutter pub get
```
