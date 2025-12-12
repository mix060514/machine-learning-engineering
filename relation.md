# Machine Learning Engineering Agent 架構分析

本文檔詳細分析了 MLE Agent 系統的架構，包含所有 Agent 之間的關係、Sub-Agent 結構以及 Tool 依賴關係。

## 1. Agent 總覽

| Agent 類型 | 名稱 | 描述 |
|-----------|------|------|
| **Root Agent** | `mle_frontdoor_agent` | 系統入口點，處理用戶請求 |
| **Sequential Agent** | `mle_pipeline_agent` | 主管線，依序執行 4 個子 Agent |
| **Sequential Agent** | `initialization_agent` | 初始化階段，生成初始解決方案 |
| **Parallel Agent** | `refinement_agent` | 優化階段，平行執行消融研究 |
| **Sequential Agent** | `ensemble_agent` | 集成階段，組合多個解決方案 |
| **Loop Agent** | `submission_agent` | 提交階段，生成最終提交文件 |

---

## 2. Agent 關係圖

```mermaid
flowchart TB
    subgraph Root["🏠 Root"]
        root_agent["<b>mle_frontdoor_agent</b><br/>(LLM Agent)"]
    end
    
    subgraph Pipeline["📊 MLE Pipeline (Sequential)"]
        mle_pipeline["<b>mle_pipeline_agent</b>"]
    end
    
    subgraph Phase1["🚀 Phase 1: Initialization"]
        init_agent["<b>initialization_agent</b><br/>(Sequential)"]
        task_summary["task_summarization_agent"]
        init_parallel["init_parallel_agent<br/>(Parallel)"]
        
        subgraph Solution1["Solution 1"]
            init_sol_1["init_solution_gen_agent_1"]
            model_retriever_1["model_retriever_loop_agent_1"]
            model_eval_1["model_eval_and_debug_loop_agent"]
            rank_1["rank_agent_1"]
            merger_1["merge_and_debug_loop_agent"]
            selection_1["selection_agent_1"]
            check_data_1["check_data_use_and_debug_loop_agent"]
        end
        
        subgraph Solution2["Solution 2"]
            init_sol_2["init_solution_gen_agent_2"]
        end
    end
    
    subgraph Phase2["🔧 Phase 2: Refinement"]
        refine_agent["<b>refinement_agent</b><br/>(Parallel)"]
        
        subgraph Refine1["Refinement Path 1"]
            ablation_loop_1["ablation_and_refine_loop_agent_1<br/>(Loop)"]
            ablation_refine_1["ablation_and_refine_agent_1"]
            ablation_debug_1["ablation_and_debug_loop_agent_1"]
            ablation_summary_1["ablation_summary_agent_1"]
            init_plan_loop_1["init_plan_loop_agent_1"]
            init_plan_impl_1["init_plan_implement_agent_1"]
            refine_inner_1["refine_inner_loop_agent_1"]
        end
    end
    
    subgraph Phase3["🎯 Phase 3: Ensemble"]
        ensemble_agent["<b>ensemble_agent</b><br/>(Sequential)"]
        init_ensemble_plan["init_ensemble_plan_agent"]
        init_ensemble_impl["init_ensemble_plan_implement_agent"]
        ensemble_refine_loop["ensemble_plan_refine_and_implement_loop_agent<br/>(Loop)"]
        ensemble_refine_impl["ensemble_plan_refine_and_implement_agent"]
    end
    
    subgraph Phase4["📤 Phase 4: Submission"]
        submission_agent["<b>submission_agent</b><br/>(Loop)"]
    end
    
    %% Connections
    root_agent --> mle_pipeline
    mle_pipeline --> init_agent
    mle_pipeline --> refine_agent
    mle_pipeline --> ensemble_agent
    mle_pipeline --> submission_agent
    
    init_agent --> task_summary
    init_agent --> init_parallel
    init_parallel --> init_sol_1
    init_parallel --> init_sol_2
    
    init_sol_1 --> model_retriever_1
    init_sol_1 --> model_eval_1
    init_sol_1 --> rank_1
    init_sol_1 --> merger_1
    init_sol_1 --> selection_1
    init_sol_1 --> check_data_1
    
    refine_agent --> ablation_loop_1
    ablation_loop_1 --> ablation_refine_1
    ablation_refine_1 --> ablation_debug_1
    ablation_refine_1 --> ablation_summary_1
    ablation_refine_1 --> init_plan_loop_1
    ablation_refine_1 --> init_plan_impl_1
    ablation_refine_1 --> refine_inner_1
    
    ensemble_agent --> init_ensemble_plan
    ensemble_agent --> init_ensemble_impl
    ensemble_agent --> ensemble_refine_loop
    ensemble_refine_loop --> ensemble_refine_impl
    
    %% Styling
    classDef root fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef sequential fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef parallel fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef loop fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    classDef agent fill:#fce4ec,stroke:#c2185b,stroke-width:1px
    
    class root_agent root
    class mle_pipeline,init_agent,ensemble_agent sequential
    class refine_agent,init_parallel parallel
    class ablation_loop_1,ensemble_refine_loop,submission_agent loop
```

