# Blue Launcher 2 - 现代化Minecraft启动器

[![.NET](https://img.shields.io/badge/.NET-8.0-blue.svg)](https://dotnet.microsoft.com/)
[![WPF](https://img.shields.io/badge/WPF-Modern_UI-green.svg)](https://github.com/MahApps/MahApps.Metro)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

一个基于WPF和.NET 8的现代化Minecraft启动器，提供完整的游戏版本管理、账户系统和游戏启动功能。

## ✨ 功能特性

### 🎮 核心功能
- **现代化UI设计** - 基于MahApps.Metro的优雅界面
- **版本管理** - 支持Minecraft所有官方版本下载和管理
- **内置版本支持** - 内置jer21版本，无需额外下载
- **账户系统** - 支持离线账户管理和Microsoft账户（预留接口）
- **智能启动** - 自动Java检测和完整的启动参数构建

### 🔧 高级特性
- **进度跟踪** - 实时显示下载和启动进度
- **日志记录** - 完整的操作日志记录（基于NLog）
- **错误处理** - 完善的异常处理和用户提示
- **MVVM架构** - 清晰的代码结构和可维护性

### 📊 技术栈
- **UI框架**: WPF + MahApps.Metro
- **开发语言**: C# 12.0
- **运行时**: .NET 8.0 Windows
- **架构模式**: MVVM (CommunityToolkit.Mvvm)
- **网络请求**: RestSharp
- **数据处理**: Newtonsoft.Json
- **日志系统**: NLog
- **文件处理**: SharpZipLib

## 🔧 系统需求

### 最低要求
- **操作系统**: Windows 7 SP1 或更高版本
- **内存**: 2GB RAM
- **存储空间**: 500MB 可用空间
- **显示器**: 1024x768 分辨率

### 推荐配置
- **操作系统**: Windows 10/11
- **内存**: 4GB RAM 或更多
- **存储空间**: 2GB 可用空间
- **显示器**: 1920x1080 分辨率

### 运行时依赖
- **.NET Runtime**: .NET 8.0 Desktop Runtime
- **Java Runtime**: Java 8 或更高版本（用于启动Minecraft）

## 📦 安装和使用

### 1. 获取项目

```bash
# 克隆仓库
git clone <repository-url>
cd BlueLauncher2

# 或者直接下载源码包解压
```

### 2. 环境准备

确保系统已安装：
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Java JDK/JRE](https://adoptium.net/) (推荐使用Temurin)

### 3. 编译项目

```bash
# 还原NuGet包
dotnet restore

# 编译项目
dotnet build --configuration Release

# 或者直接运行
dotnet run
```

### 4. 首次使用

1. **启动程序** - 运行 `BlueLauncher.exe`
2. **添加账户** - 在账户管理面板中添加离线账户
3. **选择版本** - 从版本列表中选择或下载游戏版本
4. **启动游戏** - 点击"启动游戏"按钮享受Minecraft

## 🎯 内置版本说明

### jer21 内置版本
项目包含内置的 `jer21` 版本支持：

- **自动识别**: 无需手动下载，启动器会自动识别
- **即开即用**: 放置 `jer21.jar` 到项目根目录即可使用
- **智能启动**: 使用简化的启动参数直接运行

### 添加内置版本
```bash
# 将 jer21.jar 放置到项目根目录
copy jer21.jar BlueLauncher2/

# 重新编译项目
dotnet build
```

## 📁 项目结构

```
BlueLauncher2/
├── BlueLauncher.csproj          # 项目配置文件
├── App.xaml                     # 应用程序入口
├── MainWindow.xaml              # 主窗口UI
├── README.md                    # 项目说明文档
├── NLog.config                  # 日志配置文件
├── jer21.jar                    # 内置游戏版本（可选）
├── Services/                    # 业务服务层
│   ├── GameService.cs          # 游戏管理服务
│   ├── AccountService.cs       # 账户管理服务
│   ├── JavaService.cs          # Java检测服务
│   └── MinecraftDownloadService.cs # 下载服务
├── ViewModels/                  # MVVM视图模型
│   └── MainWindowViewModel.cs  # 主窗口视图模型
├── Models/                      # 数据模型
│   ├── AccountModel.cs         # 账户数据模型
│   └── GameModel.cs            # 游戏数据模型
├── Converters/                  # WPF值转换器
│   └── ValueConverters.cs      # UI绑定转换器
└── Resources/                   # 资源文件
```

## 🔧 开发信息

### 构建要求
- **IDE**: Visual Studio 2022 或更高版本
- **SDK**: .NET 8.0 SDK
- **目标框架**: net8.0-windows

### 主要依赖包

| 包名 | 版本 | 用途 | 许可证 |
|------|------|------|--------|
| MahApps.Metro | 2.4.9 | WPF现代化UI | MIT |
| ControlzEx | 4.5.0 | MahApps.Metro依赖 | MIT |
| Newtonsoft.Json | 13.0.3 | JSON序列化 | MIT |
| RestSharp | 107.3.0 | HTTP客户端 | Apache-2.0 |
| CommunityToolkit.Mvvm | 8.2.2 | MVVM工具包 | MIT |
| NLog | 5.2.5 | 日志框架 | BSD-3-Clause |
| SharpZipLib | 1.3.3 | 压缩库 | MIT |

### 开发命令

```bash
# 清理构建
dotnet clean

# 发布应用
dotnet publish --configuration Release --runtime win-x64 --self-contained false

# 运行测试（如果有）
dotnet test
```

## 🐛 故障排除

### 常见问题

**Q: 启动器无法启动Minecraft**
A: 检查Java是否正确安装，运行 `java -version` 确认

**Q: 版本下载失败**
A: 检查网络连接，确保防火墙允许程序访问网络

**Q: UI显示异常**
A: 确保系统支持WPF，尝试更新显卡驱动

**Q: 内置版本无法识别**
A: 确认 `jer21.jar` 文件存在于程序目录中

### 日志查看

程序日志保存在：
- `%APPDATA%\BlueLauncher\logs\` - 应用程序日志
- 控制台输出 - 实时调试信息

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

- [MahApps.Metro](https://github.com/MahApps/MahApps.Metro) - 优秀的WPF UI框架
- [Minecraft](https://www.minecraft.net/) - 最好的沙盒游戏
- [Mojang](https://www.mojang.com/) - Minecraft的创造者

## 📞 联系方式

- 项目主页: [GitHub Repository]
- 问题反馈: [Issues]
- 邮箱: your-email@example.com

---

**享受Minecraft的乐趣！ 🎮✨**
```

### 4. 运行项目

```bash
dotnet run
```

## 📁 项目结构

```
BlueLauncher/
├── Models/          # 数据模型
├── ViewModels/      # 视图模型 (MVVM)
├── Views/           # UI视图
├── Services/        # 业务逻辑服务
├── Resources/       # 资源文件
├── App.xaml         # 应用程序入口XAML
├── MainWindow.xaml  # 主窗口UI
└── BlueLauncher.csproj  # 项目文件
```

## 🔌 插件/扩展说明

### 已安装的核心库：

1. **MahApps.Metro** - 提供现代化的Metro设计风格
   - 包含Brushes、样式、主题
   - 提供MetroWindow等自定义控件

2. **Newtonsoft.Json** - JSON序列化/反序列化
   - 用于配置文件处理
   - API数据解析

3. **RestSharp** - HTTP客户端库
   - 用于与Minecraft API通信
   - 获取版本信息、皮肤等

4. **NLog** - 日志记录框架
   - 异步日志写入
   - 支持多种日志输出目标

## 📝 开发指南

### 添加新的服务

在 `Services/` 文件夹中创建新的服务类：

```csharp
public interface INewService
{
    void DoSomething();
}

public class NewService : INewService
{
    private static readonly NLog.Logger Logger = NLog.LogManager.GetCurrentClassLogger();
    
    public void DoSomething()
    {
        Logger.Info("执行操作...");
    }
}
```

### 添加新的ViewModel

在 `ViewModels/` 文件夹中创建新的ViewModel类，继承合适的基类或实现INotifyPropertyChanged

### 创建新的页面

在 `Views/` 文件夹中添加新的UserControl或Window

## 🐛 故障排除

### 问题：找不到Java
**解决方案：** 确保已安装Java并将其添加到系统PATH中

### 问题：编译错误
**解决方案：** 运行 `dotnet restore` 确保所有依赖都已下载

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交问题报告和拉取请求！

---

**注意：** 这是一个开发中的项目模板，需要进一步完善游戏启动逻辑、账户管理等功能。
