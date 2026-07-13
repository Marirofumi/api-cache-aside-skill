# 实现参考

## 目录

1. 缓存身份
2. 最小数据结构
3. 当前价流程
4. 历史流程
5. 错误状态
6. 可观测性
7. 测试矩阵

## 缓存身份

先定义稳定缓存键。常见形式：

```text
(catalog_item_id, condition_code, quote_variant)
```

目录实体必须能稳定映射到供应商实体。名称模糊匹配只能用于建立候选，保存价格前应结合供应商 ID、系列、编号、语言或产品类型校验身份。

## 最小数据结构

不要为了 cache-aside 新建复杂事件系统。通常只需要：

```text
current_price
  cache_key
  amount, currency, source
  provider_item_id
  price_date, fetched_at

price_history
  cache_key
  recorded_on
  amount, currency, source
  unique(cache_key, recorded_on, source)

fetch_state
  cache_key
  current_status, current_checked_on, current_next_retry_at
  history_status, history_checked_on
  history_requested_days, history_next_retry_at
  lease_kind, lease_token, lease_expires_at
  last_http_status, last_error_code, updated_at
```

状态表只允许可信服务端写入。客户端只读取经过裁剪的缓存状态，不暴露供应商凭据、原始错误正文或内部租约令牌。

## 当前价流程

```text
load(cache_key)

if checked_on == utc_today and status == success:
    return cached_price, database

if next_retry_at > now:
    return cached_price, unavailable_or_error

lease = atomically_claim(cache_key, current, ttl=2 minutes)
if not lease.acquired:
    return cached_price, pending

try:
    result = provider.fetch_current(provider_item_id)
    validate_identity_and_price(result)
    upsert_current(result)
    upsert_history_point(result, utc_today)
    mark_success_and_release_lease()
    return result, provider
catch classified_error:
    mark_failure_and_release_lease(classified_error)
    return cached_price, classified_cache_status
```

租约获取必须是一个数据库事务或原子 RPC。先读再写的普通两步流程会让并发请求同时回源。

## 历史流程

```text
if requested_days >= desired_days and history_status == success:
    return cached_history

if history_next_retry_at > now:
    return cached_history

claim history lease
fetch min(desired_days, provider_max_days)
upsert every valid point idempotently
set requested_days = desired_days
set history_status = success
```

`requested_days` 表示已向供应商请求的窗口，不表示数据库拥有多少个自然日。供应商可能只返回有成交或有报价的稀疏日期。

若第一次历史请求同时包含最新价格，可以复用它更新当前价；不要紧接着再调用一次当前价接口。

## 错误状态

| 情况 | 状态 | 默认重试 |
|---|---|---|
| 成功 | `success` | 下一个 UTC 日按需刷新 |
| 明确无匹配/无价格 | `unavailable` | 7 天 |
| HTTP 429 | `rate_limited` | `Retry-After` 或下一个 UTC 日 |
| 网络/HTTP 5xx | `transient_error` | 1 小时 |
| HTTP 401/403 | `auth_error` | 告警；修复凭据后人工解除或短间隔复查 |
| 并发租约占用 | 响应 `pending` | 不创建失败记录 |

旧缓存和状态是两个维度。刷新失败时可以返回旧价格，但必须同时告诉调用方它不是当天新数据。

## 可观测性

至少记录以下聚合指标：

- 数据库命中数。
- 供应商调用数、成功数及按 HTTP/错误类别统计的失败数。
- 租约竞争数。
- 负缓存命中数。
- 当前价与历史请求分别消耗的调用数。
- 每个 UTC 日的唯一缓存键刷新数。

日志中记录内部实体 ID、状态和耗时即可。不要记录 API Key、完整授权头或用户私有字段。

## 测试矩阵

### 服务端单元/集成测试

| 场景 | 断言 |
|---|---|
| 当日热缓存 | 外部调用 0 次 |
| 首次冷缓存 | 外部调用 1 次，当前价和当天历史各幂等写入 |
| 20 个并发冷请求 | 只有 1 个获得租约和调用供应商 |
| 旧缓存刷新成功 | 返回新值并更新日期 |
| 旧缓存刷新失败 | 返回旧值和错误缓存状态 |
| 供应商无数据 | 7 天内不再次回源 |
| 429 + Retry-After | 到期前不再次回源 |
| 500/网络错误 | 1 小时内不再次回源 |
| 401/403 | 标记鉴权错误，不标记无数据 |
| 首次请求 180 天只返回 23 点 | 仍记录已请求 180 天 |
| 次日访问历史 | 只请求当前价并追加当天点 |
| 纯手动实体 | 外部调用 0 次 |

### 客户端测试

- 页面重复出现不会并发触发多次加载。
- 30/90/180 日切换只过滤已下载数组。
- 有旧缓存时刷新状态不会让价格输入框或整个表单消失。
- 请求失败后可以再次搜索、输入和保存。

### 真实 API 冒烟测试

从正式目录确定性随机抽样，覆盖：

- 有已知缓存的实体。
- 冷缓存实体。
- 预期无供应商匹配的实体。
- 不同语言、系列、条件或产品类型。

分别记录请求数、HTTP 状态、缓存状态、当前价数量和历史点数量。真实接口返回 401/403/429 时停止批量测试，先修复凭据或配额；不要把自动测试通过写成“真实数据已获取”。
