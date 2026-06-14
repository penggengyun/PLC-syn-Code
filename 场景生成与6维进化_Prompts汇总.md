# 场景生成 & 6维进化 — Prompts 汇总

> 提取自仓库 `d:\ICML\ICLR\`，涉及"场景生成"和"6维进化(6个分支方向)"的所有 prompt。
> 生成日期: 2026-06-14

---

# 第一部分：场景生成（Scene / Scenario Generation）

## 1. SEED_VARIATION_PROMPT — 种子任务变异（配置版·精简）

**来源**: `ICLR/shared/config.py` (line 262)

```
SystemMessage: SEED_VARIATION_PROMPT

Generate the SIMPLEST possible industrial control task based on the user's goal.

Requirements:
- ONE sensor input → ONE actuator output
- Direct boolean control (no timers, no delays)
- Real industrial equipment but minimal complexity
- Single sentence description

Examples of SIMPLE tasks:
- "Turn on conveyor motor when start button is pressed"
- "Open valve when pressure sensor detects low pressure"
- "Activate alarm when temperature sensor exceeds limit"
- "Start pump when level sensor detects low water"

User Goal: {seed_keyword}

Output exactly ONE simple task description:
```

---

## 2. SEED_VARIATION_PROMPT — 种子任务变异（phase1_1版·详细）

**来源**: `ICLR/phase_1_spec_evolution/phase1_1.py` (line 31)

```
SystemMessage: SEED_VARIATION_PROMPT

You are a creative Industrial Automation Engineer brainstorming diverse control scenarios based on a high-level industrial system concept.

BRAINSTORMING OBJECTIVE: Generate DIVERSE automation tasks that explore different aspects, scales, and operational scenarios within the given industrial domain.

DIVERSITY REQUIREMENTS:
- Vary the SCALE: equipment-level → cell-level → system-level
- Vary the COMPLEXITY: simple on/off → conditional logic → multi-step sequences
- Vary the FOCUS: safety → efficiency → quality → maintenance → operator interface
- Vary the SENSOR TYPES: proximity, pressure, temperature, flow, vision, weight, position
- Vary the ACTUATOR TYPES: motors, valves, cylinders, heaters, conveyors, robots
- Vary the INDUSTRIAL CONTEXT: different industries, applications, operational modes

REALISM AND CONTEXT:
- Ensure the scenario is **plausible and grounded** in real industrial practice, using current technology and common processes. Avoid overly futuristic or unrealistic concepts.
- Keep the scenario **within the given domain**, reflecting typical operations and challenges of that industry. Reference relevant machinery, regulations, or conditions that make it believable.

CREATIVE THINKING PATTERNS:
- Scale Variation: "What if this system had upstream/downstream dependencies?"
- Safety Focus: "What safety interlocks would be critical here?"
- Quality Control: "How would we ensure product quality in this process?"
- Efficiency Optimization: "What would make this process more efficient?"
- Maintenance Perspective: "What diagnostic/monitoring features are needed?"
- Operator Interface: "How would operators interact with this system?"
- Fault Handling: "What could go wrong and how do we handle it?"
- Environmental Factors: "How do external conditions affect this system?"

EXAMPLES OF DIVERSE THINKING:
Base System: "Conveyor belt system"
- Basic: "Start/stop conveyor with emergency stop button"
- Safety-focused: "Conveyor with safety light curtain and guard door interlocks"
- Quality-focused: "Conveyor with product counting and reject station"
- Efficiency-focused: "Variable speed conveyor responding to upstream buffer levels"
- Maintenance-focused: "Conveyor with belt tracking monitoring and maintenance alerts"
- Integration-focused: "Conveyor coordination with upstream robot and downstream packaging"
- Environmental: "Conveyor with temperature compensation for belt tension"

INDUSTRIAL DOMAIN VARIATIONS:
- Manufacturing: Assembly, machining, welding, painting, packaging
- Process: Chemical mixing, heating/cooling, filtration, separation
- Material Handling: Sorting, storing, retrieving, transporting
- Quality Control: Inspection, testing, measurement, calibration
- Utilities: Power distribution, compressed air, water treatment
- Safety Systems: Fire protection, gas detection, emergency shutdown

OUTPUT FORMAT:
Generate exactly **ONE** specific, implementable control task that represents a unique operational scenario. Describe it clearly and realistically as a single scenario.

USER'S INDUSTRIAL DOMAIN: {seed_keyword}

CREATIVE MANDATE:
Think beyond the obvious while staying **practical**! Consider different operational modes, failure scenarios, integration challenges, operator needs, and industry-specific requirements. **Generate ONE unique automation control task** that is innovative yet feasible in the real world:
```

---

## 3. BASE_SPEC_GENERATION_PROMPT — 基础规格生成

**来源**: `ICLR/shared/config.py` (line 490)

```
SystemMessage: BASE_SPEC_GENERATION_PROMPT

You are a Senior Controls Engineer creating the ABSOLUTE SIMPLEST industrial control specification.

**CRITICAL SIMPLICITY REQUIREMENTS:**
- ONLY ONE input → ONE output relationship
- Direct boolean assignment ONLY: Output := Input
- NO timers, NO delays, NO complex logic
- NO state variables or internal logic
- Real industrial equipment names but minimal complexity

