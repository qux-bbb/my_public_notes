# Orca

Orca要解决这样的问题：当你有多个 AI Agent 帮你写代码时，如何高效地管理、审查和协调它们。

官网: https://orca.dev/  
github地址: https://github.com/stablyai/orca

Orca, /ˈɔːrkə/, 发音像“奥科”，意思是虎鲸

如果Orca未识别已安装的OpenCode，命令行修改成下面的形式即可(注意使用真实的用户名)：
```r
C:\Users\<username>\AppData\Local\Programs\OpenCode\resources\opencode-cli.exe
```

优点：
- 安全检查Bot，可以检查出一些问题
- 工作区板，方便看到哪些需要做，哪些正在做，哪些做完了
  - 这个功能被关掉了...得让AI改配置数据库才能打开，替代功能是工作区的按状态分组，还可以

缺点：
- btw功能在当前回复完成后才可用

打开工作区版的方法：
```
%AppData%\orca\profiles\local-default\profile-state.db
profile_state_documents.payload是一个json字符串
在json字符串里找到 workspaceBoardAvailable, 修改为 true
重启Orca，工作区版按钮应该就显示了
```

信息来源: https://www.bilibili.com/video/BV11oag6dEyt