---

## 3. 詳細的 Sub-Agent 階層圖

```mermaid
flowchart LR
    subgraph Legend["圖例"]
        l1["🔷 LLM Agent"]
        l2["📋 Sequential Agent"]
        l3["⚡ Parallel Agent"]
        l4["🔄 Loop Agent"]
    end
```

### 3.1 Initialization Agent 詳細結構

```mermaid
flowchart TB
    init["📋 initialization_agent<br/>(Sequential)"]
    
    subgraph Summarization["Task Summarization"]
        task_sum["🔷 task_summarization_agent"]
    end
    
    subgraph ParallelInit["⚡ init_parallel_agent"]
        direction TB
        
        subgraph Sol1["init_solution_gen_agent_1"]
            mr1["🔄 model_retriever_loop_agent_1"]
            mr1_inner["🔷 model_retriever_agent_1"]
            
            me1_1["🔄 model_eval_and_debug_loop_agent_1_1"]
            me1_2["🔄 model_eval_and_debug_loop_agent_1_2"]
            
            rank1["📋 rank_agent_1"]
            
            merge1["🔄 merge_and_debug_loop_agent_1_1"]
            merge_state1["📋 merger_states_update_agent_1_1"]
            
            select1["📋 selection_agent_1"]
            check1["🔄 check_data_use_loop_1"]
        end
        
        subgraph Sol2["init_solution_gen_agent_2"]
            mr2["🔄 model_retriever_loop_agent_2"]
        end
    end
    
    init --> task_sum
    init --> ParallelInit
    
    mr1 --> mr1_inner
    Sol1 --> mr1
    Sol1 --> me1_1
    Sol1 --> me1_2
    Sol1 --> rank1
    Sol1 --> merge1
    Sol1 --> merge_state1
    Sol1 --> select1
    Sol1 --> check1
```

### 3.2 Refinement Agent 詳細結構

```mermaid
flowchart TB
    refine["⚡ refinement_agent<br/>(Parallel)"]
    
    subgraph Path1["Refinement Path 1"]
        arl1["🔄 ablation_and_refine_loop_agent_1"]
        
        subgraph AblationRefine1["ablation_and_refine_agent_1 (Sequential)"]
            adl1["🔄 ablation_and_debug_loop_agent_1"]
            
            subgraph AblationSeq1["ablation_sequential_agent_1"]
                abl1["🔷 ablation_agent_1"]
                dlc1["📋 data_leakage_checker_agent"]
            end
            
            dil1["🔄 debug_inner_loop_agent"]
            
            as1["🔷 ablation_summary_agent_1"]
            ipl1["🔄 init_plan_loop_agent_1"]
            ip1["🔷 init_plan_agent_1"]
            ipi1["🔄 init_plan_implement_agent"]
            
            ril1["🔄 refine_inner_loop_agent_1"]
            prai1["📋 plan_refine_and_implement_agent_1"]
            pr1["🔷 plan_refine_agent_1"]
            pi1["🔄 plan_implement_agent"]
        end
    end
    
    subgraph Path2["Refinement Path 2"]
        arl2["🔄 ablation_and_refine_loop_agent_2"]
    end
    
    refine --> Path1
    refine --> Path2
    
    arl1 --> AblationRefine1
    AblationRefine1 --> adl1
    adl1 --> AblationSeq1
    adl1 --> dil1
    AblationRefine1 --> as1
    AblationRefine1 --> ipl1
    ipl1 --> ip1
    AblationRefine1 --> ipi1
    AblationRefine1 --> ril1
    ril1 --> prai1
    prai1 --> pr1
    prai1 --> pi1
```