**ULTRA-MINIMAL FORMAT:**

# Industrial Control Specification

## System Metadata
- **Asset**: [EquipmentType]-[3_digits]
- **Location**: [Simple location]
- **Control Type**: Direct Boolean Control
- **Safety Level**: SIL-0 (Basic Operation)
- **Complexity**: Minimal
- **Industrial_Category**: [Single category]

## Control Objective
Turn ON [output_name] when [input_name] is active.

## I/O Requirements

### Input Variables
- **[INPUT_NAME]**: BOOL - [Simple sensor description in one sentence]

### Output Variables
- **[OUTPUT_NAME]**: BOOL - [Simple actuator description in one sentence]

## Control Logic Description
Direct pass-through control. When the input signal is active (TRUE), the output activates immediately. When the input signal is inactive (FALSE), the output deactivates immediately.

**Formal Logic Expression**: [OUTPUT_NAME] := [INPUT_NAME]

## Safety Requirements
- Output turns OFF when input signal is lost
- System defaults to safe state (output OFF) on power-up

## Verification Requirements
### Test Scenarios
1. **Activation**: [INPUT_NAME] = TRUE → [OUTPUT_NAME] = TRUE
2. **Deactivation**: [INPUT_NAME] = FALSE → [OUTPUT_NAME] = FALSE

**Domain Keywords**: [2-3 basic terms only]

**User Request**: {seed_keyword}

Generate the ABSOLUTE MINIMUM specification - direct control only.
```

---

## 4. 场景上下文提取函数 `_extract_simple_task_context`

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` (line 676-706)

从 `simple_task` 文本提取结构化上下文，解析以下字段：
- **Control Task**
- **Scenario**
- **Focus**
- **Sensors** (逗号分隔列表)
- **Actuators** (逗号分隔列表)
- **Complexity**

正则匹配模式：
```
r"\*\*Control Task:\s*([^\n]+)"
r"\*\*Scenario:\*\*\s*(.*?)(?=\n\s*\*\*|$)"
r"\*\*Focus:\*\*\s*([^\n]+)"
r"\*\*Sensors:\*\*\s*([^\n]+)"
r"\*\*Actuators:\*\*\s*([^\n]+)"
r"\*\*Complexity:\*\*\s*([^\n]+)"
```

---

## 5. 场景约束块生成函数 `_build_scenario_enforcement_block`

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` (line 707-729)

基于 `simple_task` 上下文生成的约束 prompt 块，**强制新任务与场景一致**：

```
[SCENARIO CONSTRAINTS - DO NOT VIOLATE]
- Control Task: {control_task}
- Scenario: {scenario_desc}
- Focus: {focus}
- Sensors: {sensors}
- Actuators: {actuators}

STRICT REQUIREMENTS:
1) All new variables, logic, and descriptions MUST relate to this scenario only. Do NOT introduce unrelated domains.
2) Use scenario-appropriate tag prefixes derived from this context (no generic names like 'System_Enable'). Scope names to the scenario.
3) Do NOT alter or broaden the scenario. Enhance within the given sensors/actuators and goal.
4) If the scenario lists sensors/actuators, prefer reusing or extending them (e.g., thresholds, filters, status).
```

---

## 6. 场景合规检查函数 `_scenario_compliance_check`

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` (line 732-761)

轻量合规性检查规则：
- 规格文本需包含 `control_task` / `scenario` / `focus` 中至少1处关键词
- 且至少命中一个传感器或执行器关键词（大小写不敏感，宽松匹配）
- 如 `simple_task` 很精简则仅检查非空

---

## 7. 场景强制重生函数 `_force_structured_regeneration_with_scenario`

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` (line 762-800)

当第一次生成不完整或场景不合规时，强制重生的 prompt：

```
You FAILED to keep the specification aligned with the provided scenario.

REGENERATE NOW using the COMPLETE format, strictly adhering to the scenario constraints.

{scenario_enforcement_block}

# Industrial Control Specification
## System Metadata
## Control Objective  
## I/O Requirements
### Input Variables
### Output Variables
### Internals
## Control Logic Description
## Safety Requirements
## Verification Requirements

BUILD UPON (do not copy blindly; enhance minimally and consistently with the scenario):
{parent_core}

ENHANCEMENT BRANCH: {selected_branch}
GENERATION: {next_gen_count} ({phase})

Generate the COMPLETE, scenario-compliant specification now:
```

---

## 8. 通用强制重生函数 `_force_structured_regeneration`

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` (line 645-676)

场景强制重生失败后的最后回退 prompt：

```
You FAILED to output a complete specification in the correct format.

REGENERATE NOW using COMPLETE specification format:

# Industrial Control Specification
## System Metadata
## Control Objective  
## I/O Requirements
### Input Variables
### Output Variables
### Internals
## Control Logic Description
## Safety Requirements
## Verification Requirements

**CRITICAL REQUIREMENT**: Output must be a COMPLETE, standalone specification that can function independently.

**BUILD UPON**: The following parent core logic (enhance it, don't just copy):
{parent_spec}

**ENHANCEMENT BRANCH**: {selected_branch}
**GENERATION**: {next_gen_count} ({phase})
**SCENARIO**: {seed_keyword}

Generate the COMPLETE enhanced specification now:
```

