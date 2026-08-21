# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

测量任务遇到序列化冲突进入退避时，请求的 context 已经取消，服务仍等待完整退避时间，甚至会继续开启下一次数据库事务。请修复取消传播，使上游结束后退避立即停止且不再发起重试。只调整取消传播相关的生产实现；现有测试文件保持原样，不能跳过取消场景或削弱对退避和事务次数的断言。

## 含 Bug 版本

- 仓库：vance1028/photonforge-09
- 仓库地址：https://github.com/vance1028/photonforge-09.git
- parent SHA：b668d775384927c16a714494ee4cd009feb4a149

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-09.git bug-repro
cd bug-repro
git checkout --detach b668d775384927c16a714494ee4cd009feb4a149
go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.000953056s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.62s)
FAIL
FAIL	photonforge-calibration/internal/integration	1.628s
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
$ go test ./internal/integration -run ^TestTransactionRetryStopsDuringBackoff$ -count=1 -v
=== RUN   TestTransactionRetryStopsDuringBackoff
    transaction_context_test.go:26: cancellation took 1.008547585s
--- FAIL: TestTransactionRetryStopsDuringBackoff (1.50s)
FAIL
FAIL	photonforge-calibration/internal/integration	1.687s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

完成后，取消传播，使上游结束后退避立即停止且不再发起重试。这项业务结果由 TestTransactionRetryStopsDuringBackoff 的 red-to-green 变化确认，前后使用同一条定向命令且 post_fix 独立执行；该测试及其断言保持不变，也不能绕开它所覆盖的公开行为。
