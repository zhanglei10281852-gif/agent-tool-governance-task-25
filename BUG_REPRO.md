# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

开发者与安全审核员并发进入服务时，偶尔会互换 principal，随后审计 actor 和权限判断一起串号，串行请求一直正常。请修复请求间的身份隔离。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/agent-tool-governance-task-25
- 仓库地址：https://github.com/zhanglei10281852-gif/agent-tool-governance-task-25.git
- parent SHA：b8194aed970c6dc1c49f9adb30c293da7de3654e

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/agent-tool-governance-task-25.git bug-repro
cd bug-repro
git checkout --detach b8194aed970c6dc1c49f9adb30c293da7de3654e
go test ./internal/requestmeta -run ^TestConcurrentRequestPrincipalsRemainIndependent$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/requestmeta -run ^TestConcurrentRequestPrincipalsRemainIndependent$ -count=1
--- FAIL: TestConcurrentRequestPrincipalsRemainIndependent (0.00s)
    annotation_intake_behavior_test.go:72: request principal = {UserID:ml-request Email: DisplayName: Role:agent_developer SessionID:}, want {UserID:review-request Email: DisplayName: Role:security_reviewer SessionID:}, ok=true
FAIL
FAIL	github.com/zhanglei10281852-gif/agent-tool-governance-go/internal/requestmeta	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/requestmeta -run ^TestConcurrentRequestPrincipalsRemainIndependent$ -count=1
--- FAIL: TestConcurrentRequestPrincipalsRemainIndependent (0.01s)
    annotation_intake_behavior_test.go:72: request principal = {UserID:review-request Email: DisplayName: Role:security_reviewer SessionID:}, want {UserID:ml-request Email: DisplayName: Role:agent_developer SessionID:}, ok=true
FAIL
FAIL	github.com/zhanglei10281852-gif/agent-tool-governance-go/internal/requestmeta	0.145s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

并发进入服务的开发者与安全审核员各自保持独立 principal，审计 actor 和鉴权结果不能互换；串行路径继续正常。身份竞态测试必须带 -race 原样通过，严禁调整测试源码或削弱角色断言。
