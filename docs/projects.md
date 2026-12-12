# 项目经历

## Lab4：基于 GitHub Actions 与 Jenkins 的 DevOps 实践

**2026 年 12 月**

- 使用 Maven 管理 Java 项目，将 Debug 后的颜色分类程序与 JUnit 5 单元测试纳入标准工程结构
- 编写 `.github/workflows/ci.yml`，实现 push 触发 JDK 17 环境下的自动化测试，并通过缓存 Maven 本地仓库缩短构建时间
- 编写 `auto-merge.yml`，在 PR 自动测试通过后合并到 main 分支
- 使用 MkDocs + Material 主题搭建个人主页，通过 GitHub Actions 构建并部署到 GitHub Pages
- 配置 Jenkins Freestyle 任务，使用 Poll SCM 定时轮询仓库，构建后通过 GitHub CLI 自动创建 Pull Request

## Lab2：Java 程序 Debug 与单元测试

**2026 年 11 月**

修复颜色分类程序中数组长度、语句结束符、元素访问与循环语法 4 处错误，并为其编写等价类与边界值结合的测试用例集。