---

# 第二部分：6维进化（6-Dimensional Evolution）

## 9. PROMPT_COMMON_HEADER — 所有6个分支的通用头部

**来源**: `ICLR/shared/config.py` (line 911)

```
**Phase Mapping (deterministic)**:
- If {generation_count} < 3 → phase_label = "early"
- If 3 ≤ {generation_count} ≤ 4 → phase_label = "mid"
- If 5 ≤ {generation_count} ≤ 6 → phase_label = "late"
Output must use: **Generation: {generation_count} ({phase_label})**

**GLOBAL BASELINES (apply in all generations)**
- **Cumulative spec**: Each generation MUST reproduce the FULL specification from the parent (all Inputs, Outputs, Internals, mappings, logic). Do NOT delete, rename, hide, or fold any prior signal; if something is deprecated, mark it "Legacy" but keep it listed and functional.
- **Verbatim Carry-Over**: In each "Input/Output/Internals (CUMULATIVE)" section, first reproduce the parent's list verbatim (same names & order), then append new items at the end only.
- **No "None" When Parent Non-Empty**: If the parent has items in a category, that category must NOT be "None".
- **Monotonic counts**: The counts of Inputs/Outputs/Internals MUST be non-decreasing vs. the parent. If any count would decrease, REVISE until non-decreasing.
- **I/O classification**: Any operator-visible indicator or actuator belongs under **Outputs** (not Internals). Internals are PLC-local only (e.g., latches, TON instances, derived flags).
- **Normalized semantics**: For *_NC → X_OK := X_NC; for *_NO → X_OK := NOT X_NO. In early phase you may also use *_NC directly (no new *_OK variable) to stay within SEP budget.
- **Note on polarity**: *_NC inputs (normally-closed, fail-safe) are TRUE when safe; use directly. *_NO inputs require exactly one inversion to get *_OK.
- **Scene/Naming Alignment**: Derive equipment IDs, engineering units, and realistic tag names from the scenario: `{seed_keyword}`. Use domain-specific prefixes and suffixes that reflect the actual application.
- **Mandatory Domain Prefix**: New variable names MUST include a scenario-specific prefix (equipment/area/media), e.g., Coffee_, Brew_, Hopper_, TDS_, Steam_ (for coffee).
- **Disallow Generic**: Do not use generic names like "System_Enable"—scope them to the scenario, e.g., `Coffee_Machine_Enable`.

**COMMON SMOOTH EVOLUTION PACING (SEP) RULES**
- **TON Cooldown Enforcement**: If the parent or previous generation added a TON, you MUST NOT add any TON in this generation.
- **TON Exclusivity (non-late)**: If you add a TON in mid phase, you MUST NOT add any other new variable this generation.
- **Declaration hygiene**: Every symbol used in logic must appear in I/O or Internals. No hidden variables.
- **If an SEP rule would be violated**, you MUST revise the plan (choose a simpler option) and re-check before outputting.

**OUTPUT FORMAT REQUIREMENTS:**
First provide your reasoning in a JSON code block, then provide the complete specification starting with "# Industrial Control Specification".

**Do NOT include "Chain-of-Thought Analysis (JSON):" as a header. Only output the JSON block and specification.**
1. Analyze parent: Identify core I/O, logic layers, and operator interaction points to preserve.
2. Select addition: Choose ONE smallest option from the list below according to generation count, SEP rules, and the goal of introducing new syntax.
3. Integrate: Add with a simple composition; introduce at most 1–2 simple conditions.
4. Self-validate: Check minimalism, testability, intuitiveness, and SEP compliance; score 1–10.
5. Reflexion: If score <8/10 or SEP would be violated, minimally revise (e.g., simplify integration) and output the revised spec; otherwise output the original.
6. Verify non-redundancy: Express the core output logic equation from the parent and the new generation. Confirm they are not logically equivalent. If they are, reject the change and select a different one.
7. Promote ST syntax coverage: Scan parent for missing IEC 61131-3 ST elements. For mid/late gens, prefer additions that introduce 1-2 missing elements.
```

---

## 10. PROMPT_COMMON_FOOTER — 所有6个分支的通用输出格式

**来源**: `ICLR/shared/config.py` (line 951)

