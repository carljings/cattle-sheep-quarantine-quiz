# 🐄🐑 牛羊屠宰检疫员考试刷题系统

> 已部署至 [carljings.top/quiz/](https://carljings.top/quiz/)
> 
> 依据《中华人民共和国动物防疫法》《牛屠宰检疫规程》《羊屠宰检疫规程》（农牧发〔2023〕16号）编写

## 📋 项目简介

本系统是为**牛羊屠宰检疫员资格考试**打造的在线学习与模拟考试平台，纯静态网站（HTML + JS），无需后端，开箱即用。

## ✨ 功能特性

- **600道精编题目**：覆盖法律法规、牛/羊检疫规程、疫病知识、操作技能五大模块
- **学习模式**：逐题练习，即时判分，附带法规依据和解析
- **模拟考试**：随机组卷，限时答题，自动评分
- **学习资料页**：13份官方法规PDF下载、B站视频课程、外部真题题库
- **手机适配**：响应式设计，支持移动端流畅刷题
- **离线加载**：单页应用架构，加载后可离线使用

## 📁 项目结构

```
quiz-site/
├── index.html              # 主应用（首页/学习模式/模拟考试/考试指南）
├── docs.html               # 学习资料页（PDF下载/视频课程/知识解析）
├── data/
│   ├── questions.js        # 题库数据（700题，JSON格式）
│   └── questions.json      # 题库JSON原始文件
└── docs/                   # 官方法规PDF（服务器端）
    ├── animal-epidemic-prevention-law.pdf
    ├── quarantine-procedures-22.pdf
    ├── cattle-quarantine-guide.pdf
    ├── sheep-quarantine-procedure.pdf
    ├── ...
```

## 📊 题库统计

| 模块 | 题目数 |
|------|--------|
| 法律法规 | 130 |
| 牛检疫规程 | 100 |
| 羊检疫规程 | 90 |
| 疫病知识 | 140 |
| 操作技能 | 140 |
| **合计** | **600** |

题型分布：单选 393 / 多选 86 / 判断 121

## 🚀 部署方式

### 方式一：直接部署（推荐）

将文件上传到任意Web服务器（nginx/Apache）即可：

```bash
# 复制到服务器
scp -r quiz-site/ root@your-server:/var/www/quiz/

# nginx 配置
location /quiz/ {
    alias /var/www/quiz/;
    index index.html;
}
```

### 方式二：GitHub Pages

```bash
# Fork 本仓库 → Settings → Pages → Source: main branch
```

### 方式三：本地运行

```bash
# 任意静态文件服务器
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 🛠 技术栈

- 纯 HTML5 + CSS3 + Vanilla JavaScript（零依赖）
- Single Page Application（SPA）架构
- CSS变量设计系统
- IntersectionObserver 无限滚动
- 响应式设计（移动优先）

## 📚 学习资料来源

题库和资料的权威来源：
- 农业农村部官网（农牧发〔2023〕16号）
- 联合国粮农组织法律数据库（FAOLEX）
- 中国兽药信息网
- 执业兽医资格证考试历年真题
- 全国职业院校技能大赛检疫检验赛项试题
- 福建省农业农村厅检疫检验员样题

## 📄 License

MIT License - 仅供学习交流使用

## 🔗 相关链接

- [在线访问](https://carljings.top/quiz/)
- [农业农村部畜牧兽医局](https://xmsyj.moa.gov.cn)
- [中国兽药信息网](http://www.ivdc.org.cn)