### 3.3 Ensemble Agent 詳細結構

```mermaid
flowchart TB
    ensemble["📋 ensemble_agent<br/>(Sequential)"]
    
    subgraph InitPlan["Initial Planning"]
        iep["🔷 init_ensemble_plan_agent"]
    end
    
    subgraph InitImpl["Initial Implementation"]
        iepi["🔄 init_ensemble_plan_implement_agent"]
        iepi_inner["📋 ensemble_plan_implement_initial_sequential_agent"]
        iepi_agent["🔷 ensemble_plan_implement_initial_agent"]
    end
    
    subgraph RefineLoop["🔄 ensemble_plan_refine_and_implement_loop_agent"]
        eprai["📋 ensemble_plan_refine_and_implement_agent"]
        epr["🔷 ensemble_plan_refine_agent"]
        epi["🔄 ensemble_plan_implement_agent"]
    end
    
    ensemble --> iep
    ensemble --> InitImpl
    ensemble --> RefineLoop
    
    InitImpl --> iepi
    iepi --> iepi_inner
    iepi_inner --> iepi_agent
    
    eprai --> epr
    eprai --> epi
```

### 3.4 Submission Agent 詳細結構

```mermaid
flowchart TB
    subgraph Submission["📋 submission_agent (Loop)"]
        sub_seq["📋 submission_and_debug_sequential_agent"]
        sub_loop["🔄 submission_loop_agent"]
        sub_seq_inner["📋 submission_sequential_agent"]
        sub_agent["🔷 submission_agent"]
        dlc["📋 data_leakage_checker"]
        debug_inner["🔄 debug_inner_loop_agent"]
    end
    
    sub_seq --> sub_loop
    sub_seq --> debug_inner
    sub_loop --> sub_seq_inner
    sub_seq_inner --> sub_agent
    sub_seq_inner --> dlc
```

---

## 4. Debug Agent 模式（可重用組件）

`debug_util.py` 提供了可重用的 Debug Agent 結構：

```mermaid
flowchart TB
    subgraph RunDebugPattern["🔄 get_run_and_debug_agent 產生的結構"]
        rad_loop["🔄 {prefix}_and_debug_loop_agent_{suffix}"]
        
        subgraph RadSeq["📋 {prefix}_and_debug_sequential_agent_{suffix}"]
            run_loop["🔄 {prefix}_loop_agent_{suffix}"]
            
            subgraph RunSeq["📋 {prefix}_sequential_agent_{suffix}"]
                run_agent["🔷 {prefix}_agent_{suffix}"]
                dlc["📋 data_leakage_checker<br/>(optional)"]
            end
            
            subgraph DebugInner["🔄 debug_inner_loop_agent"]
                bug_sum["🔷 bug_summary_agent"]
                debug_loop["🔄 debug_loop_agent"]
                debug_agent["🔷 debug_agent"]
            end
        end
    end
    
    rad_loop --> RadSeq
    RadSeq --> run_loop
    RadSeq --> DebugInner
    run_loop --> RunSeq
    RunSeq --> run_agent
    RunSeq -.-> dlc
    DebugInner --> bug_sum
    DebugInner --> debug_loop
    debug_loop --> debug_agent
```

---

## 5. 時序圖 (Sequence Diagram)

