## inspect 怎么统一benchmark格式？
### 1. 运行时统一：`Task` 三件套

Inspect AI 规定：不管 benchmark 来自哪里，必须组装成 `Task(dataset, solver, scorer)`。

框架里的 `Task` 定义（Inspect AI 源码）：
```Python
class Task:
    r"""Evaluation task.

    Tasks are the basis for defining and running evaluations.
    """

    def __init__(
        self,
        dataset: Dataset | Sequence[Sample] | None = None,
        setup: Solver | list[Solver] | None = None,
        solver: Solver | Agent | list[Solver] = generate(),
        cleanup: Callable[[TaskState], Awaitable[None]] | None = None,
        scorer: "Scorers" | None = None,
```

每道题统一为 `Sample`：
```Python
class Sample(BaseModel):
    r"""Sample for an evaluation task."""
    ...
    input: str | list[ChatMessage]
    """The input to be submitted to the model."""

    choices: list[str] | None = Field(default=None)
    """List of available answer choices (used only for multiple-choice evals)."""

    target: str | list[str] = Field(default_factory=str)
    """Ideal target output. May be a literal value or narrative text to be used by a model grader."""

    id: int | str | None = Field(default=None)
    """Unique identifier for sample."""

    metadata: dict[str, Any] | None = Field(default=None)
```

### 2. 数据适配：把异构数据映射到 `Sample`

#### 方式 A：手写 `record_to_sample`（适合结构特殊的 dataset）

GSM8K 原始字段是 `question` / `answer`（answer 里用 `####` 分隔推理和最终答案），适配器把它拆成标准字段:
```Python
def record_to_sample(record: dict[str, Any]) -> Sample:
    DELIM = "####"
    input = record["question"]
    answer = record["answer"].split(DELIM)
    target = answer.pop().strip()
    reasoning = DELIM.join(answer)
    id = create_stable_id(input, prefix="gsm8k")
    return Sample(
        id=id, input=input, target=target, metadata={"reasoning": reasoning.strip()}
    )
```

##### 例子：GSM8K — 手写 `record_to_sample`

原始数据（HuggingFace `openai/gsm8k`）大致长这样：
```json
{
  "question": "Janet's ducks lay 16 eggs per day...",
  "answer": "Janet sells 16 - 3 - 4 = 9 duck eggs...\n####\n18"
}
```
特点是：`answer` 里用 `####` 把「推理过程」和「最终答案」拼在一起，不是直接的 `target` 字段。
适配代码（`gsm8k.py`）：
```Python
def record_to_sample(record: dict[str, Any]) -> Sample:
    DELIM = "####"
    input = record["question"]
    answer = record["answer"].split(DELIM)
    target = answer.pop().strip()
    reasoning = DELIM.join(answer)
    id = create_stable_id(input, prefix="gsm8k")
    return Sample(
        id=id, input=input, target=target, metadata={"reasoning": reasoning.strip()}
    )
```
映射关系：
```
原始 record                    →  Sample
─────────────────────────────────────────────────
record["question"]             →  input      （题目）
answer 中 #### 后面的部分      →  target     （"18"）
answer 中 #### 前面的部分      →  metadata.reasoning （few-shot 用）
hash(question)                 →  id
```
#### 方式 B：声明式 `FieldSpec`（适合字段名可直接映射的 HF dataset）
SWE-bench 用 `FieldSpec` 声明「原始列 → Sample 字段」的映射，不用逐行写转换逻辑：
```Python
    samples = hf_dataset(
        path=dataset,
        split=split,
        sample_fields=FieldSpec(
            input="problem_statement",
            id="instance_id",
            metadata=[
                "base_commit",
                "patch",
                "PASS_TO_PASS",
                "FAIL_TO_PASS",
                "test_patch",
                "version",
                "repo",
                "environment_setup_commit",
                "hints_text",
                "created_at",
            ],
        ),
        revision=revision,
    )
```

##### 例子：SWE-bench — 声明式 `FieldSpec`
原始数据（HuggingFace `princeton-nlp/SWE-bench_Verified`）大致长这样：
```Python
{
  "instance_id": "django__django-11039",
  "problem_statement": "Rename 'url' to 'uri' in ...",
  "repo": "django/django",
  "base_commit": "abc123...",
  "patch": "...",
  "test_patch": "...",
  "FAIL_TO_PASS": "[\"test_foo\"]",
  "PASS_TO_PASS": "[\"test_bar\"]",
  "version": "3.2",
  ...
}
```

字段很多，但名字和 Sample 字段大多能直接对应，不需要复杂解析。

适配代码（`swe_bench_hermes.py`）— 用 `FieldSpec` 声明映射：

映射关系：
```
原始 record                         →  Sample
──────────────────────────────────────────────────────
record["problem_statement"]         →  input
record["instance_id"]               →  id
record["base_commit"] 等 10 个字段   →  metadata（原样保留）
（无标准答案字段）                   →  target = ""（靠 scorer 跑测试打分）
```

## inspect_evals 如何保证评测可复现
同样跑一个 benchmark，不同时间、不同机器、不同人跑，结果对不上。常见原因：

- 数据集更新了（HuggingFace 上同一个 dataset 内容变了）
- 依赖库版本变了（scorer 逻辑、框架行为不同）
- 评测代码/prompt 改了，但没记录版本
- 运行环境不一致（Docker 镜像、系统差异）
- 模型本身有随机性（temperature 等）

inspect_evals 用 多层 pin + 版本标记 来压这些问题，不是单靠某一个机制。

### 1. 数据集 pin 到具体 revision