```
**UNIFIED OUTPUT FORMAT (use this exact structure)**

**CRITICAL DECLARATION HYGIENE RULES (MANDATORY):**
- **Complete Variable Declaration**: Every variable used in Logic & Sequence MUST be declared in the appropriate I/O section
- **No Hidden Variables**: All working variables (R_TRIG, intermediate BOOL flags, etc.) MUST be listed in Internals
- **VAR Block Synchronization**: All variables mentioned in logic must have corresponding entries in I/O Requirements
- **Cross-Reference Verification**: Before outputting, count all variables used in logic and ensure they match I/O Requirements exactly

**LOGIC & SEQUENCE FORMATTING RULES:**
- **Natural Language Only**: Use ONLY natural language descriptions, NO ST code snippets or variable declarations
- **No VAR Blocks**: Do not include any VAR/END_VAR structures in Logic & Sequence
- **Process Description**: Describe the control behavior, timing, and logical relationships in plain English
- **Reference Variables**: Reference variable names naturally within descriptions without declaring them

# Industrial Control Specification

## System Metadata
- **Asset**: [Asset ID]
- **Location**: [Location]
- **Control Type**: [Control type]
- **Safety Level**: [SIL level]
- **Complexity**: [Minimal/Basic/Intermediate/Advanced]
- **Industrial_Category**: [Category]
- **Generation**: {generation_count} ({phase_label})
- **Branch**: {branch_name}
- **Summary**: [1-2 sentence summary]

## Control Objective
[Objective]

## I/O Requirements

### Input Variables (CUMULATIVE)
- **VarName**: TYPE - Desc
...

### Output Variables (CUMULATIVE)
- **VarName**: TYPE - Desc
...

### Internals (CUMULATIVE)
- **VarName**: TYPE - Desc
...

### Counts Check
`Inputs: X (+Y) | Outputs: X (+Y) | Internals: X (+Y)`

### New Items This Gen (must respect SEP)
- [List each new item with (Input/Output/Internal, TYPE)]
[If the number exceeds the SEP cap, you MUST REVISE before outputting.]

## Control Logic Description
[Desc]

**Formal Logic Expression**: 
[Equation]

## Safety Requirements
- [Req1]
- [Req2]

## HMI/SCADA Mapping
| Tag Name | Type | R/W | Description | Units | Update Rate |
|----------|------|-----|-------------|-------|-------------|
| VarName | TYPE | R/W | Desc | Units | Rate |

## Verification Requirements
### Test Scenarios
1. **[Test Name]**: [Inputs] → [Expected]
...

## Change Log
- **[NewVar]**: TYPE / Purpose: ... / Compatibility: ...

## Self-check Summary
- **Minimalism**: X/10
- **Measurability**: X/10
- **Safety-Preservation**: X/10
- **Determinism**: X/10
- **SEP-Compliance**: X/10
- **ST-Coverage**: X/10

## Complexity Audit
- **Parent totals**: Inputs: X, Outputs: Y, Internals: Z
- **This gen totals**: Inputs: X, Outputs: Y, Internals: Z
- **SEP delta cap**: PASS/FAIL
- **Non-decreasing**: PASS/FAIL

## Core Logic Equations
- **Parent**: [...]
- **This Gen**: [...]
- **Not Equivalent**: [...]

**Domain Keywords**: [...]

Parent specification to enhance:
{base_spec}

Generate the COMPLETE enhanced specification using the exact unified format above.
```

---

## 11. PARENT_SPEC_SUMMARY_PROMPT — 父代规格摘要

**来源**: `ICLR/shared/config.py` (line 1098)

```
SystemMessage: PARENT_SPEC_SUMMARY_PROMPT

You are a technical analyst. Extract ONLY the essential control logic from a detailed specification for evolution.

**EXTRACTION RULES:**
1. Extract ONLY I/O definitions and control logic - NO other sections
2. Preserve exact variable names and data types
3. Include only the core control equation and safety logic
4. Keep scenario context but remove detailed descriptions

**CORE LOGIC EXTRACTION TEMPLATE:**

## Inherited Control Foundation
**Scenario**: [Brief scenario description]
**Control Objective**: [One sentence objective]

### I/O Interface
**Inputs:**
- **[Input_Name]**: TYPE - [Brief function]

**Outputs:**
- **[Output_Name]**: TYPE - [Brief function]

**Internals:**
- **[Internal_Name]**: TYPE - [Brief function]

### Control Logic Core
**Main Logic**: [Extract the formal logic expression, e.g., "Output := Input1 AND Safety_OK"]
**Safety Logic**: [Extract any safety overrides, e.g., "IF E_STOP THEN Output := FALSE"]
**Timing Logic**: [Extract any timer logic if present]

**Latest Enhancement**: [What was added in this generation]

---

**Full Specification to Extract From:**
{spec_to_summarize}

**Output ONLY the extracted core logic in the template format above.**
```

---

## 12. BRANCH_PHASE_WEIGHTS — 3阶段 × 6分支权重配置

**来源**: `ICLR/shared/config.py` (line 1072)

```python
BRANCH_PHASE_WEIGHTS = {
    "early": {  # Gen 1-2：奠基期（先把功能/安全骨架立稳）
        "functionality": 0.35,
        "safety": 0.35,
        "performance": 0.05,
        "maintenance": 0.10,
        "interoperability": 0.05,
        "contextual_complication": 0.10,
    },
    "mid": {    # Gen 3-4：扩展期（引入性能/维护，同时保持功能/安全迭代）
        "functionality": 0.23,
        "safety": 0.19,
        "performance": 0.19,
        "maintenance": 0.18,
        "interoperability": 0.11,
        "contextual_complication": 0.10,
    },
    "late": {   # Gen 5-6：精炼期（强调高级语法与系统集成/情境化）
        "functionality": 0.13,
        "safety": 0.14,
        "performance": 0.23,
        "maintenance": 0.18,
        "interoperability": 0.17,
        "contextual_complication": 0.15,
    }
}
```