### 5.1 完整執行流程

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Root as mle_frontdoor_agent
    participant Pipeline as mle_pipeline_agent
    participant Init as initialization_agent
    participant TaskSum as task_summarization_agent
    participant InitParallel as init_parallel_agent
    participant Sol1 as init_solution_gen_agent_1
    participant Sol2 as init_solution_gen_agent_2
    participant Refine as refinement_agent
    participant Ablation1 as ablation_and_refine_loop_agent_1
    participant Ensemble as ensemble_agent
    participant Submit as submission_agent
    
    User->>Root: 提交 MLE 任務
    Root->>Pipeline: 委派給 Pipeline
    
    rect rgb(255, 243, 224)
        Note over Pipeline,Sol2: Phase 1: Initialization
        Pipeline->>Init: 開始初始化
        Init->>TaskSum: 1. 任務摘要
        TaskSum-->>Init: 返回 task_summary
        
        Init->>InitParallel: 2. 平行生成解決方案
        par 並行執行
            InitParallel->>Sol1: 生成解決方案 1
            Note over Sol1: model_retriever → model_eval<br/>→ rank → merge → select
            Sol1-->>InitParallel: 解決方案 1 完成
        and
            InitParallel->>Sol2: 生成解決方案 2
            Sol2-->>InitParallel: 解決方案 2 完成
        end
        InitParallel-->>Init: 所有解決方案完成
        Init-->>Pipeline: 初始化完成
    end
    
    rect rgb(243, 229, 245)
        Note over Pipeline,Ablation1: Phase 2: Refinement
        Pipeline->>Refine: 開始優化
        par 並行優化
            Refine->>Ablation1: 優化解決方案 1
            loop 外循環 (outer_loop_round 次)
                Note over Ablation1: ablation → summary<br/>→ plan → implement → refine
            end
            Ablation1-->>Refine: 優化完成
        and
            Note over Refine: 同時優化解決方案 2...N
        end
        Refine-->>Pipeline: 優化完成
    end
    
    rect rgb(232, 245, 233)
        Note over Pipeline,Ensemble: Phase 3: Ensemble
        Pipeline->>Ensemble: 開始集成
        Ensemble->>Ensemble: 1. init_ensemble_plan
        Ensemble->>Ensemble: 2. init_ensemble_plan_implement
        loop ensemble_loop_round 次
            Ensemble->>Ensemble: 3. refine_and_implement
        end
        Ensemble-->>Pipeline: 集成完成
    end
    
    rect rgb(252, 228, 236)
        Note over Pipeline,Submit: Phase 4: Submission
        Pipeline->>Submit: 生成提交文件
        Submit->>Submit: 選擇最佳方案
        Submit->>Submit: 添加測試代碼
        Submit-->>Pipeline: 提交文件完成
    end
    
    Pipeline-->>Root: Pipeline 完成
    Root-->>User: 返回結果
```

### 5.2 Debug Agent 執行時序

```mermaid
sequenceDiagram
    autonumber
    participant Caller as 調用方
    participant RadLoop as run_and_debug_loop_agent
    participant RadSeq as run_and_debug_sequential_agent
    participant RunLoop as run_loop_agent
    participant RunSeq as run_sequential_agent
    participant RunAgent as run_agent (LLM)
    participant DLC as data_leakage_checker
    participant DebugInner as debug_inner_loop_agent
    participant BugSum as bug_summary_agent
    participant DebugLoop as debug_loop_agent
    participant Debug as debug_agent
    
    Caller->>RadLoop: 執行任務
    
    loop max_rollback_round 次
        RadLoop->>RadSeq: 執行並調試
        
        loop max_retry 次
            RadSeq->>RunLoop: 執行代碼生成
            RunLoop->>RunSeq: 生成代碼
            RunSeq->>RunAgent: LLM 生成代碼
            RunAgent-->>RunSeq: 返回代碼
            
            opt 如果啟用 data_leakage_checker
                RunSeq->>DLC: 檢查數據洩漏
                DLC-->>RunSeq: 檢查結果
            end
            RunSeq-->>RunLoop: 代碼評估結果
            
            alt 執行成功
                RunLoop-->>RadSeq: 成功
            else 執行失敗
                Note over RunLoop: 繼續重試
            end
        end
        
        RadSeq->>DebugInner: 開始調試
        
        loop max_debug_round 次
            DebugInner->>BugSum: 總結 Bug
            BugSum-->>DebugInner: bug_summary
            
            DebugInner->>DebugLoop: 調試循環
            loop max_debug_round 次
                DebugLoop->>Debug: LLM 修復代碼
                Debug-->>DebugLoop: 修復後代碼
                
                alt 執行成功
                    DebugLoop-->>DebugInner: 調試成功
                else 執行失敗
                    Note over DebugLoop: 繼續調試
                end
            end
        end
        
        DebugInner-->>RadSeq: 調試完成
        RadSeq->>RadSeq: check_rollback()
        
        alt 需要回滾
            Note over RadSeq: 清除執行結果，重新開始
        else 不需要回滾
            RadSeq-->>RadLoop: 完成
        end
    end
    
    RadLoop-->>Caller: 任務完成
