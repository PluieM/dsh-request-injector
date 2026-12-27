# Changelog

## 0.1.7

- 适配 DSH 0.4.0-rc.1（桌面版当前版本）：`engines.dsh` 上界由 `<0.4.0-0` 放宽为 `<0.5.0-0`，覆盖 0.4.x 全部预发布与正式版；下界仍为 `>=0.2.2-rc.1`。旧范围在 0.4.0-rc.1 下会被宿主的 `evaluatePluginCompatibility` 判为不兼容，导致插件行被禁用
- 复核 0.4.0-rc.1 宿主契约：`llm-pi-ai/request-headers` waterfall、`llm/stream` 监听、`settings.configure({ auto: false }, ctx.fiber)`、`plugins.row.config` 与 `settings.section` 槽位、`configForms` 的 `getSnapshot`/`mutate`、`locale.register`/`bind`、`ctx.on`/`get`/`inject` 及 `window.__ModuleLoader__.load` 客户端注册均保持兼容；`lib/` 代码无需改动

## 0.1.6

- 修复 npm 包内截图缺失：`package.json` 的 `files` 由已不存在的 `docs/images/` 改为 `assets/images/`，发布包现包含双语 README 引用的三张截图与说明，npm 页面不再破图。此项是 0.1.5 发布内容的补正（0.1.5 已在 npm 发布，不改写已发布版本）

## 0.1.5

- 适配 DSH 0.3.0-rc.4：`engines.dsh` 上界由 `<0.3.0-0` 放宽为 `<0.4.0-0`，覆盖 0.3.x 全部预发布与正式版；下界仍为 `>=0.2.2-rc.1`。旧范围在 0.3.0-rc.4 下会被宿主的 `evaluatePluginCompatibility` 判为不兼容，插件行被禁用
- 复核 0.3.0-rc.4 宿主契约：`llm-pi-ai/request-headers` waterfall、`llm/stream` 监听、`settings.configure({ auto: false }, ctx.fiber)`、`plugins.row.config` 与 `settings.section` 槽位、`configForms` 的 `getSnapshot`/`mutate` 及 `window.__ModuleLoader__.load` 客户端注册均保持不变；`lib/` 代码无需改动

## 0.1.4

- 改用标准字段 `engines.dsh` 声明兼容的 DSH 运行时范围：`>=0.2.2-rc.1 <0.3.0-0`。宿主在安装与加载前读取该字段判定兼容性，不满足时拒绝安装并提示用 `dsh plugin allow-version` 授权豁免
- 移除 `dsh.compatibility.dshReleases`。该字段是本插件早期自造的，宿主产物中没有任何读取点（全量扫描 0 命中），此前等于没有声明任何版本要求
- 上界写成 `<0.3.0-0` 而非 `<0.3.0`：宿主判定时带 `includePrerelease: true`，`<0.3.0` 会把 `0.3.0-rc.1` 一并放行。同理下界必须写 `0.2.2-rc.1` 而不能写 `>=0.2.2`，否则当前宿主版本（预发布）会被判为不满足

## 0.1.3

首个发布到 npm registry 的正式版本。

- 补齐 npm 发布元数据：`repository`、`homepage`、`bugs`、`author`。其中 `repository` 同时决定 npmjs.com 上 README 里相对路径图片能否正常显示
- 安装说明改为 npm 包名 `dsh-request-injector`，不再需要 `github:` 前缀

## 0.1.2

修复一次代码审查发现的问题。本次审查覆盖了插件的两条注入后端、占位符渲染、配置表单与测试套件，共确认 3 项高危、7 项中危问题，本版全部修完。

**本版含两项行为变更**（见「破坏性变更」一节），升级前请阅读。

### 破坏性变更

- **后端 B 在 LLM 调用链路之外不再匹配全通配规则**。此前在链路之外发生 `fetch` 时（模型列表探测、MCP 调用、插件自身的网络请求等）`provider` / `model` 无值可匹配，三条匹配条件全空的规则会照样命中，把请求头写到与 LLM 无关的请求上——若规则里放的是会话密钥，等于泄漏给任意第三方主机。现在无 LLM 上下文时**只有显式写了 `host` 的规则才命中**。确实需要在探测请求上注入的，请补上 `host`
- **移除跨后端去重**。此前后端 A 注入过的规则会被记在「本次请求」的上下文里供后端 B 跳过，但该记录的存活范围实际是整条 `llm/stream`，而一次 LLM 调用内可能发生多次 HTTP 请求（provider 层与适配器层都有重试），重试请求会被误判为「已注入」而跳过。现在两个后端各自独立注入：值相同写两次没有副作用（`Headers.set` 同值幂等），值不同则按规则顺序后者覆盖前者