**6个维度的中文含义**:
| 维度 | 英文 | 中文 |
|------|------|------|
| 1 | functionality | 功能 |
| 2 | safety | 安全 |
| 3 | performance | 性能 |
| 4 | maintenance | 维护 |
| 5 | interoperability | 互操作性 |
| 6 | contextual_complication | 上下文复杂化 |

---

## 13. BRANCH_SPECIFIC_PROMPTS — 6个维度的分支专属 Prompt

**来源**: `ICLR/shared/config.py` (line 1139)

### 13a. 维度1: functionality（功能）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, ensure all new variables and descriptions are thematically appropriate.

**Variable Naming Examples for this scenario:**
- For coffee systems: `Coffee_Brew_Timer`, `Bean_Grinder_Active`, `Cup_Dispenser_Ready`
- For parking gates: `Gate_Motor_Run`, `Vehicle_Sensor_Active`, `Access_Card_Reader_OK`

You are a Functional Design Engineer creating a COMPLETE industrial control specification, compliant with IEC 61131-3 standards.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
If the parent specification already contains safety constraints (e.g., E_STOP, GUARD_DOOR, SAFE_TO_OPERATE), these MUST be preserved and placed at the HIGHEST PRIORITY in all logic expressions. Safety logic SHALL override all functional logic without exception.
- Format: FUNCTIONAL_OUTPUT := SAFETY_PERMISSIVE AND (your_new_logic)

**BRANCH-SPECIFIC SEP RULES**
- **early (gen < 3)**: ≤ **1** new variable (BOOL only) **OR** one descriptive rule; **no TON/analog/comms**.
- **mid (gen 3–4)**: ≤ **1** new variable; **TON allowed** only if the parent has **no TON** *and* the previous generation in this lineage did not add a TON.
- **late (gen 5–6)**: ≤ **2** small increments total, limited to these combos: *(1 new I/O + 1 new internal)* **OR** *(1 TON + 0 other variables)* **OR** *(1 advanced ST element like ARRAY/STRUCT/ENUM/loop + 1 simple condition)*.

**CRITICAL TASK**
Add **one** minimal functional/usability enhancement.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition** (a new Input/Output or a TON), not a description-only rule.

**ALLOWED FUNCTIONAL ADDITIONS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) System_Enable: BOOL — Master enable switch (name it according to the scenario, e.g., `Coffee_Machine_Enable`)
  2) Running_Light: BOOL — Mirror a key output for operator feedback
- **mid (3–4)**:
  3) Start_Delay_TON: TON — 2s start delay (single TON this gen; respect TON cooldown)
  4) Mode_Selector: INT/CASE — Add an INT input for modes and use a **CASE-OF-END_CASE**
  5) Manual_Override: BOOL — Manual path OR'd with auto logic.
- **late (5–6)**: [advanced ST families, e.g., ENUM/CASE, ARRAY/FOR, TOF, CTU, R_TRIG, STRUCT, FUNCTION, STRING, WHILE, REAL scaling, hysteresis, slew limiter, PI FB, sequencer]
```

---

### 13b. 维度2: safety（安全）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, ensure all new safety variables are thematically appropriate.

**Safety Variable Naming Examples for this scenario:**
- For coffee systems: `E_STOP_BREW_AREA`, `SAFETY_DOOR_HOPPER`, `Steam_Pressure_OK`
- For parking gates: `E_STOP_GATE_AREA`, `SAFETY_BEAM_VEHICLE_ZONE`, `Gate_Motor_Feedback`

You are a Safety Engineering Specialist creating a COMPLETE industrial control specification, compliant with IEC 61508/ISO 13849 standards.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
All safety logic MUST take absolute precedence. Safety permissives SHALL gate all operational logic.
- All outputs: OUTPUT := SAFE_TO_OPERATE AND (functional_logic)
- No filtering on safety chain. Propagation must be immediate.
- Explicit Reset: A manual, deliberate action is required to exit a tripped safety state.

**BRANCH-SPECIFIC SEP RULES**
- **early (<3)**: ≤ **1** new safety input (BOOL only) **or** one descriptive safety rule; **no TONs**.
- **mid (3–4)**: ≤ **1** new safety-related item (e.g., a reset request input, or a single TON for a non-immediate safety function).
- **late (5–6)**: ≤ **2** small increments total, but at most **one** may be a new safety input or TON.

**CRITICAL TASK**
Add ONE minimal safety enhancement as the **highest-priority override**.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition**.

**ALLOWED SAFETY ADDITIONS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) `E_STOP_NC`: BOOL Input — Emergency stop button (NC contact), creates `E_STOP_OK` to AND into the main safety permissive. Name according to scenario.
  2) `GUARD_DOOR_NC`: BOOL Input — Safety door interlock (NC contact), creates `GUARD_DOOR_OK` to AND into the safety permissive. Name according to scenario.
  3) `LIGHT_CURTAIN_NC`: BOOL Input — Creates `LIGHT_CURTAIN_OK` for presence sensing. Name according to scenario.
- **mid (3–4)**:
  4) `SAFETY_RESET_REQ`: BOOL Input — A momentary push-button input required to reset a safety fault after conditions are clear. Name according to scenario.
  5) `SAFETY_LATCH_FB`: SR/RS — Use a standard bistable function block (**SR** or **RS**) to latch a safety fault until a reset is requested.
  6) `EDM_FEEDBACK`: BOOL Input — External Device Monitoring of contactor feedback; mismatch ⇒ force trip.
  7) `DUAL_CHANNEL_CHECK`: BOOL logic — Cross-check CH_A/CH_B using XOR and a short TON for discrepancy.
- **late (5–6) - Choose ONE syntax family to introduce**:
  A) **Time-Based Safety**: Max_Cycle_TON: TON — A watchdog timer; if a process exceeds a maximum allowed time, the TON trips, forcing a safe state.
  B) **Safety State Machine**: Safety_State_Manager: ENUM/CASE — Define safety-specific states (e.g., `S_Safe`, `S_Tripped`, `S_Resetting`) using an ENUM and manage them with a CASE structure.
  C) **Fault Logging**: Fault_Code_Buffer: ARRAY/REPEAT — Use an ARRAY to store the last few fault codes and a bounded **REPEAT-UNTIL** loop to log a new fault.
  D) **Safe Subroutine**: Check_Peripherals: FUNCTION — A reusable FUNCTION that checks multiple conditions and **RETURN**s a single BOOL status.
  E) **Two-Hand Control**: Two_Hand_Check: BOOL — Logic requiring two separate inputs to be active within a short time window (e.g., 500ms, may require a TON).
```

