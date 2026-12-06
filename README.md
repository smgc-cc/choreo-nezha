# Nezha Dockerfile for Choreo

# Version

v2.11.0

# Releases

## What's Changed
* test: fix flaky backup snapshot test and two tests that fail under -count>1 / 测试：修复备份快照测试偶发失败及两个测试在 -count>1 下的失败 by @AkkiaS7 in https://github.com/nezhahq/nezha/pull/1260
* chore(docker): add OCI source labels so Renovate can link releases by @yanhao98 in https://github.com/nezhahq/nezha/pull/1263
* test(rpc): wait for the stalled relay to park instead of a single snapshot / 测试(rpc)：等待卡住的 relay 进入阻塞，不再只取样一次 by @AkkiaS7 in https://github.com/nezhahq/nezha/pull/1264
* fix(ddns): fail webhook updates on non-2xx responses, fix the DDNS error log, and validate providers on save / DDNS Webhook 按 HTTP 状态码判定成败、修正错误日志参数顺序、保存时校验供应商 by @AkkiaS7 in https://github.com/nezhahq/nezha/pull/1261
* fix(rpc): split agent task queues by kind and make their capacities configurable / 按任务类型拆分 Agent 任务队列并支持配置容量 by @AkkiaS7 in https://github.com/nezhahq/nezha/pull/1265
* fix(server): keep the last active time and host details after a disconnect or a dashboard restart / 探针断线或面板重启后保留最后上报时间与主机信息 by @AkkiaS7 in https://github.com/nezhahq/nezha/pull/1262


**Full Changelog**: https://github.com/nezhahq/nezha/compare/v2.10.0...v2.11.0