```

### 5.3 Ablation & Refinement 時序

```mermaid
sequenceDiagram
    autonumber
    participant Outer as ablation_and_refine_loop_agent
    participant AblationRefine as ablation_and_refine_agent
    participant AblationDebug as ablation_and_debug_loop_agent
    participant AblationSeq as ablation_sequential_agent
    participant Ablation as ablation_agent
    participant AblationSum as ablation_summary_agent
    participant InitPlanLoop as init_plan_loop_agent
    participant InitPlan as init_plan_agent
    participant InitPlanImpl as init_plan_implement_agent
    participant RefineInner as refine_inner_loop_agent
    participant PlanRefineImpl as plan_refine_and_implement_agent
    participant PlanRefine as plan_refine_agent
    participant PlanImpl as plan_implement_agent
    
    Note over Outer: init_outer_loop_states()
    
    loop outer_loop_round 次
        Outer->>AblationRefine: 開始消融和優化
        
        Note right of AblationRefine: Step 1: Ablation Study
        AblationRefine->>AblationDebug: 執行消融研究
        
        loop max_rollback_round 次
            AblationDebug->>AblationSeq: 生成消融代碼
            AblationSeq->>Ablation: LLM 生成消融代碼
            Ablation-->>AblationSeq: ablation_code
            AblationSeq-->>AblationDebug: 執行結果
            
            Note over AblationDebug: Debug if needed
        end
        
        Note right of AblationRefine: Step 2: Summarize Ablation
        AblationRefine->>AblationSum: 總結消融結果
        AblationSum-->>AblationRefine: ablation_summary
        
        Note right of AblationRefine: Step 3: Initial Plan
        AblationRefine->>InitPlanLoop: 生成初始計劃
        
        loop max_retry 次
            InitPlanLoop->>InitPlan: 提取代碼塊和計劃
            InitPlan-->>InitPlanLoop: code_block, plan
            
            alt code_block 有效
                InitPlanLoop-->>AblationRefine: 計劃完成
            else code_block 無效
                Note over InitPlanLoop: 重試
            end
        end
        
        Note right of AblationRefine: Step 4: Implement Initial Plan
        AblationRefine->>InitPlanImpl: 實現初始計劃
        InitPlanImpl-->>AblationRefine: 實現完成
        
        Note right of AblationRefine: Step 5: Refine Loop
        Note over RefineInner: init_inner_loop_states()
        
        loop inner_loop_round 次
            AblationRefine->>RefineInner: 優化循環
            RefineInner->>PlanRefineImpl: 優化並實現
            
            PlanRefineImpl->>PlanRefine: 優化計劃
            PlanRefine-->>PlanRefineImpl: refined_plan
            
            PlanRefineImpl->>PlanImpl: 實現計劃
            PlanImpl-->>PlanRefineImpl: 實現結果
            
            Note over PlanRefineImpl: update_inner_loop_states()
            PlanRefineImpl-->>RefineInner: 完成一輪
        end
        
        Note over AblationRefine: update_outer_loop_states()
        AblationRefine-->>Outer: 完成一輪外循環
    end