### 安全与正确性

- 修复配置表单不校验请求头**值**的问题：非 Latin-1 字符或换行会被 `Headers.set` 拒绝，后端随后只跳过该头，导致「界面显示保存成功、请求却少了这个头」的静默失效。现在界面在保存前就标红并拦截
- 修复插件页保存时版本冲突检测失效的问题：此前提交使用屏幕上的最新 revision 而非本地基线 revision，等价于永远强写，多端同时编辑会静默覆盖。同时修正冲突提示的触发条件
- `host` 匹配不再区分大小写。URL 规范化必然把小写化后的 host 交给匹配层，此前在配置里手写大写字母会导致规则永远不命中
- 后端 B 的降级重发路径补注释并加回归用例：只有原 fetch 同步抛错时才可能二次调用，异步失败不会重发

### 界面

- 修复变量速查表 11 条说明全部显示为变量名本身的问题：词表被写成嵌套对象，而宿主的翻译查找只做单层取值、不展开 `varList.` 前缀。词表已扁平化
- 修正 `onMissingVariable: error` 的文案。此前写「记录错误并跳过」，实际行为是让本次请求失败（`skip` 才是跳过）
- 补全遗漏的国际化：重复头名提示、删除按钮文字在英文界面下不再显示中文
- 新增规则的顺序值改为「现有最大 `order` + 10」，此前用规则条数推算，删过规则后会与既有 `order` 撞值
- 样式节点加 `data-plugin` 归属标记，`<style>` 的安装与回收都放进 `ctx.effect`，插件重载不再残留失效样式

### 依赖与日志

- 补声明 `peerDependencies`：`@deepseek-ai/schemastery`（运行时 import，此前完全未声明，靠宿主的依赖树碰巧可解析）
- `errorOnce` 的去重集合加上限，避免长期运行下按错误消息无限增长
- 配置审计补充顶层 `enabled` / `debug` 的类型校验：写成字符串 `"false"` / `"true"` 不会报错但也不生效，现在会告警
- 「扩展点疑似失效」提示由 `warn` 降为 `debug`：默认 profile 只装 `llm-deepseek` 时后端 A 本就不该触发，原提示属误报；该提示的注释本就写明「只在 `debug: true` 时输出」，实现与注释此前不一致

### 内部清理与测试

- 移除只写不读的 `MARK` 属性、`registerFetchBackend` 未使用的 `ctx` 参数、`RuleStore` 按实例序号生成去重键的逻辑、`lib/index.js` 模板字面量内重复读取配置
- 测试基础设施：假 `ctx.on` 保留第三参并断言 `{ global: true }`（此前第三参被静默丢弃，实现漏传也全绿）；`real-http` 用例补 `resetFetchBackendForTests` 与监听器清理；去掉只验字面量、不验语义的断言
- 补回归用例：无 LLM 上下文时不泄漏请求头、显式 `host` 规则在无上下文时仍命中、原 fetch 失败不二次调用、注入中段抛错时退回原始 init、`host` 大小写不敏感

## 0.1.1

- 新增「设置 → 请求头注入」入口，配置页从「插件 → 包详情 → 行详情」的三层下钻缩短为一层直达；插件行详情页入口保留
- 修复深色主题下配置表单输入框不可读的问题：改用宿主 `--dsw-*` 设计令牌，显式指定输入框底色、文字色与占位符颜色，并补充深色主题兜底规则

## 0.1.0

首个版本。

- 按 `provider` / `model` / `host` 匹配注入请求头，`model` 支持尾部 `*` 前缀匹配
- 请求头值支持 `${变量}` 占位符（含 `random:N`）与 `$$` 转义，不做递归展开
- 两条注入后端：`llm-pi-ai/request-headers` 扩展点与 `globalThis.fetch` 包装，`backend: auto` 同时启用并按规则去重
- 变量缺失策略 `skip` / `empty` / `error`
- 保留请求头保护（`user-agent`、`authorization`、`x-dsh-*` 等）
- 插件行配置页：基本设置 + 规则卡片（增删、排序、逐头校验）+ 变量速查表，整表提交
- 配置整节 `volatile`，保存后立即生效，无需重启
- 单个请求头写入失败（非法头名或非 Latin-1 值）只跳过该头，不影响同一请求的其余规则
- 多实例链式包装 `globalThis.fetch` 时按层链表卸载，全部卸载后回到原始实现
- `onMissingVariable: error` 会让本次请求失败（此前的实现会吞掉错误继续请求）
- 配置审计：启动与热更新时对手写 patch 中的越界枚举、非法头名、非 Latin-1 头值给出告警
- 扩展点疑似失效（宿主升级后 `llm-pi-ai/request-headers` 不再触发）时输出一次性提示
