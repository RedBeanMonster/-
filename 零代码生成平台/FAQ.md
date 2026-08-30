## 设计模式 
### 门面模式：统一 AI 代码生成入口

门面模式的核心思想是：对外只暴露一个简单接口，对内协调多个复杂子系统。在这个项目里，`AiCodeGeneratorFacade` 就是门面——上层业务（Controller、Workflow）只需传入「提示词 + 生成类型 + appId」，不必关心 AI 调用、解析、落盘、Vue 构建等细节。

#### 代码
```Java
/**
 * AI 代码生成门面类，组合代码生成和保存功能
 */
@Service
@Slf4j
public class AiCodeGeneratorFacade {
    // ...
    public File generateAndSaveCode(String userMessage, CodeGenTypeEnum codeGenTypeEnum, Long appId) { ... }

    public Flux<String> generateAndSaveCodeStream(String userMessage, CodeGenTypeEnum codeGenTypeEnum, Long appId) { ... }
}
```
它对外提供 两个统一入口：

|方法|用途|支持的模式|
|---|---|---|
|`generateAndSaveCode`|同步：生成 → 解析 → 落盘，返回目录|HTML、MULTI_FILE|
|`generateAndSaveCodeStream`|流式：边生成边推送，完成后落盘|HTML、MULTI_FILE、VUE_PROJECT|
三种生成模式由枚举 `CodeGenTypeEnum` 标识：
```Java
public enum CodeGenTypeEnum {
    HTML("原生 HTML 模式", "html"),
    MULTI_FILE("原生多文件模式", "multi_file"),
    VUE_PROJECT("Vue 工程模式", "vue_project");
```

门面内部并不自己干所有活，而是编排多个子系统：
```mermaid
flowchart TB
    Caller["上层调用方<br/>AppServiceImpl / CodeGeneratorNode"]
    Facade["AiCodeGeneratorFacade<br/>门面"]
    Factory["AiCodeGeneratorServiceFactory<br/>按 appId + 类型创建 AI 服务"]
    AI["AiCodeGeneratorService<br/>LangChain4j AI 接口"]
    Parser["CodeParserExecutor<br/>解析 AI 输出"]
    Saver["CodeFileSaverExecutor<br/>代码落盘"]
    VueBuilder["VueProjectBuilder<br/>Vue 项目构建"]
    Caller -->|"generateAndSaveCodeStream(type, appId)"| Facade
    Facade --> Factory --> AI
    Facade --> Parser
    Facade --> Saver
    Facade --> VueBuilder
```
调用方只需知道 Facade，其余子系统全部被隐藏。

```Java
public File generateAndSaveCode(String userMessage, CodeGenTypeEnum codeGenTypeEnum, Long appId) {
    // 1. 参数校验
    // 2. 工厂获取 AI 服务（按 appId + 类型）
    AiCodeGeneratorService aiCodeGeneratorService = aiCodeGeneratorServiceFactory.getAiCodeGeneratorService(appId, codeGenTypeEnum);
    return switch (codeGenTypeEnum) {
        case HTML -> {
            HtmlCodeResult result = aiCodeGeneratorService.generateHtmlCode(userMessage);
            yield CodeFileSaverExecutor.executeSaver(result, CodeGenTypeEnum.HTML, appId);
        }
        case MULTI_FILE -> {
            MultiFileCodeResult result = aiCodeGeneratorService.generateMultiFileCode(userMessage);
            yield CodeFileSaverExecutor.executeSaver(result, CodeGenTypeEnum.MULTI_FILE, appId);
        }
        // ...
    };
}
```

流程：校验 → 获取 AI 服务 → 按类型调用不同 AI 方法 → 落盘 → 返回 File。上层只关心返回值，不关心中间步骤。

```Java
public Flux<String> generateAndSaveCodeStream(String userMessage, CodeGenTypeEnum codeGenTypeEnum, Long appId) {
    AiCodeGeneratorService aiCodeGeneratorService = aiCodeGeneratorServiceFactory.getAiCodeGeneratorService(appId, codeGenTypeEnum);
    return switch (codeGenTypeEnum) {
        case HTML -> {
            Flux<String> codeStream = aiCodeGeneratorService.generateHtmlCodeStream(userMessage);
            yield processCodeStream(codeStream, CodeGenTypeEnum.HTML, appId);
        }
        case MULTI_FILE -> {
            Flux<String> codeStream = aiCodeGeneratorService.generateMultiFileCodeStream(userMessage);
            yield processCodeStream(codeStream, CodeGenTypeEnum.MULTI_FILE, appId);
        }
        case VUE_PROJECT -> {
            TokenStream tokenStream = aiCodeGeneratorService.generateVueProjectCodeStream(appId, userMessage);
            yield processTokenStream(tokenStream, appId);
        }
        // ...
    };
}
```
三种模式的差异被门面吸收了：

- HTML / MULTI_FILE：走 `processCodeStream`——收集完整文本 → 解析 → 落盘
- VUE_PROJECT：走 `processTokenStream`——处理工具调用事件，流结束后触发 Vue 构建

上层仍然只调同一个方法，传入不同的 `CodeGenTypeEnum` 即可。

#### 门面模式带来的扩展性

假设要新增第四种模式（比如 React 项目），扩展路径是：

1. 在 `CodeGenTypeEnum` 加一个枚举值
2. 在 `AiCodeGeneratorService` 加一个 AI 方法
3. 在 `AiCodeGeneratorFacade` 的 `switch` 里加一个 `case`
4. 按需新增对应的 Parser / Saver（后面策略模式和模板方法模式会讲）

`AppServiceImpl`、`CodeGeneratorNode` 等业务调用方一行都不用改——它们始终调用 `generateAndSaveCodeStream(message, type, appId)`。

### 策略模式：差异化解析与流式响应

策略模式的核心是：把「可互换的算法」抽成独立策略，由执行器按上下文选择，调用方只依赖统一接口。这个项目里有两套策略体系——代码解析和流式响应——分别处理 AI 输出格式不同、前端展示逻辑不同的问题。

```mermaid
flowchart LR
    Facade["AiCodeGeneratorFacade"]
    ParserExec["CodeParserExecutor<br/>解析策略选择"]
    StreamExec["StreamHandlerExecutor<br/>流式策略选择"]

    HtmlParser["HtmlCodeParser"]
    MultiParser["MultiFileCodeParser"]
    SimpleHandler["SimpleTextStreamHandler"]
    JsonHandler["JsonMessageStreamHandler"]

    Facade --> ParserExec
    AppService["AppServiceImpl"] --> StreamExec

    ParserExec --> HtmlParser
    ParserExec --> MultiParser
    StreamExec --> SimpleHandler
    StreamExec --> JsonHandler

```

#### 一、代码解析策略
1. 策略接口
```Java
public interface CodeParser<T> {

    /**
     * 解析代码内容
     *
     * @param codeContent 原始代码内容
     * @return 解析后的结果对象
     */
    T parseCode(String codeContent);
}
```

泛型 `T` 让每种模式可以返回不同结构：`HtmlCodeResult` 或 `MultiFileCodeResult`。
2. 具体策略实现
HTML 单页策略 — 只提取一个 ` ```html ` 代码块：
```Java
public class HtmlCodeParser implements CodeParser<HtmlCodeResult> {