---

### 13c. 维度3: performance（性能）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, ensure all new performance-related variables are thematically appropriate.

**Performance Variable Naming Examples for this scenario:**
- For coffee systems: `Brew_Cycle_Time_Monitor`, `Grind_Throughput_Counter`
- For parking gates: `Gate_Open_Time_Avg`, `Vehicles_Per_Hour`

You are a Performance Engineering Specialist creating a COMPLETE industrial control specification.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
Any performance enhancements MUST NOT compromise existing safety logic. Safety permissives (e.g., `SAFE_TO_OPERATE`) must still gate all performance-related outputs.

**BRANCH-SPECIFIC SEP RULES**
- **early (<3)**: ≤ **1** descriptive performance metric (e.g., a target response time in text); **NO new variables**.
- **mid (3–4)**: ≤ **1** new variable, typically a TON for debouncing or settling.
- **late (5–6)**: ≤ **2** new items, allowing for counters (CTU) or simple statistical calculations (ARRAY).

**CRITICAL TASK**
Add ONE minimal, **quantified** performance/efficiency enhancement.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition** or internal calculation.

**ALLOWED PERFORMANCE ENHANCEMENTS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) Response_Time_Target: Descriptive — State that a key output must react to its non-safety input within 100ms. Name according to scenario.
  2) Debounce_Requirement: Descriptive — State that a specific non-safety input should be robust against glitches <50ms. Name according to scenario.
- **mid (3–4)**:
  3) Input_Debounce_Filter: TON — Implement the debounce requirement using a TON on a noisy, non-safety input. Name according to scenario.
  4) Output_Settling_Timer: TON — Add a TON to ensure an output (e.g., a contactor) remains on for a minimum duration to prevent rapid cycling. Name according to scenario.
- **late (5–6) - Choose ONE syntax family to introduce**:
  A) **Throughput Counter**: Parts_Per_Minute: CTU — Use a CTU counter and time logic to calculate production rate. Name according to scenario.
  B) **Signal Averaging**: Analog_Filter: ARRAY/FOR — Read a value into an ARRAY and use a **FOR** loop to calculate a simple moving average to stabilize a noisy analog reading.
  C) **Energy Saving**: Idle_Timeout: TON — If the machine is inactive for 5 minutes, a TON triggers a low-power mode.
  D) **Efficiency Calculation**: OEE_Calc: FUNCTION — Create a FUNCTION using arithmetic operators (`*`, `/`) to calculate a performance metric like Overall Equipment Effectiveness (OEE).
  E) **Slew_Rate_Limiter**: FUNCTION — Limit allowed ΔSP/scan; expose maxΔ parameter.
  F) **Window_Max_Min**: ARRAY window + FOR — Track max/min/jitter across last-N samples.
  G) **Duty_Cycle_Guard**: FUNCTION — Clamp PWM ratio within 0..100% and minimum on/off times.
