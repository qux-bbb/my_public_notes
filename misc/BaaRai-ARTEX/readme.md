# BaaRai-ARTEX

ARTEX是一个智能体渗透测试工具。

名称来源可能是这个: Autonomous Reconnaissance and Testing Execution, 自主侦察与测试执行

原仓库是 https://github.com/Autumn-27/ARTEX, 工具被攻击者利用攻击韩国银行，为避免风险，作者删除了原仓库  
当前最多星的fork是: https://github.com/BaaRai/ARTEX

安装如果有网络问题，可以让AI看看


## 连接失败：endpoint URL host is not allowed
如果配置模型时基础URL里有局域网ip，比如“http://192.168.116.1:9787/v1”，会报错不允许

1. 修改 `.env`：

```env
ARTEX_LLM_PRIVATE_ENDPOINTS=192.168.116.1:9787
```

2. 重新创建 `artex` 容器，使新环境变量生效：

```bash
docker compose up -d --no-build artex
```
