# 好评生成器小程序

> 扫码绑定店铺，AI智能生成店铺好评内容

## 功能特性

- 📱 **扫码绑定**：微信扫码快速绑定店铺
- ✨ **多选项好评**：10种店铺好评特点可多选
- 📝 **字数控制**：100-300字自由调节
- 🤖 **AI生成**：智能组合生成个性化好评
- 📋 **一键复制**：好内容直接复制到剪贴板

## 目录结构

```
好评生成器小程序/
├── app.js              # 小程序入口
├── app.json            # 小程序全局配置
├── app.wxss            # 小程序全局样式
├── project.config.json # 项目配置文件
├── sitemap.json        # sitemap配置
└── pages/
    └── index/
        ├── index.js    # 主页面逻辑
        ├── index.json  # 主页面配置
        ├── index.wxml  # 主页面结构
        └── index.wxss  # 主页面样式
```

## 使用说明

### 1. 安装微信开发者工具

下载并安装 [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)

### 2. 导入项目

1. 打开微信开发者工具
2. 点击「导入项目」
3. 选择本项目文件夹
4. 填写 AppID（没有可使用测试号）

### 3. 编译运行

1. 点击「编译」按钮
2. 在模拟器或真机上预览

### 4. 发布上线

1. 在微信开发者工具中点击「上传」
2. 登录 [微信公众平台](https://mp.weixin.qq.com/) 
3. 提交审核
4. 审核通过后即可发布

## 二维码配置

### 生成带参数的二维码

商户可生成包含店铺信息的二维码：
```
https://your-domain.com/pages/index/index?shop=店铺名称&desc=店铺描述
```

### 使用草料二维码

1. 访问 [草料二维码](https://cli.im/)
2. 输入上述格式的链接
3. 生成二维码
4. 打印或分享给顾客

## API对接（如需真实AI生成）

如需接入真实AI生成能力，可将 `index.js` 中的 `generateReview` 方法替换为调用后端API：

```javascript
// 调用后端AI生成接口
wx.request({
  url: 'https://your-api.com/generate-review',
  method: 'POST',
  data: {
    shopName: shopInfo.name,
    features: selectedFeatures,
    wordCount: wordCount
  },
  success: (res) => {
    this.setData({
      reviewContent: res.data.review,
      loading: false,
      showResult: true
    })
  }
})
```

## 技术栈

- 微信小程序框架
- WXML + WXSS + JavaScript
- 无需额外依赖

## 注意事项

1. 需申请微信小程序账号
2. 如使用扫码功能，需配置服务器域名
3. AI生成部分为前端模拟，实际项目中建议后端实现

## License

MIT