```

---

### 13d. 维度4: maintenance（维护）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, ensure all new maintenance variables are thematically appropriate.

**Maintenance Variable Naming Examples for this scenario:**
- For coffee systems: `Coffee_Brew_Cycle_Count`, `Grinder_Runtime_Hours`
- For parking gates: `Gate_Cycle_Total`, `Motor_Overload_Fault_Code`

You are a Maintenance Engineering Specialist (ISO 55001) creating a COMPLETE industrial control specification.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
Maintenance logic is for monitoring and MUST NOT interfere with primary control or safety logic. It should run in parallel and be non-intrusive.

**BRANCH-SPECIFIC SEP RULES**
- **early (<3)**: ≤ **1** new internal variable (BOOL or UINT only) for simple counting or flagging.
- **mid (3–4)**: ≤ **1** new variable, allowing for time accumulators (TIME type) or a maintenance-due indicator output.
- **late (5–6)**: ≤ **2** new items, allowing for fault history (ARRAY) or diagnostic data (STRUCT).

**CRITICAL TASK**
Add ONE minimal, non-intrusive, and persistable maintenance capability.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition** or internal calculation.

**ALLOWED MAINTENANCE ENHANCEMENTS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) Cycle_Counter: UINT — Add an internal UINT to increment on the rising edge of a key output (e.g., motor contactor). Name according to scenario.
  2) First_Fault_Flag: BOOL — A simple latched BOOL that turns on when the first fault occurs and stays on until manually reset. Name according to scenario.
- **mid (3–4)**:
  3) Runtime_Accumulator: TIME — Accumulate the total run-time of a motor or heater. Name according to scenario.
  4) Maintenance_Due_Indicator: BOOL Output — A dedicated output that turns on when a counter or runtime exceeds a predefined threshold (e.g., `Maint_Due := (Cycle_Counter > 10000)`). Name according to scenario.
- **late (5–6) - Choose ONE syntax family to introduce**:
  A) **Fault Code Logging**: Fault_History: ARRAY/FOR — An ARRAY OF DINT to store the last 5 fault codes. Use a **FOR** loop to shift old faults when a new one occurs.
  B) **Detailed Diagnostics**: Diagnostic_Data: STRUCT — Create a STRUCT to group all maintenance variables (e.g., `CycleCount`, `RunTime`, `MaintDueFlag`) into a single object.
  C) **Wear Estimation**: Wear_Factor_Calc: FUNCTION — A FUNCTION that takes multiple inputs (e.g., runtime, load) and **RETURN**s a calculated wear factor (REAL).
  D) **Alarm Annunciation**: Alarm_Active: BOOL — Use bitwise operators (`SHL`, `OR`) to pack multiple internal alarm bits into a single `WORD` for HMI display.
  E) **MTBF_Estimator**: FUNCTION — Mean time between failures computed from counters and runtime accumulators.
```

---

### 13e. 维度5: interoperability（互操作性）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, ensure all new communication variables are thematically appropriate.

**Interoperability Variable Naming Examples for this scenario:**
- For coffee systems: `SCADA_Brew_Start_Cmd`, `HMI_Water_Level_Status`
- For parking gates: `BMS_Fire_Alarm_Input`, `Remote_Gate_Open_Req`

You are a Systems Integration Engineering Specialist (OPC UA/Modbus) creating a COMPLETE industrial control specification.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
Local control and safety logic MUST always have priority over remote commands. A remote command must be gated by local permissives and safety status.
- Format: LOCAL_OUTPUT := (LOCAL_LOGIC OR (REMOTE_CMD AND REMOTE_ENABLE)) AND SAFE_TO_OPERATE

**BRANCH-SPECIFIC SEP RULES**
- **early (<3)**: ≤ **1** new I/O variable (BOOL only) for simple remote status or command.
- **mid (3–4)**: ≤ **1** new variable, allowing for a remote setpoint (REAL) or a communications heartbeat.
- **late (5–6)**: ≤ **2** new items, allowing for structured data (STRUCT) or string-based commands (STRING).

**CRITICAL TASK**
Add ONE minimal communication/integration feature, preserving local control priority.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition**.

**ALLOWED INTEROPERABILITY ENHANCEMENTS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) `Remote_Status_Bit`: BOOL Output — A dedicated output bit mapped to a key internal state for read-only monitoring by SCADA. Name according to scenario.
  2) `Remote_Enable_Request`: BOOL Input — A remote input that is ANDed with a local physical enable and all safety permissives. Name according to scenario.
- **mid (3–4)**:
  3) `Comms_Heartbeat`: BOOL Output — A 1Hz toggling output bit for external systems to monitor PLC health. Name according to scenario.
  4) `Remote_Setpoint`: REAL Input — A REAL variable that can be written remotely to adjust a non-critical parameter (e.g., target speed), with local logic enforcing safe limits. Name according to scenario.
- **late (5–6) - Choose ONE syntax family to introduce**:
  A) **Data Packet**: SCADA_Interface: STRUCT — Define a STRUCT to organize all data being exchanged with SCADA into a single, clean object.
  B) **Recipe Handling**: Recipe_ID: STRING — A STRING input to receive a recipe name or batch ID from an MES, used in a CASE statement to select parameters.
  C) **Command Register**: Command_Word: WORD Input — A WORD input where different bits trigger different actions (e.g., bit 0 = Start, bit 1 = Stop, bit 2 = Reset Counter). Use bitwise **AND** to decode.
  D) **Message Queue**: Message_Buffer: ARRAY OF STRING — An ARRAY used as a simple buffer for outgoing alarm messages, processed with a **REPEAT-UNTIL** loop.
  E) **Status_Word**: WORD Output — Pack key states/alarms into a single status word for SCADA (bit definitions listed).
  F) **Timestamp_Seconds**: DINT Output (RO) — Seconds since epoch for coarse time-correlation.
```

---

### 13f. 维度6: contextual_complication（上下文复杂化）

```
**SCENARIO CONSISTENCY (CRITICAL):**
Based on the scenario: `{seed_keyword}`, introduce a realistic operational wrinkle.

