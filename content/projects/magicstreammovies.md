---
type: project
slug: magicstreammovies
name: MagicStreamMovies
summary: 电影管理与推荐后端，结合规则排序和自然语言偏好解析，提供认证、推荐会话与反馈记录。
techStack: [Go, Gin, MongoDB, JWT, LangChainGo, Docker Compose]
codeUrl: https://github.com/reuien/MagicStreamMovies
demoUrl: null
coverImageUrl: null
sortOrder: 2
---
## 项目介绍

MagicStreamMovies 是一个电影管理与推荐后端服务，提供用户认证、电影信息管理、基于用户偏好的规则推荐，以及基于自然语言的电影推荐。

## 关键设计

### 组合推荐来源

并行获取类型匹配和高排名电影，合并、去重并进行加权排序与类型多样化调整。当一个来源失败时，仍可使用另一个来源提供候选结果。

### 解析自然语言偏好

通过模型将用户的观影需求提取为结构化偏好，校验 JSON 和字段；解析失败时尝试修复，再结合 MongoDB 查询电影数据。

### 会话与反馈

支持记录推荐会话及用户反馈，并使用 Docker Compose 编排后端和数据库。
