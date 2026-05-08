In Rx, a DR may mention some of the following:

> - check/send photos for shade match
> - photos will be uploaded
> - send back old crown for shade match

## Photo Match

```mermaid
flowchart TB
  %% ===== Nodes =====
  photoAvail{Photo Available?}
  sendMessage[Send Message in MSTeam Channel]
  askPhoto[Ask Photo]
  continue[Continue]
  materialChanged{Material Change?}
  sendToTA[Send To TA]
  proceed[Proceed]

  %% ===== Flow =====
  photoAvail --> |Yes| sendMessage
  photoAvail --> |No| askPhoto
  
  sendMessage --> |Answered| continue
  askPhoto --> |Photo Available| continue
  
  continue --> materialChanged
  materialChanged -- Yes --> sendToTA
  materialChanged -- No --> proceed

  %% ===== Styles =====
  classDef decision fill:#fff3bf,stroke:#f08c00,stroke-width:2px;
  classDef action fill:#e7f5ff,stroke:#339af0,stroke-width:2px;
  classDef wait fill:#fff0f6,stroke:#d6336c,stroke-width:2px;
  classDef proceed fill:#d3f9d8,stroke:#2b8a3e,stroke-width:2px;

  %% ===== Apply Classes =====
  class photoAvail,materialChanged decision
  class sendMessage,askPhoto,continue action
  class sendToTA wait
  class proceed proceed
```

### Photo Availability

Photos can be found in GO software by searching for a case. If photos are not found, a technician need to ask for photos.

### Send Message in MS Team

If photos available in GO, the technician **send message to dedicated channel** in **MSTeam** to ask for **shade match**.

### Ask for Photo

- Leave a note in VPX such as

> Per Rx, please drop photos for shade match. Ty.

- Tag `Verify`
- Wait for photos available in GO

### Proceed

After getting shade match answer, there are two scenarios:
  
  1. Material is changed
  2. Material is unchanged

### Material Changed

If a material is changed, for instance from Bruxzir to Bruxzir Esthetics or vice versa, the technician need to:

- Send to TA by submitting `Evaluation Summary`
- In `Evaluation Summary`, select reason `Unclear Rx`
- Write a comment such as
  > Per final QC, suggest to change material to BE, A2.
- Submit `Evaluation Summary`

## Old Crown Match

```mermaid
flowchart TD
  %% ===== Nodes =====
  oldCrownAvail{Old Crown Available?}
  askOldCrown[Ask Old Crown]
  proceed[Proceed]

  %% ===== Flow =====
  oldCrownAvail --> |Yes| proceed
  oldCrownAvail --> |No| askOldCrown
  askOldCrown --> |Old Crown Available| proceed

  %% ===== Styles =====
  classDef decision fill:#fff3bf,stroke:#f08c00,stroke-width:2px;
  classDef action fill:#e7f5ff,stroke:#339af0,stroke-width:2px;
  classDef proceed fill:#d3f9d8,stroke:#2b8a3e,stroke-width:2px;

  %% ===== Apply Classes =====
  class oldCrownAvail decision
  class askOldCrown action
  class proceed proceed
```

### Old Crown Availability

An old crown comes back to a technician as physical case with routing slip (paper version). If it is not available, the technician need to ask for it.

### Ask For Old Crown

- Write a note in VPX such as

> Collect old crown for shade match

- Tag `Verify`

### Receiving Old Crown

- When receiving old crown, the technician can use the information there to match shade and proceed.