    private static final Pattern HTML_CODE_PATTERN = Pattern.compile("```html\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);

    @Override
    public HtmlCodeResult parseCode(String codeContent) {
        HtmlCodeResult result = new HtmlCodeResult();
        String htmlCode = extractHtmlCode(codeContent);
        if (htmlCode != null && !htmlCode.trim().isEmpty()) {
            result.setHtmlCode(htmlCode.trim());
        } else {
            // 如果没有找到代码块，将整个内容作为HTML
            result.setHtmlCode(codeContent.trim());
        }
        return result;
    }
```
多文件策略 — 分别提取 html / css / js 三个代码块：
```Java
public class MultiFileCodeParser implements CodeParser<MultiFileCodeResult> {

    private static final Pattern HTML_CODE_PATTERN = Pattern.compile("```html\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);
    private static final Pattern CSS_CODE_PATTERN = Pattern.compile("```css\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);
    private static final Pattern JS_CODE_PATTERN = Pattern.compile("```(?:js|javascript)\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);

    @Override
    public MultiFileCodeResult parseCode(String codeContent) {
        MultiFileCodeResult result = new MultiFileCodeResult();
        String htmlCode = extractCodeByPattern(codeContent, HTML_CODE_PATTERN);
        String cssCode = extractCodeByPattern(codeContent, CSS_CODE_PATTERN);
        String jsCode = extractCodeByPattern(codeContent, JS_CODE_PATTERN);
        // ... 分别 set 到 result
        return result;
    }
```

3. 策略执行器
```Java
public class CodeParserExecutor {

    private static final HtmlCodeParser htmlCodeParser = new HtmlCodeParser();
    private static final MultiFileCodeParser multiFileCodeParser = new MultiFileCodeParser();

    public static Object executeParser(String codeContent, CodeGenTypeEnum codeGenType) {
        return switch (codeGenType) {
            case HTML -> htmlCodeParser.parseCode(codeContent);
            case MULTI_FILE -> multiFileCodeParser.parseCode(codeContent);
            default -> throw new BusinessException(ErrorCode.SYSTEM_ERROR, "不支持的代码生成类型: " + codeGenType);
        };
    }
}
```
#### 二、流式响应策略
三种模式的 AI 输出形态不同，前端需要的展示格式也不同：

| 模式          | AI 输出形态               | 流式策略                       |
| ----------- | --------------------- | -------------------------- |
| HTML        | 纯文本片段                 | `SimpleTextStreamHandler`  |
| MULTI_FILE  | 纯文本片段                 | `SimpleTextStreamHandler`  |
| VUE_PROJECT | JSON 消息（AI 响应 + 工具调用） | `JsonMessageStreamHandler` |
1. 简单文本策略

用于 HTML / MULTI_FILE：原样透传文本，流结束后写入对话历史。
```Java
    public Flux<String> handle(Flux<String> originFlux,
                               ChatHistoryService chatHistoryService,
                               long appId, User loginUser) {
        StringBuilder aiResponseBuilder = new StringBuilder();
        return originFlux
                .map(chunk -> {
                    aiResponseBuilder.append(chunk);
                    return chunk;
                })
                .doOnComplete(() -> {
                    String aiResponse = aiResponseBuilder.toString();
                    chatHistoryService.addChatMessage(appId, aiResponse, ChatHistoryMessageTypeEnum.AI.getValue(), loginUser.getId());
                })
                .doOnError(error -> {
                    String errorMessage = "AI回复失败: " + error.getMessage();
                    chatHistoryService.addChatMessage(appId, errorMessage, ChatHistoryMessageTypeEnum.AI.getValue(), loginUser.getId());
                });
    }
```
2. JSON 消息策略
用于 VUE_PROJECT：每个 chunk 是 JSON，需要解析、重组后再推给前端。

门面先把 TokenStream 转成 JSON 格式的 Flux:
```Java
    private Flux<String> processTokenStream(TokenStream tokenStream, Long appId) {
        return Flux.create(sink -> {
            tokenStream.onPartialResponse((String partialResponse) -> {
                        AiResponseMessage aiResponseMessage = new AiResponseMessage(partialResponse);
                        sink.next(JSONUtil.toJsonStr(aiResponseMessage));
                    })
                    .onPartialToolExecutionRequest((index, toolExecutionRequest) -> {
                        ToolRequestMessage toolRequestMessage = new ToolRequestMessage(toolExecutionRequest);
                        sink.next(JSONUtil.toJsonStr(toolRequestMessage));
                    })
                    .onToolExecuted((ToolExecution toolExecution) -> {
                        ToolExecutedMessage toolExecutedMessage = new ToolExecutedMessage(toolExecution);
                        sink.next(JSONUtil.toJsonStr(toolExecutedMessage));
                    })
                    // ...
        });
    }
```

`JsonMessageStreamHandler` 再按消息类型做差异化处理：
```Java
    private String handleJsonMessageChunk(String chunk, StringBuilder chatHistoryStringBuilder, Set<String> seenToolIds) {
        StreamMessage streamMessage = JSONUtil.toBean(chunk, StreamMessage.class);
        StreamMessageTypeEnum typeEnum = StreamMessageTypeEnum.getEnumByValue(streamMessage.getType());
        switch (typeEnum) {
            case AI_RESPONSE -> {
                // 直接拼接 AI 文本，原样返回前端
                chatHistoryStringBuilder.append(data);
                return data;
            }
            case TOOL_REQUEST -> {
                // 工具首次调用时，展示 "[选择工具] 写入文件"
                if (toolId != null && !seenToolIds.contains(toolId)) {
                    seenToolIds.add(toolId);
                    return "\n\n[选择工具] 写入文件\n\n";
                }
                return "";
            }
            case TOOL_EXECUTED -> {
                // 工具执行后，格式化为 Markdown 代码块展示
                String result = String.format("""
                        [工具调用] 写入文件 %s
                        ```%s
                        %s
                        ```
                        """, relativeFilePath, suffix, content);
                // ...
            }
        }
    }
```

三种消息类型对应三种处理方式——这是策略模式在消息级别的二次应用（`switch` 内部分发）。
3. 流式策略执行器
```Java
    public Flux<String> doExecute(Flux<String> originFlux,
                                  ChatHistoryService chatHistoryService,
                                  long appId, User loginUser, CodeGenTypeEnum codeGenType) {
        return switch (codeGenType) {
            case VUE_PROJECT ->
                    jsonMessageStreamHandler.handle(originFlux, chatHistoryService, appId, loginUser);
            case HTML, MULTI_FILE ->
                    new SimpleTextStreamHandler().handle(originFlux, chatHistoryService, appId, loginUser);
        };
    }
```
`AppServiceImpl` 调用时完全无感：
```Java
        Flux<String> codeStream = aiCodeGeneratorFacade.generateAndSaveCodeStream(message, codeGenTypeEnum, appId);
        return streamHandlerExecutor.doExecute(codeStream, chatHistoryService, appId, loginUser, codeGenTypeEnum)
```

### 模板方法模式：规范代码落盘流程

模板方法模式的核心是：在抽象类里定义算法骨架（固定步骤顺序），把变化的部分留给子类实现。这个项目里，`CodeFileSaverTemplate` 规定了「校验 → 建目录 → 写文件 → 返回目录」的统一流程，HTML 和多文件模式只需实现「写哪些文件」这一差异点。

1. 演进：从重复代码到模板

早期有一个已废弃的 `CodeFileSaver`，两种保存逻辑各自复制粘贴：
```Java
    public static File saveHtmlCodeResult(HtmlCodeResult result) {
        String baseDirPath = buildUniqueDir(CodeGenTypeEnum.HTML.getValue());
        writeToFile(baseDirPath, "index.html", result.getHtmlCode());
        return new File(baseDirPath);
    }

    public static File saveMultiFileCodeResult(MultiFileCodeResult result) {
        String baseDirPath = buildUniqueDir(CodeGenTypeEnum.MULTI_FILE.getValue());
        writeToFile(baseDirPath, "index.html", result.getHtmlCode());
        writeToFile(baseDirPath, "style.css", result.getCssCode());
        writeToFile(baseDirPath, "script.js", result.getJsCode());
        return new File(baseDirPath);
    }
```

2. 抽象模板类：算法骨架
```Java
public abstract class CodeFileSaverTemplate<T> {

    protected static final String FILE_SAVE_ROOT_DIR = AppConstant.CODE_OUTPUT_ROOT_DIR;

    /**
     * 模板方法：保存代码的标准流程
     */
    public final File saveCode(T result) {
        // 1. 验证输入
        validateInput(result);
        // 2. 构建唯一目录
        String baseDirPath = buildUniqueDir();
        // 3. 保存文件（具体实现由子类提供）
        saveFiles(result, baseDirPath);
        // 4. 返回目录文件对象
        return new File(baseDirPath);
    }
```
3. 三类方法的职责划分
模板方法模式通常有三类方法，这个项目里对应关系如下：

|方法类型|方法|是否可变|作用|
|---|---|---|---|
|模板方法|`saveCode()`|`final`，不可覆盖|定义 4 步固定流程|
|抽象方法（子类必须实现）|`getCodeType()`、`saveFiles()`|每种子类不同|目录前缀、写哪些文件|
|钩子方法（子类可选覆盖）|`validateInput()`|可覆盖|在通用校验之上加业务校验|
|具体方法（父类已实现）|`buildUniqueDir()`、`writeToFile()`|子类直接复用|建目录、写单文件|

4. 具体子类：只关心「写什么文件」
HTML 单页 — 只写一个文件：
```Java
public class HtmlCodeFileSaverTemplate extends CodeFileSaverTemplate<HtmlCodeResult> {

    @Override
    protected CodeGenTypeEnum getCodeType() {
        return CodeGenTypeEnum.HTML;
    }

    @Override
    protected void saveFiles(HtmlCodeResult result, String baseDirPath) {
        writeToFile(baseDirPath, "index.html", result.getHtmlCode());
    }
```

多文件工程 — 写三个文件，复用父类的 `writeToFile`：
```Java
public class MultiFileCodeFileSaverTemplate extends CodeFileSaverTemplate<MultiFileCodeResult> {

    @Override
    protected void saveFiles(MultiFileCodeResult result, String baseDirPath) {
        writeToFile(baseDirPath, "index.html", result.getHtmlCode());
        writeToFile(baseDirPath, "style.css", result.getCssCode());
        writeToFile(baseDirPath, "script.js", result.getJsCode());
    }
```

子类代码非常短——全部公共逻辑都在父类，子类只表达差异。

5. 执行器：与策略模式配合
```Java
    public static File executeSaver(Object codeResult, CodeGenTypeEnum codeGenType, Long appId) {
        return switch (codeGenType) {
            case HTML -> htmlCodeFileSaver.saveCode((HtmlCodeResult) codeResult, appId);
            case MULTI_FILE -> multiFileCodeFileSaver.saveCode((MultiFileCodeResult) codeResult, appId);
            default -> throw new BusinessException(ErrorCode.SYSTEM_ERROR, "不支持的代码生成类型: " + codeGenType);
        };
    }
```

调用方（门面）只需一行：
```Java
                Object parsedResult = CodeParserExecutor.executeParser(completeCode, codeGenType);
                File saveDir = CodeFileSaverExecutor.executeSaver(parsedResult, codeGenType, appId);
```

6. 扩展：新增一种落盘模式
假设新增 React 多文件模式，只需：

第一步 — 新建子类，只写 3 个方法：
```Java
public class ReactCodeFileSaverTemplate extends CodeFileSaverTemplate<ReactCodeResult> {

    @Override
    protected CodeGenTypeEnum getCodeType() {
        return CodeGenTypeEnum.REACT;
    }

    @Override
    protected void saveFiles(ReactCodeResult result, String baseDirPath) {
        writeToFile(baseDirPath, "App.jsx", result.getJsxCode());
        writeToFile(baseDirPath, "App.css", result.getCssCode());
        writeToFile(baseDirPath, "index.js", result.getEntryCode());
    }

    @Override
    protected void validateInput(ReactCodeResult result) {
        super.validateInput(result);
        // React 特有的校验规则
    }
}
```

第二步 — 执行器加一个 case：
```Java
case REACT -> reactCodeFileSaver.saveCode((ReactCodeResult) codeResult, appId);
```

## Nginx
### 配置
## Redis 分布式对话记忆

### 三层职责划分

| 层级    | 组件                                                 | 职责                                        |
| ----- | -------------------------------------------------- | ----------------------------------------- |
| 运行时记忆 | `RedisChatMemoryStore` + `MessageWindowChatMemory` | 给 LLM 提供上下文，跨实例共享                         |
| 实例缓存  | Caffeine Cache                                     | 按 `appId + codeGenType` 缓存 AI 服务实例，避免重复构建 |
| 持久化存储 | MySQL `chat_history` 表                             | 前端分页展示、审计、服务重启后回填                         |
### Caffeine Cache

Caffeine 是一个 JVM 进程内的本地缓存库（类似 HashMap，但带过期时间和容量上限）。

在这个项目里，它只出现在 `AiCodeGeneratorServiceFactory` 中，用来缓存 AI 服务对象，避免每次用户发消息都重新创建。

#### 为什么要缓存 AI 服务对象

创建一个 `AiCodeGeneratorService` 成本不低：
```Java
    private AiCodeGeneratorService createAiCodeGeneratorService(long appId, CodeGenTypeEnum codeGenType) {
        log.info("为 appId: {} 创建新的 AI 服务实例", appId);
        // 根据 appId 构建独立的对话记忆
        MessageWindowChatMemory chatMemory = MessageWindowChatMemory
                .builder()
                .id(appId)
                .chatMemoryStore(redisChatMemoryStore)
                .maxMessages(20)
                .build();
        // 从数据库中加载对话历史到记忆中
        chatHistoryService.loadChatHistoryToMemory(appId, chatMemory, 20);
```
每次创建都要：

1. 构建 `MessageWindowChatMemory`
2. 从 MySQL 查最近 20 条历史并写入 Redis
3. 用 LangChain4j 的 `AiServices.builder()` 组装代理对象（绑模型、工具、记忆等）

用户可能连续发很多条消息，如果每次都走上面这套，会重复查库、重复组装。Caffeine 的作用就是：同一个 app 在短时间内复用已创建好的 AI 服务实例。

#### 缓存了什么
```Java
    private final Cache<String, AiCodeGeneratorService> serviceCache = Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(Duration.ofMinutes(30))
            .expireAfterAccess(Duration.ofMinutes(10))
            .removalListener((key, value, cause) -> {
                log.debug("AI 服务实例被移除，缓存键: {}, 原因: {}", key, cause);
            })
            .build();
```

|项目|值|
|---|---|
|Key|`"appId_codeGenType"`，如 `"123_vue_project"`|
|Value|整个 `AiCodeGeneratorService` 对象（已绑定 `MessageWindowChatMemory`）|
|容量|最多 1000 个|
|写入后过期|30 分钟|
|访问后过期|10 分钟无访问则淘汰|

Key 的构造：
```Java
    private String buildCacheKey(long appId, CodeGenTypeEnum codeGenType) {
        return appId + "_" + codeGenType.getValue();
    }
```

#### 怎么用：get 的两种路径

入口就一行：
```Java
    public AiCodeGeneratorService getAiCodeGeneratorService(long appId, CodeGenTypeEnum codeGenType) {
        String cacheKey = buildCacheKey(appId, codeGenType);
        return serviceCache.get(cacheKey, key -> createAiCodeGeneratorService(appId, codeGenType));
    }
```
`serviceCache.get(key, loader)` 的含义：

- 缓存命中：直接返回已有的 `AiCodeGeneratorService`
- 缓存未命中：执行 `loader`（即 `createAiCodeGeneratorService`），把结果放进缓存再返回

##### 命中（用户 10 分钟内连续对话）
```
用户发消息
  → getAiCodeGeneratorService(123, VUE_PROJECT)
  → Caffeine 命中 key="123_vue_project"
  → 直接返回已有 AI 服务
  → 跳过 MySQL 回填、跳过对象创建uilder() 组装代理
  → 放入 Caffeine，返回
```

##### 未命中（首次访问，或缓存已过期）
```
用户发消息
  → getAiCodeGeneratorService(123, VUE_PROJECT)
  → Caffeine 未命中
  → createAiCodeGeneratorService()
       ├─ 创建 MessageWindowChatMemory
       ├─ loadChatHistoryToMemory() 从 MySQL 回填 Redis
       └─ AiServices.builder() 组装代理
  → 放入 Caffeine，返回
```
### MySQL咋存，存啥
MySQL 在这套架构里是 持久化层：完整保存每一轮对话，供前端展示、分页查询，以及在 Redis 过期后回填 AI 上下文。它不负责 LLM 运行时的读写，只负责「落库」和「查历史」。
```sql
create table chat_history
(
    id          bigint auto_increment comment 'id' primary key,
    message     longtext                           not null comment '消息',
    messageType varchar(32)                        not null comment 'user/ai',
    appId       bigint                             not null comment '应用id',
    userId      bigint                             not null comment '创建用户id',
    createTime  datetime default CURRENT_TIMESTAMP not null comment '创建时间',
    updateTime  datetime default CURRENT_TIMESTAMP not null on update CURRENT_TIMESTAMP comment '更新时间',
    isDelete    tinyint  default 0                 not null comment '是否删除',
    INDEX idx_appId (appId),
    INDEX idx_createTime (createTime),
    INDEX idx_appId_createTime (appId, createTime)
) comment '对话历史' collate = utf8mb4_unicode_ci;
```
索引设计面向两类查询：
- 按 `appId` 查某个应用的全部历史
- 按 `appId + createTime` 做游标分页（前端「加载更早消息」）
#### 什么时候写入

MySQL 不会在 LangChain4j 调用过程中自动写入，而是由业务代码在固定时机调用 `ChatHistoryService.addChatMessage()`。
##### 写入时机一：用户发消息（同步，调用 AI 之前
```Java
        // 5. 通过校验后，添加用户消息到对话历史
        chatHistoryService.addChatMessage(appId, message, ChatHistoryMessageTypeEnum.USER.getValue(), loginUser.getId());
```
##### 写入时机二：AI 回复结束（异步，流式完成后）

HTML / MULTI_FILE 类型：
```Java
                .doOnComplete(() -> {
                    // 流式响应完成后，添加AI消息到对话历史
                    String aiResponse = aiResponseBuilder.toString();
                    chatHistoryService.addChatMessage(appId, aiResponse, ChatHistoryMessageTypeEnum.AI.getValue(), loginUser.getId());
```

VUE_PROJECT 类型（含工具调用摘要）：
```Java
                .doOnComplete(() -> {
                    // 流式响应完成后，添加 AI 消息到对话历史
                    String aiResponse = chatHistoryStringBuilder.toString();
                    chatHistoryService.addChatMessage(appId, aiResponse, ChatHistoryMessageTypeEnum.AI.getValue(), loginUser.getId());
```
两种 Handler 在 `doOnError` 时也会写入一条 AI 类型的错误消息。
#### 写入逻辑
```Java
    public boolean addChatMessage(Long appId, String message, String messageType, Long userId) {
        ThrowUtils.throwIf(appId == null || appId <= 0, ErrorCode.PARAMS_ERROR, "应用ID不能为空");
        ThrowUtils.throwIf(StrUtil.isBlank(message), ErrorCode.PARAMS_ERROR, "消息内容不能为空");
        ThrowUtils.throwIf(StrUtil.isBlank(messageType), ErrorCode.PARAMS_ERROR, "消息类型不能为空");
        ThrowUtils.throwIf(userId == null || userId <= 0, ErrorCode.PARAMS_ERROR, "用户ID不能为空");
        // 验证消息类型是否有效
        ChatHistoryMessageTypeEnum messageTypeEnum = ChatHistoryMessageTypeEnum.getEnumByValue(messageType);
        ThrowUtils.throwIf(messageTypeEnum == null, ErrorCode.PARAMS_ERROR, "不支持的消息类型: " + messageType);
        ChatHistory chatHistory = ChatHistory.builder()
                .appId(appId)
                .message(message)
                .messageType(messageType)
                .userId(userId)
                .build();
        return this.save(chatHistory);
```
要点：
- 参数校验 + 消息类型枚举校验
- 构建实体后直接 `save()`，MyBatis-Flex 生成 INSERT
- `id` 用雪花算法；`createTime` 由数据库默认填充
- 只追加，不修改已有记录

USER 与 AI 内容差异：

| 类型                    | 存什么                                 |
| --------------------- | ----------------------------------- |
| `user`                | 用户原始 prompt                         |
| `ai`（HTML/MULTI_FILE） | 流式拼接的完整 AI 输出                       |
| `ai`（VUE_PROJECT）     | AI 文本 + 工具调用摘要（如 `[工具调用] 写入文件 xxx`） |

#### 回填 Redis：加载最近 N 条

创建 AI 服务时，从 MySQL 加载最近 20 条到 LangChain4j 记忆（下一节 Redis 会细讲，这里只说明 MySQL 的读法）：
```Java
            QueryWrapper queryWrapper = QueryWrapper.create()
                    .eq(ChatHistory::getAppId, appId)
                    .orderBy(ChatHistory::getCreateTime, false)
                    .limit(1, maxCount);
            List<ChatHistory> historyList = this.list(queryWrapper);
            // ...
            historyList = historyList.reversed();
            // ...
            chatMemory.clear();
            for (ChatHistory history : historyList) {
                if (ChatHistoryMessageTypeEnum.USER.getValue().equals(history.getMessageType())) {
                    chatMemory.add(UserMessage.from(history.getMessage()));
                } else if (ChatHistoryMessageTypeEnum.AI.getValue().equals(history.getMessageType())) {
                    chatMemory.add(AiMessage.from(history.getMessage()));
                }
            }
```

#### 怎么删
##### 删应用时级联删历史
```Java
        // 先删除关联的对话历史
        try {
            chatHistoryService.deleteByAppId(appId);
```

```Java
    public boolean deleteByAppId(Long appId) {
        QueryWrapper queryWrapper = QueryWrapper.create()
                .eq("appId", appId);
        return this.remove(queryWrapper);
    }
```
实体上 `isDelete` 标记了 `@Column(isLogicDelete = true)`，所以 `remove()` 是 逻辑删除（`isDelete = 1`），不是物理 DELETE。

####  MySQL 层的特点小结
```
┌──────────────────────────────────────────────┐
│              MySQL chat_history               │
├──────────────────────────────────────────────┤
│  定位：持久化 + 展示 + 冷启动回填数据源          │
│  粒度：一条消息一行（user / ai 交替）           │
│  写入：USER 同步写，AI 流结束后写               │
│  读取：游标分页（前端）/ 最近 N 条（回填 Redis）  │
│  删除：逻辑删除，删应用时按 appId 批量删          │
│  不做：LLM 调用过程中的实时记忆读写             │
└──────────────────────────────────────────────┘
```

### Redis 怎么存
Redis 在这套架构里是 LangChain4j 的运行时工作记忆，不由业务代码直接读写，而是通过 `MessageWindowChatMemory` → `RedisChatMemoryStore` 间接操作。

#### 配置入口
```Java
    @Bean
    public RedisChatMemoryStore redisChatMemoryStore() {
        RedisChatMemoryStore.Builder builder = RedisChatMemoryStore.builder()
                .host(host)
                .port(port)
                .password(password)
                .ttl(ttl);
        if (StrUtil.isNotBlank(password)) {
            builder.user("default");
        }
        return builder.build();
    }
```

对应 `application.yml`：
```yaml
spring.data.redis:
  host: localhost
  port: 6379
  database: 0
  ttl: 3600   # 1 小时过期
```

注意：`RedisChatMemoryStore` 用的是 独立 Jedis 客户端，不走 Spring Data Redis 的连接池；`database: 0` 对 Spring Session 生效，对话记忆默认也在 db 0，靠 key 本身 区分用途。

#### 核心设计：以 `appId` 为记忆键

每个应用（App）对应一条独立的对话记忆链：
```Java
        MessageWindowChatMemory chatMemory = MessageWindowChatMemory
                .builder()
                .id(appId)
                .chatMemoryStore(redisChatMemoryStore)
                .maxMessages(20)
                .build();
```

#### Value 存什么、用什么结构

默认使用 RedisJSON（`StoreType.JSON`），不是简单 String。

写入流程（LangChain4j 源码）：
```
List<ChatMessage>
    ↓ ChatMessageSerializer.messagesToJson()
JSON 字符串（消息数组）
    ↓ client.jsonSet(key, json) + expire(key, ttl)
Redis
```

读取流程：
```
Redis jsonGet(key)
    ↓ ChatMessageDeserializer.messagesFromJson()
List<ChatMessage>（UserMessage / AiMessage / ToolExecutionResultMessage 等）
```

示例 value（概念上）：
```
[
  {"type":"USER","text":"帮我做一个登录页"},
  {"type":"AI","text":"<!DOCTYPE html>..."},
  {"type":"USER","text":"改成深色主题"},
  {"type":"AI","text":"<!DOCTYPE html>..."}
]
```
#### 和 MySQL 的差异
Redis 解决的是 **多实例部署下 AI 上下文共享**；MySQL 解决的是 **对话历史的长期保存和 UI 展示**。两者分工不同，不是简单重复。

```
用户发消息
    │
    ├─① MySQL 写入 USER 消息（AppServiceImpl）
    │
    ├─② 获取/创建 AI 服务实例（Caffeine 缓存）
    │     └─ 首次创建时：从 MySQL 加载最近 20 条 → 写入 Redis 记忆
    │
    ├─③ LangChain4j 调用 LLM
    │     ├─ 从 Redis 读取历史上下文
    │     ├─ 追加本轮 USER/AI 消息
    │     └─ 写回 Redis（自动维护 20 条窗口 + TTL 续期）
    │
    └─④ 流式响应结束后，MySQL 写入 AI 回复（StreamHandler）
```

#### 读写 Redis
```Java
        MessageWindowChatMemory chatMemory = MessageWindowChatMemory
                .builder()
                .id(appId)
                .chatMemoryStore(redisChatMemoryStore)
                .maxMessages(20)
                .build();
```

`MessageWindowChatMemory` 的行为：

| 操作                 | 时机              | Redis 效果                        |
| ------------------ | --------------- | ------------------------------- |
| `messages()`       | AI 调用前读上下文      | `GET jsonGet(key)`              |
| `add(msg)`         | 每加一条消息          | 内存裁剪到 20 条 → `jsonSet` + TTL 续期 |
| `clear()`          | 冷启动回填前          | `DEL key`                       |
| `updateMessages()` | 每次 `add()` 内部调用 | 整包覆写消息列表                        |

业务代码 不直接 操作 Redis，全是 LangChain4j 自动完成：
### 数据量上来了怎么办
待拓展

## 库表设计


```mermaid
erDiagram
    user ||--o{ app : "创建"
    user ||--o{ chat_history : "参与"
    app ||--o{ chat_history : "包含"

    user {
        bigint id PK
        varchar userAccount "UK"
        varchar userPhone "UK"
        varchar userEmail "UK"
        varchar userRole
    }

    app {
        bigint id PK
        bigint userId FK
        varchar deployKey "UK"
        varchar codeGenType
    }

    chat_history {
        bigint id PK
        bigint appId FK
        bigint userId FK
        longtext message
        varchar messageType
    }
```
### 1. `user` — 用户表
| 字段                                        | 说明                      |
| ----------------------------------------- | ----------------------- |
| `id`                                      | 主键                      |
| `userAccount`                             | 登录账号，唯一                 |
| `userPassword`                            | 密码（MD5 + 盐 `"wkr"`）     |
| `userPhone`                               | 手机号，唯一、必填               |
| `userEmail`                               | 邮箱，唯一、可空                |
| `userName` / `userAvatar` / `userProfile` | 昵称、头像、简介                |
| `userRole`                                | 角色，默认 `user`，另有 `admin` |
| `editTime` / `createTime` / `updateTime`  | 时间戳                     |
| `isDelete`                                | 逻辑删除（0/1）               |

### 2. `app` — 应用表

每个用户可创建多个 AI 代码生成「应用」，一条记录就是一个项目/workspace。

| 字段                  | 说明                 |
| ------------------- | ------------------ |
| `id`                | 主键                 |
| `appName` / `cover` | 名称、封面              |
| `initPrompt`        | 初始化 prompt（`TEXT`） |
| `codeGenType`       | 代码生成模式（枚举字符串）      |
| `deployKey`         | 部署标识，唯一            |
| `deployedTime`      | 部署时间               |
| `priority`          | 优先级，默认 0（列表排序用）    |
| `userId`            | 创建者，关联 `user.id`   |
| 时间 + `isDelete`     | 同上                 |
```sql
-- 应用表
create table app
(
    id           bigint auto_increment comment 'id' primary key,
    appName      varchar(256)                       null comment '应用名称',
    cover        varchar(512)                       null comment '应用封面',
    initPrompt   text                               null comment '应用初始化的 prompt',
    codeGenType  varchar(64)                        null comment '代码生成类型（枚举）',
    deployKey    varchar(64)                        null comment '部署标识',
    deployedTime datetime                           null comment '部署时间',
    priority     int      default 0                 not null comment '优先级',
    userId       bigint                             not null comment '创建用户id',
    editTime     datetime default CURRENT_TIMESTAMP not null comment '编辑时间',
    createTime   datetime default CURRENT_TIMESTAMP not null comment '创建时间',
    updateTime   datetime default CURRENT_TIMESTAMP not null on update CURRENT_TIMESTAMP comment '更新时间',
    isDelete     tinyint  default 0                 not null comment '是否删除',
    UNIQUE KEY uk_deployKey (deployKey), -- 确保部署标识唯一
    INDEX idx_appName (appName),         -- 提升基于应用名称的查询性能
    INDEX idx_userId (userId)            -- 提升基于用户 ID 的查询性能
) comment '应用' collate = utf8mb4_unicode_ci;

```
### 3. `chat_history` — 对话历史表

存某个应用下用户与 AI 的多轮对话。

| 字段                                       | 说明                        |
| ---------------------------------------- | ------------------------- |
| `id`                                     | 主键                        |
| `message`                                | 消息正文（`LONGTEXT`，可存大段生成代码） |
| `messageType`                            | `user` 或 `ai`             |
| `appId`                                  | 所属应用                      |
| `userId`                                 | 发送/关联用户                   |
| `createTime` / `updateTime` / `isDelete` | 时间 + 逻辑删除                 |
```sql
-- 对话历史表
create table chat_history
(
    id          bigint auto_increment comment 'id' primary key,
    message     text                               not null comment '消息',
    messageType varchar(32)                        not null comment 'user/ai',
    appId       bigint                             not null comment '应用id',
    userId      bigint                             not null comment '创建用户id',
    createTime  datetime default CURRENT_TIMESTAMP not null comment '创建时间',
    updateTime  datetime default CURRENT_TIMESTAMP not null on update CURRENT_TIMESTAMP comment '更新时间',
    isDelete    tinyint  default 0                 not null comment '是否删除',
    INDEX idx_appId (appId),                       -- 提升基于应用的查询性能
    INDEX idx_createTime (createTime),             -- 提升基于时间的查询性能
    INDEX idx_appId_createTime (appId, createTime) -- 游标查询核心索引
) comment '对话历史' collate = utf8mb4_unicode_ci;

```

#### 游标查询
此传统的offset分页方式在处理大量对话数据时存在严重的性能问题。假设一个热门应用积累了几万条对话记录后，如果用户想查看较早的历史消息，执行 `LIMIT 10000，10` 这样的查询会非常缓慢
这是因为数据库需要先扫描和跳过前面的10000条记录，才能返回用户真正需要的10条数据。随着offset值的增大，查询性能会线性下降，在高并发场景下很容易成为系统瓶颈。

为了解决这些问题，可以使用游标分页。使用一个游标来跟踪分页位置，而不是基于页码，每次请求从上一次请求的游标开始加载数据。
我们选择数据记录的唯一标识符(主键)、时间戳、或者具有排序能力的字段作为游标。比如即时通讯系统中的每个消息，通常都有一个唯一自增的id，就可以作为游标。每次查询完当前页面的数据后，可以将最后条消息记录的id作为游标值传递给前端(客户端)。

接口：`GET /api/chatHistory/app/{appId}` 

```Java
    @GetMapping("/app/{appId}")
    public BaseResponse<Page<ChatHistory>> listAppChatHistory(@PathVariable("appId") String appIdStr,
                                                              @RequestParam(defaultValue = "10") int pageSize,
                                                              @RequestParam(required = false) LocalDateTime lastCreateTime,
                                                              HttpServletRequest request) {
        // ...
        Page<ChatHistory> result = chatHistoryService.listAppChatHistoryByPage(appId, pageSize, lastCreateTime, loginUser);
        return ResultUtils.success(result);
    }
```

查询逻辑：
```Java
    public Page<ChatHistory> listAppChatHistoryByPage(Long appId, int pageSize,
                                                      LocalDateTime lastCreateTime,
                                                      User loginUser) {
        // ...
        // 验证权限：只有应用创建者和管理员可以查看
        // ...
        ChatHistoryQueryRequest queryRequest = new ChatHistoryQueryRequest();
        queryRequest.setAppId(appId);
        queryRequest.setLastCreateTime(lastCreateTime);
        QueryWrapper queryWrapper = this.getQueryWrapper(queryRequest);
        return this.page(Page.of(1, pageSize), queryWrapper);
    }
```

游标条件在 `getQueryWrapper`：
```Java
        // 游标查询逻辑 - 只使用 createTime 作为游标
        if (lastCreateTime != null) {
            queryWrapper.lt("createTime", lastCreateTime);
        }
        // ...
        } else {
            // 默认按创建时间降序排列
            queryWrapper.orderBy("createTime", false);
        }
```
含义：

- 首次：`appId = ?`，按 `createTime DESC`，取最新 N 条
- 翻页：再加 `createTime < lastCreateTime`，继续往前取

## AI结构化输出

虽然已经能够调用AI生成代码，但直接返回字符串的方式不便于后续解析代码并保存为文件。因此我们需要将AI的输出转换为结构化的对象，利用LangChain4j的结构化输出特性可以轻松实现。
### 基本实现
1)在ai.model包下创建生成结果类，用于封装AI返回的内容:
```Java
@Data
public class HtmlCodeResult {

    private String htmlCode;

    private String description;
}

```

```Java
@Data
public class MultiFileCodeResult {

    private String htmlCode;

    private String cssCode;

    private String jsCode;

    private String description;
}

```

2)修改AI服务接口，让方法返回结构化对象:
```Java
/**
 * 生成 HTML 代码
 *
 * @param userMessage 用户消息
 * @return 生成的代码结果
 */
@SystemMessage(fromResource = "prompt/codegen-html-system-prompt.txt")
HtmlCodeResult generateHtmlCode(String userMessage);

/**
 * 生成多文件代码
 *
 * @param userMessage 用户消息
 * @return 生成的代码结果
 */
@SystemMessage(fromResource = "prompt/codegen-multi-file-system-prompt.txt")
MultiFileCodeResult generateMultiFileCode(String userMessage);

```

![[ScreenShot_2026-08-30_005712_744.png]]
### 设置
max_token 以防止输出截断
OpenAl相关文档提到了 response_format_json_schema配置，可以严格确保结构化输出生效: DeepSeek有自己的实现，反正要根据不同ai，改一下配置，让ai严格以json格式输出


## SSE流式输出

为了提升用户体验，需要引入SSE(Server-Sent Events)流式输出，像打字机一样，AI返回一个词，前端输出
一个词。
### 技术选型
对比了LangChain4j+Reactor 和TokenStream（LangChain4j原生实现），发现TokenStream外面还要包裹一层Flux才能在前后端传递，比较麻烦，加上LangChain4j现在还在快速迭代，所以放弃了这种实现

### 代码实现
1）首先配置流式模型:
```Java
langchain4j:
  open-ai:
    streaming-chat-model:
      base-url: https://api.deepseek.com
      api-key: <Your API Key>
      model-name: deepseek-chat
      max-tokens: 8192
      log-requests: true
      log-responses: true

```

2）在创建AIService的工厂类中注入流式模型:
```Java
@Configuration
public class AiCodeGeneratorServiceFactory {

    @Resource
    private ChatModel chatModel;

    @Resource
    private StreamingChatModel streamingChatModel;

    @Bean
    public AiCodeGeneratorService aiCodeGeneratorService() {
        return AiServices.builder(AiCodeGeneratorService.class)
                .chatModel(chatModel)
                .streamingChatModel(streamingChatModel)
                .build();
    }
}

```

3）在AIService中新增流式方法，跟之前方法的区别在于返回值改为了Flux对象:
```Java
/**
 * 生成 HTML 代码（流式）
 *
 * @param userMessage 用户消息
 * @return 生成的代码结果
 */
@SystemMessage(fromResource = "prompt/codegen-html-system-prompt.txt")
Flux<String> generateHtmlCodeStream(String userMessage);

/**
 * 生成多文件代码（流式）
 *
 * @param userMessage 用户消息
 * @return 生成的代码结果
 */
@SystemMessage(fromResource = "prompt/codegen-multi-file-system-prompt.txt")
Flux<String> generateMultiFileCodeStream(String userMessage);

```

4）编写解析逻辑。
由于流式输出返回的是字符串片段，我们需要在AI全部返回完成后进行解析。
由于代码解析逻辑相对复杂，单独在core包下创建代码解析器codeParser。核心逻辑是通过正则表达式从完整字符串中提取到对应的代码块，并返回结构化输出对象，这样可以复用之前的文件保存器。

```Java
/**
 * 代码解析器
 * 提供静态方法解析不同类型的代码内容
 *
 * @author yupi
 */
public class CodeParser {

    private static final Pattern HTML_CODE_PATTERN = Pattern.compile("```html\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);
    private static final Pattern CSS_CODE_PATTERN = Pattern.compile("```css\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);
    private static final Pattern JS_CODE_PATTERN = Pattern.compile("```(?:js|javascript)\\s*\\n([\\s\\S]*?)```", Pattern.CASE_INSENSITIVE);

    /**
     * 解析 HTML 单文件代码
     */
    public static HtmlCodeResult parseHtmlCode(String codeContent) {
        HtmlCodeResult result = new HtmlCodeResult();
        // 提取 HTML 代码
        String htmlCode = extractHtmlCode(codeContent);
        if (htmlCode != null && !htmlCode.trim().isEmpty()) {
            result.setHtmlCode(htmlCode.trim());
        } else {
            // 如果没有找到代码块，将整个内容作为HTML
            result.setHtmlCode(codeContent.trim());
        }
        return result;
    }

    /**
     * 解析多文件代码（HTML + CSS + JS）
     */
    public static MultiFileCodeResult parseMultiFileCode(String codeContent) {
        MultiFileCodeResult result = new MultiFileCodeResult();
        // 提取各类代码
        String htmlCode = extractCodeByPattern(codeContent, HTML_CODE_PATTERN);
        String cssCode = extractCodeByPattern(codeContent, CSS_CODE_PATTERN);
        String jsCode = extractCodeByPattern(codeContent, JS_CODE_PATTERN);
        // 设置HTML代码
        if (htmlCode != null && !htmlCode.trim().isEmpty()) {
            result.setHtmlCode(htmlCode.trim());
        }
        // 设置CSS代码
        if (cssCode != null && !cssCode.trim().isEmpty()) {
            result.setCssCode(cssCode.trim());
        }
        // 设置JS代码
        if (jsCode != null && !jsCode.trim().isEmpty()) {
            result.setJsCode(jsCode.trim());
        }
        return result;
    }

    /**
     * 提取HTML代码内容
     *
     * @param content 原始内容
     * @return HTML代码
     */
    private static String extractHtmlCode(String content) {
        Matcher matcher = HTML_CODE_PATTERN.matcher(content);
        if (matcher.find()) {
            return matcher.group(1);
        }
        return null;
    }

    /**
     * 根据正则模式提取代码
     *
     * @param content 原始内容
     * @param pattern 正则模式
     * @return 提取的代码
     */
    private static String extractCodeByPattern(String content, Pattern pattern) {
        Matcher matcher = pattern.matcher(content);
        if (matcher.find()) {
            return matcher.group(1);
        }
        return null;
    }
}

```
5)在AicodeGeneratorFacade 中添加流式调用AI的方法。
针对每种生成模式，分别提供一个“生成代码并保存”的方法，核心逻辑都是:拼接AI实时响应的字符串，并在流式返回完成后解析字符串并保存代码文件。
```Java
/**
 * 生成 HTML 模式的代码并保存（流式）
 *
 * @param userMessage 用户提示词
 * @return 保存的目录
 */
private Flux<String> generateAndSaveHtmlCodeStream(String userMessage) {
    Flux<String> result = aiCodeGeneratorService.generateHtmlCodeStream(userMessage);
    // 当流式返回生成代码完成后，再保存代码
    StringBuilder codeBuilder = new StringBuilder();
    return result
            .doOnNext(chunk -> {
                // 实时收集代码片段
                codeBuilder.append(chunk);
            })
            .doOnComplete(() -> {
                // 流式返回完成后保存代码
                try {
                    String completeHtmlCode = codeBuilder.toString();
                    HtmlCodeResult htmlCodeResult = CodeParser.parseHtmlCode(completeHtmlCode);
                    // 保存代码到文件
                    File savedDir = CodeFileSaver.saveHtmlCodeResult(htmlCodeResult);
                    log.info("保存成功，路径为：" + savedDir.getAbsolutePath());
                } catch (Exception e) {
                    log.error("保存失败: {}", e.getMessage());
                }
            });
}

/**
 * 生成多文件模式的代码并保存（流式）
 *
 * @param userMessage 用户提示词
 * @return 保存的目录
 */
private Flux<String> generateAndSaveMultiFileCodeStream(String userMessage) {
    Flux<String> result = aiCodeGeneratorService.generateMultiFileCodeStream(userMessage);
    // 当流式返回生成代码完成后，再保存代码
    StringBuilder codeBuilder = new StringBuilder();
    return result
            .doOnNext(chunk -> {
                // 实时收集代码片段
                codeBuilder.append(chunk);
            })
            .doOnComplete(() -> {
                // 流式返回完成后保存代码
                try {
                    String completeMultiFileCode = codeBuilder.toString();
                    MultiFileCodeResult multiFileResult = CodeParser.parseMultiFileCode(completeMultiFileCode);
                    // 保存代码到文件
                    File savedDir = CodeFileSaver.saveMultiFileCodeResult(multiFileResult);
                    log.info("保存成功，路径为：" + savedDir.getAbsolutePath());
                } catch (Exception e) {
                    log.error("保存失败: {}", e.getMessage());
                }
            });
}

```

6）在AicodeGeneratorFacade 中编写统一入口，根据生成模式枚举选择对应的流式方法:
```Java
/**
 * 统一入口：根据类型生成并保存代码（流式）
 *
 * @param userMessage     用户提示词
 * @param codeGenTypeEnum 生成类型
 */
public Flux<String> generateAndSaveCodeStream(String userMessage, CodeGenTypeEnum codeGenTypeEnum) {
    if (codeGenTypeEnum == null) {
        throw new BusinessException(ErrorCode.SYSTEM_ERROR, "生成类型为空");
    }
    return switch (codeGenTypeEnum) {
        case HTML -> generateAndSaveHtmlCodeStream(userMessage);
        case MULTI_FILE -> generateAndSaveMultiFileCodeStream(userMessage);
        default -> {
            String errorMessage = "不支持的生成类型：" + codeGenTypeEnum.getValue();
            throw new BusinessException(ErrorCode.SYSTEM_ERROR, errorMessage);
        }
    };
}

```

### bug踩坑
#### SSE流式接口优化
目前虽然能流式输出了，但其实获取到的数据是有问题的!我们还要对SSE接口进行优化，解决2个问题。
1. 解决空格丢失问题
前端使用EventSource对接目前的接口时，会出现空格丢失问题。
解决方案是在后端封装数据，可以参考DeepSeek的做法，将原本的返回值封装到JSON中:
![[ScreenShot_2026-08-30_030352_559.png]]

除了这种方式外，也可以在后端对空格进行转义，前端再转回来。

#### 主动告诉前端生成完成
在SSE中，当服务器关闭连接时，会触发客户端的onclose事件，这是前端判断流结束的标准方式。但是onclose事件会在连接正常结束(服务器主动关闭)和异常中断(如网络问题)时都触发，前端就很难区分到底后端是正常响应了所有数据、还是异常中断了。
因此，我们最好在后端添加一个明确的done事件，这样可以更清晰地区分流的正常结束和异常中断。
修改接口代码，额外追加结束事件:
```Java
@GetMapping(value = "/chat/gen/code", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> chatToGenCode(@RequestParam Long appId,
                                                   @RequestParam String message,
                                                   HttpServletRequest request) {
    // 参数校验
    ThrowUtils.throwIf(appId == null || appId <= 0, ErrorCode.PARAMS_ERROR, "应用ID无效");
    ThrowUtils.throwIf(StrUtil.isBlank(message), ErrorCode.PARAMS_ERROR, "用户消息不能为空");
    // 获取当前登录用户
    User loginUser = userService.getLoginUser(request);
    // 调用服务生成代码（流式）
    Flux<String> contentFlux = appService.chatToGenCode(appId, message, loginUser);
    // 转换为 ServerSentEvent 格式
    return contentFlux
            .map(chunk -> {
                // 将内容包装成JSON对象
                Map<String, String> wrapper = Map.of("d", chunk);
                String jsonData = JSONUtil.toJsonStr(wrapper);
                return ServerSentEvent.<String>builder()
                        .data(jsonData)
                        .build();
            })
            .concatWith(Mono.just(
                    // 发送结束事件
                    ServerSentEvent.<String>builder()
                            .event("done")
                            .data("")
                            .build()
            ));
}

```
效果如下：

![[ScreenShot_2026-08-30_030633_492.png]]

## 开发工具
### 写文件工具
```Java
/**
 * 文件写入工具
 * 支持 AI 通过工具调用的方式写入文件
 */
@Slf4j
public class FileWriteTool {

    @Tool("写入文件到指定路径")
    public String writeFile(
            @P("文件的相对路径")
            String relativeFilePath,
            @P("要写入文件的内容")
            String content,
            @ToolMemoryId Long appId
    ) {
        try {
            Path path = Paths.get(relativeFilePath);
            if (!path.isAbsolute()) {
                // 相对路径处理，创建基于 appId 的项目目录
                String projectDirName = "vue_project_" + appId;
                Path projectRoot = Paths.get(AppConstant.CODE_OUTPUT_ROOT_DIR, projectDirName);
                path = projectRoot.resolve(relativeFilePath);
            }
            // 创建父目录（如果不存在）
            Path parentDir = path.getParent();
            if (parentDir != null) {
                Files.createDirectories(parentDir);
            }
            // 写入文件内容
            Files.write(path, content.getBytes(),
                    StandardOpenOption.CREATE,
                    StandardOpenOption.TRUNCATE_EXISTING);
            log.info("成功写入文件: {}", path.toAbsolutePath());
            // 注意要返回相对路径，不能让 AI 把文件绝对路径返回给用户
            return "文件写入成功: " + relativeFilePath;
        } catch (IOException e) {
            String errorMessage = "文件写入失败: " + relativeFilePath + ", 错误: " + e.getMessage();
            log.error(errorMessage, e);
            return errorMessage;
        }
    }
}

```
注意，工具必须要返回相对路径，不能让AI把文件绝对路径返回给用户，会直接暴露服务器的存储路径!


## AI开发框架选型

AI开发框架的作用是简化项目中开发AI应用的过程。实际企业开发中，可不是调用一下AI的API接口这么简单，还有像RAG检索增强生成、Tools工具调用、MCP模型上下文协议等典型场景，这些功能如果都自己开发，那成本太高了。

目前主流的Java AI开发框架当属Spring AI 和 LangChain4j。我其实会更喜欢Spring AI 的开发模式，而且SpringAI目前支持的能力更多，还有国内Spring AI Alibaba的巨头加持，生态更好，遇到问题更容易解决;
LangChain4j的优势在于可以独立于Spring项目使用，更自由灵活一些。

### 补充一点优点
。。。

### 个人发展
我以前用过LangChain和Spring AI，想尝试一下新的
### 配置
```yaml
# AI
langchain4j:
  open-ai:
    chat-model:
      base-url: https://api.deepseek.com
      api-key: <Your API Key>
      model-name: deepseek-chat
      log-requests: true
      log-responses: true

```

## 应用部署

### 部署方案
部署的整体思路是: 把本地生成的文件同步到一个Web服务器上。可以是同一个服务器的不同目录，也可以是不同服务器，但显然前者成本更低。

![[ScreenShot_2026-08-30_030904_117.png]]

采用混合方案: 使用Spring Boot接口实现AI生成的网页预览，使用Nginx提供网站部署服务。

```
nginx.conf
```

### 开发
部署接口接受appld作为请求参数，返回可访问的URL地址 ${部署域名}/{deployKey}。
部署流程如下:
1.参数校验: 比如是否存在App、用户是否有权限部署该应用(仅本人可以部署
2.生成deployKey: 之前设计库表时已经提到了deployKey的生成逻辑(6位大小写字母+数字)，还要注意不能跟已有的key重复;此外，每个app只生成一次deployKey，已有则不生成。
3.部署操作: 本质是将code_output 目录下的临时文件复制到code_deploy 目录下，为了简化访问地址，直接将deployKey作为文件名。
1) 首先在Appconstant 中定义常量:
```Java
/**
 * 应用生成目录
 */
String CODE_OUTPUT_ROOT_DIR = System.getProperty("user.dir") + "/tmp/code_output";

/**
 * 应用部署目录
 */
String CODE_DEPLOY_ROOT_DIR = System.getProperty("user.dir") + "/tmp/code_deploy";

/**
 * 应用部署域名
 */
String CODE_DEPLOY_HOST = "http://localhost";

```

CodeFileSaverTemplate中使用文件保存根目录常量(用于保存生成的文件):

```Java
// 文件保存根目录
protected static final String FILE_SAVE_ROOT_DIR = AppConstant.CODE_OUTPUT_ROOT_DIR;
```

StaticResourceController中使用文件保存根目录常量，因为要在生成时就预览效果:

```Java
// 应用生成根目录（用于浏览）
private static final String PREVIEW_ROOT_DIR = AppConstant.CODE_OUTPUT_ROOT_DIR;
```

2) 编写部署请求类:

```Java
@Data
public class AppDeployRequest implements Serializable {

    /**
     * 应用 id
     */
    private Long appId;

    private static final long serialVersionUID = 1L;
}

```

3) 基于上述流程，在AppService中编写部署服务的代码:

```Java
@Override
public String deployApp(Long appId, User loginUser) {
    // 1. 参数校验
    ThrowUtils.throwIf(appId == null || appId <= 0, ErrorCode.PARAMS_ERROR, "应用 ID 不能为空");
    ThrowUtils.throwIf(loginUser == null, ErrorCode.NOT_LOGIN_ERROR, "用户未登录");
    // 2. 查询应用信息
    App app = this.getById(appId);
    ThrowUtils.throwIf(app == null, ErrorCode.NOT_FOUND_ERROR, "应用不存在");
    // 3. 验证用户是否有权限部署该应用，仅本人可以部署
    if (!app.getUserId().equals(loginUser.getId())) {
        throw new BusinessException(ErrorCode.NO_AUTH_ERROR, "无权限部署该应用");
    }
    // 4. 检查是否已有 deployKey
    String deployKey = app.getDeployKey();
    // 没有则生成 6 位 deployKey（大小写字母 + 数字）
    if (StrUtil.isBlank(deployKey)) {
        deployKey = RandomUtil.randomString(6);
    }
    // 5. 获取代码生成类型，构建源目录路径
    String codeGenType = app.getCodeGenType();
    String sourceDirName = codeGenType + "_" + appId;
    String sourceDirPath = AppConstant.CODE_OUTPUT_ROOT_DIR + File.separator + sourceDirName;
    // 6. 检查源目录是否存在
    File sourceDir = new File(sourceDirPath);
    if (!sourceDir.exists() || !sourceDir.isDirectory()) {
        throw new BusinessException(ErrorCode.SYSTEM_ERROR, "应用代码不存在，请先生成代码");
    }
    // 7. 复制文件到部署目录
    String deployDirPath = AppConstant.CODE_DEPLOY_ROOT_DIR + File.separator + deployKey;
    try {
        FileUtil.copyContent(sourceDir, new File(deployDirPath), true);
    } catch (Exception e) {
        throw new BusinessException(ErrorCode.SYSTEM_ERROR, "部署失败：" + e.getMessage());
    }
    // 8. 更新应用的 deployKey 和部署时间
    App updateApp = new App();
    updateApp.setId(appId);
    updateApp.setDeployKey(deployKey);
    updateApp.setDeployedTime(LocalDateTime.now());
    boolean updateResult = this.updateById(updateApp);
    ThrowUtils.throwIf(!updateResult, ErrorCode.OPERATION_ERROR, "更新应用部署信息失败");
    // 9. 返回可访问的 URL
    return String.format("%s/%s/", AppConstant.CODE_DEPLOY_HOST, deployKey);
}

```

这个实现的优点在于支持重复部署。如果应用已经有deployKey，就直接使用现有的;如果没有，就生成一个新的。这样既保证了URL的稳定性，又支持了代码的更新。缺点是不支持区分同一个应用多次部署的版本。
如果系统用量极大，为了减少deployKey重复概率，可以添加数据库查重+重试。但我觉得概率太低了，用户自己重试的成本也不高，就不加了。

4) 编写接口:
```Java
/**
 * 应用部署
 *
 * @param appDeployRequest 部署请求
 * @param request          请求
 * @return 部署 URL
 */
@PostMapping("/deploy")
public BaseResponse<String> deployApp(@RequestBody AppDeployRequest appDeployRequest, HttpServletRequest request) {
    ThrowUtils.throwIf(appDeployRequest == null, ErrorCode.PARAMS_ERROR);
    Long appId = appDeployRequest.getAppId();
    ThrowUtils.throwIf(appId == null || appId <= 0, ErrorCode.PARAMS_ERROR, "应用 ID 不能为空");
    // 获取当前登录用户
    User loginUser = userService.getLoginUser(request);
    // 调用服务部署应用
    String deployUrl = appService.deployApp(appId, loginUser);
    return ResultUtils.success(deployUrl);
}

```


## 权限检验

### 权限校验注解
首先编写权限校验注解，放到包下:annotation
```Java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface AuthCheck {

    /**
     * 必须有某个角色
     */
    String mustRole() default "";
}
```

### 权限校验切面
编写权限校验AOP，采用**环绕通知**，在**打上该注解的**方法执行前后进行一些额外的操作，比如校验权限。代码如下，放到 aop包下:

```Java
@Aspect
@Component
public class AuthInterceptor {

    @Resource
    private UserService userService;

    /**
     * 执行拦截
     *
     * @param joinPoint 切入点
     * @param authCheck 权限校验注解
     */
    @Around("@annotation(authCheck)")
    public Object doInterceptor(ProceedingJoinPoint joinPoint, AuthCheck authCheck) throws Throwable {
        String mustRole = authCheck.mustRole();
        RequestAttributes requestAttributes = RequestContextHolder.currentRequestAttributes();
        HttpServletRequest request = ((ServletRequestAttributes) requestAttributes).getRequest();
        // 当前登录用户
        User loginUser = userService.getLoginUser(request);
        UserRoleEnum mustRoleEnum = UserRoleEnum.getEnumByValue(mustRole);
        // 不需要权限，放行
        if (mustRoleEnum == null) {
            return joinPoint.proceed();
        }
        // 以下为：必须有该权限才通过
        // 获取当前用户具有的权限
        UserRoleEnum userRoleEnum = UserRoleEnum.getEnumByValue(loginUser.getUserRole());
        // 没有权限，拒绝
        if (userRoleEnum == null) {
            throw new BusinessException(ErrorCode.NO_AUTH_ERROR);
        }
        // 要求必须有管理员权限，但用户没有管理员权限，拒绝
        if (UserRoleEnum.ADMIN.equals(mustRoleEnum) && !UserRoleEnum.ADMIN.equals(userRoleEnum)) {
            throw new BusinessException(ErrorCode.NO_AUTH_ERROR);
        }
        // 通过权限校验，放行
        return joinPoint.proceed();
    }
}
```

### 使用注解
只要给方法添加了@Authcheck 注解，就必须要登录，否则会抛出异常。
可以设置mustRole为管理员，这样仅管理员才能使用该接口:

```Java
@AuthCheck(mustRole = UserConstant.ADMIN_ROLE)
```
