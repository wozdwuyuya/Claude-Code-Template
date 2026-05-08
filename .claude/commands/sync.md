请执行以下 Git 同步流程：
1. 运行 `git status` 和 `git diff` 分析代码修改。
2. 运行 `git add .`。
3. 根据分析结果，用中文按照 Conventional Commits 规范生成 Commit Message，并融入参数：$ARGUMENTS
4. 运行 `git commit -m`。
5. 成功后，提醒我手动 `git push origin main`。