HuggingFace 上的 dataset 默认是可变的（会更新）。inspect_evals 要求 必须传 `revision`（commit hash），不传直接报错：
```Python
def _ensure_revision(func_name: str, kwargs: dict[str, Any]) -> None:
    if not kwargs.get("revision"):
        raise TypeError(
            f"{func_name}() requires a 'revision' keyword argument "
            "to ensure reproducibility. Pass a specific commit hash or tag."
        )
```

每个 benchmark 在代码里写死 revision 常量，例如 SWE-bench：
```Python
SWE_BENCH_VERIFIED_DATASET = "princeton-nlp/SWE-bench_Verified"
SWE_BENCH_VERIFIED_REVISION = "c104f840cc67f8b6eec6f759ebc8b2693d585d4a"
```
GSM8K 同理：
```Python
DATASET_PATH = "openai/gsm8k"
GSM8K_DATASET_REVISION = "cc7b047b6e5bb11b4f1af84efc572db110a51b3c"
```
### 2. `eval.yaml` 声明外部资源的状态
每个 benchmark 的 `eval.yaml` 不只写描述，还登记 用了哪些外部资源、是否 pin 住：
```Python
external_assets:
  - type: git_clone
    source: "https://github.com/swe-bench/experiments"
    fetch_method: git_clone
    state: pinned
    comment: Pinned to commit 559cf877c1095c2e244af73b2de42bd53bd0c9d5 in download_baselines.sh
  - type: huggingface
    source: princeton-nlp/SWE-bench_Verified
    fetch_method: load_dataset
    state: pinned
```

`state: pinned` 表示这个资源必须锁到具体 commit，不能漂在 `main` / `latest` 上。这是 文档 + CI 审查 层面的约束，让维护者不能悄悄换掉数据源

### 3. Task 版本号（`N-X`）写进评测日志

评测逻辑、prompt、scorer 变了，结果可能不可比。inspect_evals 给每个 benchmark 定版本，例如 SWE-bench 是 `"3-C"`：

```
version: "3-C"
```
规则（`TASK_VERSIONING.md`）：

|部分|含义|何时 bump|
|---|---|---|
|`N`（如 3）|可比性版本 — 影响分数对比|scorer 改了、prompt 改了、dataset 换了|
|`X`（如 C）|接口版本 — 影响 CLI 参数|task 函数签名、参数名变了|

版本会写进 Task 和日志 metadata：
```Python
    def to_metadata(self) -> dict[str, Any]:
        return {
            "full_task_version": self.full_version,
            "task_interface_version": self.interface_version,
            "task_comparability_version": self.comparability_version,
        }
```

```
        version=EVAL_VERSION.comparability_version,
        metadata=EVAL_VERSION.to_metadata(),
```
跑完后看 `logs/`，能知道这次结果是 哪个 task 版本 产出的。对比两次跑分，先看 `task_comparability_version` 是否相同，不同就不该直接比。

### 4. 依赖 pin 住
#### Python 包

- 根目录有 `uv.lock`，锁定完整依赖树
- 各 benchmark 按需装 optional group（如 `swe_bench` → `swebench>=3.0.15, docker`）
- 从 git 拉的依赖也 pin 到具体 commit：

```
"instruction-following-eval" = { git = "https://github.com/josejg/instruction_following_eval", rev = "0c495b2" }
livebench = { git = "https://github.com/LiveBench/LiveBench.git", rev = "1c4c655" }
mlebench  = { git = "https://github.com/openai/mle-bench.git",   rev = "2451bcb" }
cvebench = { git = "https://github.com/Scott-Simmons/cve-bench.git", rev = "92541add2ebd89e5b15ed260eb5d0e9b5102c33e"}
```
### 运行环境（SWE-bench）

每道题自带 `base_commit`，Hermes solver checkout 到 固定 commit：
```
    run(["git", "clone", str(mirror_dir), str(workdir)], timeout=git_timeout, check=True, env=env)
    run(["git", "checkout", base_commit], cwd=workdir, timeout=git_timeout, check=True, env=env)
    run(["git", "reset", "--hard", base_commit], cwd=workdir, timeout=git_timeout, check=True, env=env)
```
Scorer 在 预构建 Docker 镜像 里跑测试，环境一致：
```
DEFAULT_IMAGE_TEMPLATE = "ghcr.io/epoch-research/swe-bench.eval.{arch}.{id}:latest"
```

镜像按 `instance_id` 区分，每道题对应固定环境；`:latest` 标签本身是潜在漂移点，但镜像内容按 instance 预构建，实际变动较小。

### 5. Prompt / 参数也代码化、可追踪

SWE-bench 的 prompt 模板是常量，不是运行时随意改：
```
DEFAULT_INPUT_PROMPT = "Please solve the following coding issue:\n\n{issue_text}"
```
CLI 参数（`--limit`、`--model`、`-M temperature=0`）和 task 参数（`-T revision=xxx`）都会进 Inspect 的 EvalLog。以后查 log 能还原「当时怎么跑的」。

### 还解决不了什么

inspect_evals 主要保证 benchmark 侧 可复现，以下仍可能引入差异：

|因素|说明|
|---|---|
|模型 API|云端模型可能 silently 更新，同样 `gpt-4` 行为会变|
|模型随机性|temperature > 0 时，同题多次跑结果不同|
|外部 CLI|如 Hermes，版本未在 inspect_evals 里 pin|
|Docker `:latest`|镜像 tag 理论上可能更新（虽按 instance 预构建）|
|硬件/OS|GPU、网络延迟影响 Agent 行为|

所以更准确的说法是：inspect_evals 把「数据集、评测代码、依赖、环境」尽量锁死，并在 log 里记录版本；模型和非框架组件的漂移需要你自己额外控制（固定 model 版本、temperature=0、pin Hermes 版本等）。