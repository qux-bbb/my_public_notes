# git---约定式提交

keywords: git 提交规范 commit规范

Conventional Commits, 约定式提交，一种用于给提交信息增加人机可读含义的规范。

官网: https://www.conventionalcommits.org/zh-hans/v1.0.0/

一些提交类型：
1. fix: 类型 为 fix 的提交表示在代码库中修复了一个 bug（这和语义化版本中的 PATCH 相对应）；
2. feat: 类型 为 feat 的提交表示在代码库中新增了一个功能（这和语义化版本中的 MINOR 相对应）；
3. build: 用于修改项目构建系统，例如修改依赖库、外部接口或者升级 Node 版本等；
4. chore: 用于对非业务性代码进行修改，例如修改构建流程或者工具配置等；
5. ci: 用于修改持续集成流程，例如修改 Travis、Jenkins 等工作流配置；
6. docs: 用于修改文档，例如修改 README 文件、API 文档等；
7. style: 用于修改代码的样式，例如调整缩进、空格、空行等；
8. refactor: 用于重构代码，例如修改代码结构、变量名、函数名等但不修改功能逻辑；
9. perf: 用于优化性能，例如提升代码的性能、减少内存占用等；
10. test: 用于修改测试用例，例如添加、删除、修改代码的测试用例等。