```

---

## 6. Callback 函數總覽

| Callback 類型 | 函數名稱 | 所在文件 | 用途 |
|--------------|---------|---------|------|
| `before_agent_callback` | `prepare_task` | initialization/agent.py | 準備任務配置 |
| `before_agent_callback` | `create_workspace` | initialization/agent.py | 創建工作目錄 |
| `before_agent_callback` | `init_outer_loop_states` | refinement/agent.py | 初始化外循環狀態 |
| `before_agent_callback` | `init_inner_loop_states` | refinement/agent.py | 初始化內循環狀態 |
| `before_agent_callback` | `init_ensemble_loop_states` | ensemble/agent.py | 初始化集成循環狀態 |
| `after_agent_callback` | `save_state` | agent.py | 保存最終狀態 |
| `after_agent_callback` | `update_outer_loop_states` | refinement/agent.py | 更新外循環狀態 |
| `after_agent_callback` | `update_inner_loop_states` | refinement/agent.py | 更新內循環狀態 |
| `after_agent_callback` | `update_ensemble_loop_states` | ensemble/agent.py | 更新集成循環狀態 |
| `after_agent_callback` | `rank_candidate_solutions` | initialization/agent.py | 對候選方案排序 |
| `after_agent_callback` | `select_best_solution` | initialization/agent.py | 選擇最佳方案 |
| `after_agent_callback` | `update_merger_states` | initialization/agent.py | 更新合併狀態 |
| `before_model_callback` | `check_model_finish` | initialization/agent.py | 檢查模型檢索是否完成 |
| `before_model_callback` | `check_model_eval_finish` | initialization/agent.py | 檢查模型評估是否完成 |
| `before_model_callback` | `check_merger_finish` | initialization/agent.py | 檢查合併是否完成 |
| `before_model_callback` | `skip_data_use_check` | initialization/agent.py | 跳過數據使用檢查 |
| `before_model_callback` | `check_ablation_finish` | refinement/agent.py | 檢查消融研究是否完成 |
| `before_model_callback` | `check_init_plan_finish` | refinement/agent.py | 檢查初始計劃是否完成 |
| `before_model_callback` | `check_plan_implement_finish` | refinement/agent.py | 檢查計劃實現是否完成 |
| `before_model_callback` | `check_ensemble_plan_implement_finish` | ensemble/agent.py | 檢查集成計劃實現是否完成 |
| `before_model_callback` | `check_submission_finish` | submission/agent.py | 檢查提交是否完成 |
| `after_model_callback` | `get_task_summary` | initialization/agent.py | 獲取任務摘要 |
| `after_model_callback` | `get_model_candidates` | initialization/agent.py | 獲取模型候選 |
| `after_model_callback` | `get_ablation_summary` | refinement/agent.py | 獲取消融摘要 |
| `after_model_callback` | `get_plan_and_code_block` | refinement/agent.py | 獲取計劃和代碼塊 |
| `after_model_callback` | `get_refined_plan` | refinement/agent.py | 獲取優化後的計劃 |
| `after_model_callback` | `get_init_ensemble_plan` | ensemble/agent.py | 獲取初始集成計劃 |
| `after_model_callback` | `get_refined_ensemble_plan` | ensemble/agent.py | 獲取優化後的集成計劃 |
| `after_model_callback` | `get_code_from_response` | debug_util.py | 從響應中提取代碼 |
| `after_model_callback` | `get_bug_summary` | debug_util.py | 獲取 Bug 摘要 |

---

## 7. 配置參數

來自 `config.py` 的關鍵配置：

| 參數 | 用途 |
|-----|------|
| `num_solutions` | 並行生成的解決方案數量 |
| `num_model_candidates` | 每個解決方案的模型候選數量 |
| `outer_loop_round` | 外循環（消融+優化）輪數 |
| `inner_loop_round` | 內循環（計劃優化）輪數 |
| `ensemble_loop_round` | 集成優化輪數 |
| `max_retry` | 最大重試次數 |
| `max_debug_round` | 最大調試輪數 |
| `max_rollback_round` | 最大回滾輪數 |
| `use_data_leakage_checker` | 是否啟用數據洩漏檢查 |
| `use_data_usage_checker` | 是否啟用數據使用檢查 |

---

## 8. 文件結構

```
machine_learning_engineering/
├── agent.py                              # 根 Agent 定義
├── prompt.py                             # 前門 Agent 提示詞
├── sub_agents/
│   ├── initialization/
│   │   ├── agent.py                      # 初始化 Agent
│   │   └── prompt.py                     # 初始化提示詞
│   ├── refinement/
│   │   ├── agent.py                      # 優化 Agent
│   │   └── prompt.py                     # 優化提示詞
│   ├── ensemble/
│   │   ├── agent.py                      # 集成 Agent
│   │   └── prompt.py                     # 集成提示詞
│   └── submission/
│       ├── agent.py                      # 提交 Agent
│       └── prompt.py                     # 提交提示詞
└── shared_libraries/
    ├── config.py                         # 配置
    ├── debug_util.py                     # Debug Agent 工具
    ├── check_leakage_util.py             # 數據洩漏檢查工具
    ├── code_util.py                      # 代碼工具
    ├── common_util.py                    # 通用工具
    ├── debug_prompt.py                   # Debug 提示詞
    └── data_leakage_prompt.py            # 數據洩漏提示詞
```