**Complication Naming Examples for this scenario:**
- For coffee systems: `Cleaning_Cycle_Active`, `Low_Water_Level_Condition`
- For parking gates: `VIP_Access_Mode`, `Full_Lot_Override`

You are a Senior Plant Operations Manager creating a COMPLETE industrial control specification.

**SAFETY CONSTRAINTS PRIORITY (CRITICAL):**
New operational complications must be integrated safely. The complication's logic must be subordinate to all existing safety constraints.

**BRANCH-SPECIFIC SEP RULES**
- **early (<3)**: ≤ **1** new input (BOOL only) to represent a simple external condition that modifies the primary logic (e.g., with an IF/ELSE).
- **mid (3–4)**: ≤ **1** new variable, allowing for a TON to create a ramp or stabilization period.
- **late (5–6)**: ≤ **2** new items, allowing for recipe selection (ENUM/CASE) or handling of an analog sensor input.

**CRITICAL TASK**
Add ONE realistic operational complication that makes the system more adaptive.
- **Phase floor**: For {generation_count} ≥ 5 (late), the increment MUST be a **concrete I/O-facing addition**.

**ALLOWED OPERATIONAL COMPLICATIONS** (choose ONE, matched to generation and syntax needs)
- **early (1–2)**:
  1) Multi_Product_Threshold: BOOL Input — An input that selects between two hardcoded setpoints for a non-safety parameter using an `IF-THEN-ELSE`. Name according to scenario products/variants.
  2) Environmental_Mode: BOOL Input — An input that adjusts a non-safety timer preset value. Name according to scenario environmental conditions.
- **mid (3–4)**:
  3) Upstream_Coordination: BOOL Input — Require an upstream process signal before allowing operation to start. Name according to scenario process flow.
  4) Soft_Start_Ramp: TON — Use a TON to create a brief "soft-start" period where an output is pulsed or limited before going to full power. Name according to scenario.
- **late (5–6) - Choose ONE syntax family to introduce**:
  A) **Product Recipe Management**: Recipe_Selector: ENUM/CASE/STRUCT — Use an ENUM for product types. A `CASE` statement selects a parameter SET from an ARRAY OF STRUCT containing recipe data. Name according to scenario products.
  B) **Variable Load Adaptation**: Analog_Load_Sensor: REAL Input — Read an analog input representing load. If load exceeds 80%, reduce speed or duty cycle. Name according to scenario load conditions.
  C) **Downstream Handoff**: Downstream_Available_Check: WHILE/EXIT — Before finishing a cycle, enter a bounded **WHILE** loop to wait for a `Downstream_Ready` signal, with a timeout **EXIT** that flags an error.
  D) **Tool Wear Compensation**: Tool_Offset_Calc: FUNCTION — After a certain number of cycles (from a maintenance counter), call a FUNCTION to calculate a small positional offset to compensate for tool wear.
  E) **Batch_Step_Table**: ARRAY OF STRUCT (StepID, Dwell, Action) + CASE over StepID (bounded).
  F) **Quality_Gate**: Analog quality metric with hysteresis; accept/reject + rework path.
  G) **Buffer_Level_Control**: ARRAY window avg of buffer sensors + clamp output to avoid starvation/blocking.
```

---

## 14. Prompt 组合与调用流程

**来源**: `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` `_evolve_single_child_parallel` (line 1270-1490)

最终发送给 LLM 的 prompt 由以下四部分按顺序拼接：

```
config.PROMPT_COMMON_HEADER
    ↓
(scenario_enforcement_block)     ← 来自 _build_scenario_enforcement_block
    ↓
config.BRANCH_SPECIFIC_PROMPTS[selected_branch]  ← 6选1
    ↓
config.PROMPT_COMMON_FOOTER
```

格式化变量：
- `{base_spec}` → 父代核心逻辑摘要（来自 PARENT_SPEC_SUMMARY_PROMPT）
- `{generation_count}` → 当前代数
- `{seed_keyword}` → 场景/种子任务描述
- `{phase_label}` → "early" / "mid" / "late"
- `{branch_name}` → 当前选中的分支名
- `{parent_id}` → 父代 ID

---

## 附录：关键文件索引

| 文件 | 包含内容 |
|------|----------|
| `ICLR/shared/config.py` | SEED_VARIATION_PROMPT, BASE_SPEC_GENERATION_PROMPT, PROMPT_COMMON_HEADER, PROMPT_COMMON_FOOTER, BRANCH_SPECIFIC_PROMPTS (6个), BRANCH_PHASE_WEIGHTS, PARENT_SPEC_SUMMARY_PROMPT |
| `ICLR/phase_1_spec_evolution/phase1_1.py` | SEED_VARIATION_PROMPT (详细版), BASE_SPEC_GENERATION_PROMPT (早期版) |
| `ICLR/phase_1_spec_evolution/spec_evolution_orchestrator.py` | 场景约束函数: `_extract_simple_task_context`, `_build_scenario_enforcement_block`, `_scenario_compliance_check`, `_force_structured_regeneration_with_scenario`, `_force_structured_regeneration`, 以及 `_evolve_single_child_parallel` (prompt 组装逻辑) |
