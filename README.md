<p align="center">
    <img alt="logo" src="https://ly-charts.netlify.app/common/logo.png" width="120" height="120" style="margin-bottom: 10px;">
</p>
<h3 align="center" style="margin: 30px 0 30px;font-weight: bold;font-size:40px;">零云®lyCharts</h3>
<h3 align="center">新一代跨端uni-app图表库</h3>

<p align="center">
    <img alt="version" src="https://img.shields.io/badge/version-26.0.11-blue.svg">
    <img alt="license" src="https://img.shields.io/badge/license-MIT-green.svg">
    <img alt="uni-app" src="https://img.shields.io/badge/uni--app-4.66+-orange.svg">
</p>

> ⚠️ **重要说明**：本项目是基于 [零云团队](https://github.com/ijry/lyCharts) 的 lyCharts 图表库的拷贝版本。本项目并非零云团队官方版本，如有问题可参考官方文档或联系零云团队。

## 📖 简介

零云®lyCharts 是 [uni-app](https://uniapp.dcloud.io/) 生态优秀的图表库，以兼容 ECharts 的 API 为目标，提供全面的组件和便捷的接口，让您在 uni-app 项目中轻松实现数据可视化。

### ✨ 特性

- 🎨 **丰富的图表类型**：支持折线图、柱状图、山峰图、饼图、雷达图、散点图、仪表盘等多种图表类型
- 🔄 **ECharts API 兼容**：API 接口尽量兼容 ECharts，降低学习成本
- 📱 **跨平台支持**：完美支持小程序、H5、iOS App、Android App 等多个平台
- 🎯 **nvue 和 vue 双支持**：同时支持 nvue 页面和 vue 页面
- 🚀 **轻量高效**：针对移动端优化，体积小巧，性能优异
- 💪 **持续更新**：活跃的社区和持续的版本迭代

## 📦 安装

### 方式一：通过 uni_modules 安装（推荐）

1. 在 [DCloud 插件市场](https://ext.dcloud.net.cn/) 搜索 `ly-charts`
2. 点击下载插件到项目
3. 在 `pages.json` 中配置组件

### 方式二：通过 npm 安装

```bash
npm install ly-charts
```

### 方式三：手动安装

1. 下载或克隆本项目到 `uni_modules` 目录
2. 在 `pages.json` 中配置组件

## 🚀 快速开始

### 1. 引入组件

在 `pages.json` 中配置组件：

```json
{
  "easycom": {
    "autoscan": true,
    "custom": {
      "^ly-charts-(.*)": "@/uni_modules/ly-charts/components/ly-charts-$1/ly-charts-$1.vue"
    }
  }
}
```

### 2. 使用示例

#### 折线图示例

```vue
<template>
  <view class="chart-container">
    <ly-charts-line 
      :option="lineOption" 
      :height="400"
      :width="'100%'"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      lineOption: {
        xAxis: {
          type: 'category',
          data: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
        },
        yAxis: {
          type: 'value'
        },
        series: [{
          data: [820, 932, 901, 934, 1290, 1330, 1320],
          type: 'line'
        }]
      }
    }
  }
}
</script>
```

#### 柱状图示例

```vue
<template>
  <view class="chart-container">
    <ly-charts-bar 
      :option="barOption" 
      :height="400"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      barOption: {
        xAxis: {
          type: 'category',
          data: ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
        },
        yAxis: {
          type: 'value'
        },
        series: [{
          data: [120, 200, 150, 80, 70, 110, 130],
          type: 'bar'
        }]
      }
    }
  }
}
</script>
```

## 📊 支持的图表类型

| 图表类型 | 组件名称 | 说明 |
|---------|---------|------|
| 折线图 | `ly-charts-line` | 适用于展示数据趋势 |
| 柱状图 | `ly-charts-bar` | 适用于数据对比 |
| 饼图 | `ly-charts-pie` | 适用于占比分析 |
| 雷达图 | `ly-charts-radar` | 适用于多维度数据展示 |
| 散点图 | `ly-charts-scatter` | 适用于相关性分析 |
| 仪表盘 | `ly-charts-gauge` | 适用于进度/指标展示 |
| 通用图表 | `ly-charts` | 通用图表组件 |

## 🌐 平台兼容性

| 平台 | 支持情况 | 说明 |
|------|---------|------|
| 微信小程序 | ✅ 完全支持 | 推荐使用 |
| 支付宝小程序 | ✅ 完全支持 | |
| 头条小程序 | ✅ 完全支持 | |
| QQ小程序 | ✅ 完全支持 | |
| 百度小程序 | ⚠️ 部分支持 | |
| 快手小程序 | ⚠️ 部分支持 | |
| 京东小程序 | ⚠️ 部分支持 | |
| H5 | ✅ 完全支持 | Safari、Chrome |
| App (Vue) | ✅ 完全支持 | Android、iOS、HarmonyOS |
| App (nvue) | ✅ 完全支持 | Android、iOS、HarmonyOS |

## 📚 文档

- 📖 [官方文档](https://ly-charts.netlify.app/) - 完整的使用文档和 API 参考
- 📝 [更新日志](https://ly-charts.netlify.app/guide/changelog.html) - 查看版本更新记录
- 🔄 [升级指南](https://ly-charts.netlify.app/guide/changeGuide.html) - 版本升级注意事项
- 👥 [关于我们](https://ly-charts.netlify.app/cooperation/about.html) - 了解更多信息

## 💬 交流反馈

> **注意**：本项目为拷贝版本，如需技术支持或反馈问题，请访问零云团队官方渠道：
> - 官方 QQ 群：[点此跳转](https://ly-charts.netlify.app/lyCharts/guide/addQQGroup.html)
> - 官方 GitHub：[https://github.com/ijry/lyCharts](https://github.com/ijry/lyCharts)

## 🤝 贡献指南

> **说明**：本项目为基于零云团队 lyCharts 的拷贝版本，主要用于项目内部使用。如需贡献代码或反馈问题，建议优先提交到零云团队官方仓库：[https://github.com/ijry/lyCharts](https://github.com/ijry/lyCharts)

### 原项目贡献指南

零云团队非常乐意接受各位的优质 PR，但在此之前希望您了解：

> lyCharts 是一个需要兼容多个平台的图表库（小程序、H5、iOS App、Android App），包括 nvue 页面和 vue 页面。
> 
> 在修复 bug 并提交 PR 之前，请尽可能在以下平台测试兼容性：
> - 微信小程序
> - H5（Chrome、Safari）
> - App（Android、iOS）
> - nvue 页面（如适用）
> 
> 最好能携带测试截图以方便审核。非常感谢您的贡献！

### 贡献步骤（原项目）

1. Fork [零云团队官方仓库](https://github.com/ijry/lyCharts)
2. 创建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🙏 致谢

本项目基于 [零云团队](https://github.com/ijry/lyCharts) 开发的 lyCharts 图表库，感谢零云团队及所有为 lyCharts 做出贡献的开发者和用户！

**原项目信息：**
- 官方仓库：[https://github.com/ijry/lyCharts](https://github.com/ijry/lyCharts)
- 官方文档：[https://ly-charts.netlify.app/](https://ly-charts.netlify.app/)
- 官方插件市场：[DCloud 插件市场](https://ext.dcloud.net.cn/)

---

<p align="center">
    本项目为拷贝版本，原项目由 零云团队 开发维护
</p>