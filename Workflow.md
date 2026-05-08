This is the workflow

```mermaid
flowchart LR
  %% ===== Main Flow =====
  openCase[Open Case]
  readRx[Read Rx]
  updateOrderForm[Update Order Form]
  drawMargin[Draw Margin]
  finish[Finish]
  problem?{Problem?}

  %% ===== Problem Handling =====
  subgraph problemHandling[Problem Handling]
    direction TB

    subgraph Scheduler - Tag Verify
      direction TB
      tagVerify[Tag Verify]
      verifyDone[Verify Done]
      
      tagVerify --> verifyDone
    end

    subgraph Analyst - Tag Analyze
      direction TB
      tagAnalyze[Tag Analyze]
      analyzeDone[Analyze Done]
      
      tagAnalyze --> analyzeDone
    end

    subgraph T.A - Submit Evaluation Summary
      submitEvaluationSummary[Submit Evaluation Summary]
    end
  end

  %% ===== Flow =====
  openCase --> readRx
  readRx --> updateOrderForm
  updateOrderForm --> drawMargin
  drawMargin --> problem?
  
  problem? -- No --> finish 
  problem? -- Yes --> problemHandling
  
  verifyDone --> drawMargin 
  analyzeDone -.-> finish
  analyzeDone -.-> drawMargin
  submitEvaluationSummary --> drawMargin
  
  %% ===== Styles =====
  classDef start fill:#d0ebff,stroke:#339af0,stroke-width:2px,color:#000;
  classDef problem fill:#fff3bf,stroke:#f08c00,stroke-width:2px;
  classDef problemHandling fill:#ffe0b2,stroke:#e67700,stroke-width:2px;
  classDef role fill:#f1f3f5,stroke:#868e96;
  classDef finish fill:#d3f9d8,stroke:#2b8a3e,stroke-width:2px;

  %% ===== Apply Classes =====
  class openCase start
  class problem? problem
  class problemHandling problemHandling
  class tagVerify,verifyDone,tagAnalyze,analyzeDone,submitEvaluationSummary role
  class finish finish
```

## Read Rx

Understanding Rx is important; however, there are certain [caveats](rx) that require careful attention.

## Update Order Form

Based on Rx, a technician needs to update order form such as [material](material), [shade](shade-requests) and tooth number.

## Draw Margin

A technician draw margin

## Problem Handling

A technician encounters several problems during/after drawing margin.

### Scheduler

A technician need to handle the case to a scheduler in the following scenarios.

| **Scenario** | **Tag** |
| -            | -   |
| Shade call/Verify shade | `Verify` |
| Update material | `Verify` |
| Update/Verify tooth number | `Verify` |
| Update work order | `Verify` |
| Update tooth number | `Verify` |
| Need photo | `Verify` |
| Re-route case to different department | `Verify` |
| Date change | `Verify` |
| Multiple products| `Verify` |

### Analyst

A technician need to handle the case to a scheduler in the following scenarios.

| Scenario | Tag |
| -        | -   |
| Draw issue | `Analyze` |
| Undercut| `Analyze` |
| Clearance - Need RED Cop per RX | `Analyze` |
| Evaluate remake | `Analyze` |
| Import scan file - Biotemp - D-Wax | `Analyze` |
| Locate old scan files | `Analyze` |
| Verify material | `Analyze` |

### T.A

A technician need to handle the case to T.A by **submitting** `Evaluation Summary`.

| Scenario | Evaluation Summary |
| -        | -          |
| Margin for Doctor approval | ✅ |
| Design for Doctor approval | ✅ |
| Scan verify or new scan (After CDOP check) | ✅ |
| Remake reason (After check with Analyst) | ✅ |
| Bad scan (missing scan data) | ✅ |
| [Root tip left](https://github.com/lieuvu/VPX-Info/wiki/bridge-with-root-tip-or-tooth-not-extracted) | ✅ |
| Suggest different material | ✅ |