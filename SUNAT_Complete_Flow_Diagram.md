# 🏛️ SUNAT CUSTOMS FLOW - COMPLETE SEQUENTIAL DIAGRAM

```mermaid
flowchart TD
    Start([📦 MAWB Processing Request]) --> CheckMAWB{🔍 Check MAWB exists?}
    
    CheckMAWB -->|❌ No| NotFound[❌ Return 404: MAWB not found]
    CheckMAWB -->|✅ Yes| ReadAWBData
    
    %% Phase 1: Data Reading
    ReadAWBData[📖 READ Database Tables:<br/>• fa_awb (MAWB info)<br/>• fa_awb_detail (HAWBs)<br/>• fa_awb_detail_products (Items)<br/>• fa_company (Submitter/Carrier)<br/>• fa_master_flight (Flight info)] --> ValidateHAWBs{🔍 HAWBs valid?}
    
    ValidateHAWBs -->|❌ No valid HAWBs| NoHAWBs[❌ Return: No valid HAWBs found]
    ValidateHAWBs -->|✅ Has valid HAWBs| StartDSEER
    
    %% Phase 2: DSEER Creation (2801)
    StartDSEER[🚀 START PHASE 1: DSEER Creation] --> LoopHAWBs{📋 For each HAWB}
    
    LoopHAWBs --> BuildDSEERXML[🔨 Build DSEER XML:<br/>• HAWB details<br/>• Items/products<br/>• Consignee info<br/>• EER category]
    
    BuildDSEERXML --> SendSOAP1[📡 SOAP Call to SUNAT<br/>Transaction: 2801<br/>Endpoint: DSEER Service]
    
    SendSOAP1 --> CheckResponse1{📥 SUNAT Response?}
    
    CheckResponse1 -->|❌ Error| LogError1[📝 WRITE fa_sunat_transmission_log<br/>• Error details<br/>• XML sent/received<br/>• Status: ERROR]
    CheckResponse1 -->|✅ Success| SaveDSEER[💾 WRITE Database:<br/>• fa_sunat_dseer (new record)<br/>• fa_sunat_dseer_item (products)<br/>• fa_sunat_transmission_log<br/>• Status: TRANSMITTED<br/>• Save ticket number]
    
    LogError1 --> NextHAWB{More HAWBs?}
    SaveDSEER --> NextHAWB
    
    NextHAWB -->|✅ Yes| LoopHAWBs
    NextHAWB -->|❌ No| WaitTickets
    
    %% Phase 3: Ticket Polling (CRON #1)
    WaitTickets[⏰ WAIT: CRON #1 - Ticket Polling<br/>Every 5 minutes] --> FindPendingTickets
    
    FindPendingTickets[🔍 READ fa_sunat_dseer<br/>WHERE ticket IS NOT NULL<br/>AND dua_number IS NULL<br/>AND status IN ('TRANSMITTED', 'PENDING')] --> HasTickets{Found tickets?}
    
    HasTickets -->|❌ No| WaitTickets
    HasTickets -->|✅ Yes| LoopTickets{📋 For each ticket}
    
    LoopTickets --> QueryTicket[📡 SOAP Call to SUNAT<br/>Query ticket status<br/>Get DUA number]
    
    QueryTicket --> CheckTicketResponse{📥 Ticket Response?}
    
    CheckTicketResponse -->|Code: 0| StillProcessing[⏳ Still processing<br/>Try again later]
    CheckTicketResponse -->|Code: 1,8| ExtractDUA[✅ Extract DUA number<br/>from response]
    CheckTicketResponse -->|Code: 2,3| TicketError[❌ Ticket error<br/>Log and mark failed]
    
    ExtractDUA --> UpdateDSEER1[💾 UPDATE fa_sunat_dseer<br/>• dua_number = extracted<br/>• declaration_year = year<br/>• status = 'NUMBERED']
    
    StillProcessing --> NextTicket{More tickets?}
    TicketError --> NextTicket
    UpdateDSEER1 --> NextTicket
    
    NextTicket -->|✅ Yes| LoopTickets
    NextTicket -->|❌ No| WaitChannels
    
    %% Phase 4: Channel Polling (CRON #2)
    WaitChannels[⏰ WAIT: CRON #2 - Channel Polling<br/>Every minute (priority)<br/>Every 10 minutes (normal)] --> FindPendingChannels
    
    FindPendingChannels[🔍 READ fa_sunat_dseer<br/>WHERE dua_number IS NOT NULL<br/>AND (channel IS NULL<br/>OR channel = 'N'<br/>OR channel = 'E'<br/>OR release_date IS NULL)] --> HasChannels{Found pending?}
    
    HasChannels -->|❌ No| WaitChannels
    HasChannels -->|✅ Yes| LoopChannels{📋 For each DUA<br/>Max 25 concurrent}
    
    LoopChannels --> QueryChannel[📡 SOAP Call to SUNAT<br/>Query channel status<br/>Get V/F/N assignment]
    
    QueryChannel --> CheckChannelResponse{📥 Channel Response?}
    
    CheckChannelResponse -->|❌ Error| ChannelError[❌ Channel query failed<br/>Set channel = 'E']
    CheckChannelResponse -->|✅ Success| ParseChannel[🔍 Parse XML Response:<br/>• Channel (V/F/N)<br/>• Has taxes (boolean)<br/>• Release date<br/>• Classification code]
    
    ParseChannel --> UpdateDSEER2[💾 UPDATE fa_sunat_dseer<br/>• channel = V/F/N<br/>• has_taxes = boolean<br/>• release_date = date<br/>• status = based on channel]
    
    UpdateDSEER2 --> SetStatus{🎯 Set Status}
    
    SetStatus -->|Channel = V| StatusReleased[✅ status = 'RELEASED']
    SetStatus -->|Channel = F| StatusInspection[🔍 status = 'PHYSICAL_INSPECTION']
    SetStatus -->|Channel = N| StatusReview[📋 status = 'DOCUMENT_REVIEW']
    
    ChannelError --> NextChannel{More channels?}
    StatusReleased --> NextChannel
    StatusInspection --> NextChannel
    StatusReview --> NextChannel
    
    NextChannel -->|✅ Yes| LoopChannels
    NextChannel -->|❌ No| CheckMDEERReady
    
    %% Phase 5: MDEER Readiness Check
    CheckMDEERReady[🔍 Check MDEER Readiness<br/>READ fa_sunat_dseer<br/>WHERE code_awb = MAWB<br/>COUNT total vs numbered] --> AllNumbered{All HAWBs<br/>have DUA?}
    
    AllNumbered -->|❌ No| WaitMore[⏳ Wait for more<br/>DUA assignments]
    AllNumbered -->|✅ Yes| StartMDEER
    
    WaitMore --> WaitChannels
    
    %% Phase 6: MDEER Creation (0441)
    StartMDEER[🚀 START PHASE 2: MDEER Creation] --> ReadManifestData[📖 READ Database:<br/>• fa_master_flight<br/>• Cargo manifest info<br/>• All DSEER records<br/>• Company details]
    
    ReadManifestData --> BuildMDEERXML[🔨 Build MDEER XML:<br/>• Manifest header<br/>• MAWB details<br/>• All HAWBs with DUAs<br/>• Link to cargo manifest]
    
    BuildMDEERXML --> SendSOAP2[📡 SOAP Call to SUNAT<br/>Transaction: 0441<br/>Endpoint: MDEER Service]
    
    SendSOAP2 --> CheckResponse2{📥 MDEER Response?}
    
    CheckResponse2 -->|❌ Error| LogError2[📝 WRITE fa_sunat_transmission_log<br/>• Error details<br/>• Status: ERROR]
    CheckResponse2 -->|✅ Success| SaveMDEER[💾 WRITE Database:<br/>• fa_sunat_mdeer (manifest)<br/>• fa_sunat_mdeer_master (MAWBs)<br/>• fa_sunat_mdeer_hawb (HAWBs)<br/>• fa_sunat_transmission_log<br/>• Status: TRANSMITTED]
    
    LogError2 --> EndError[❌ END: MDEER Failed]
    SaveMDEER --> EndSuccess[✅ END: Complete Success]
    
    %% Bulk Channel Query (Our Script)
    BulkQuery([🤖 Bulk Channel Query<br/>GET /bulk-channel-query/:mawb/:year]) --> ReadDSEERs[🔍 READ fa_sunat_dseer<br/>WHERE code_awb = MAWB<br/>AND (channel IS NULL<br/>OR channel = 'N'<br/>OR channel = 'E'<br/>OR release_date IS NULL)]
    
    ReadDSEERs --> ConcurrentQueries[📡 Concurrent SOAP Calls<br/>Max 25 parallel<br/>Query each DUA channel]
    
    ConcurrentQueries --> UpdateChannels[💾 UPDATE fa_sunat_dseer<br/>• channel, has_taxes<br/>• release_date, status]
    
    UpdateChannels --> AnalyzeResults[📊 Analyze Results:<br/>• Total HAWBs<br/>• Success/Error counts<br/>• Channel distribution<br/>• Tax status<br/>• Release status]
    
    AnalyzeResults --> ReturnAnalytics[📈 Return JSON Analytics<br/>• Summary statistics<br/>• Sample entries<br/>• Status breakdown]
    
    %% Styling
    classDef readOp fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef writeOp fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef soapOp fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef decision fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    classDef success fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef error fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef wait fill:#fafafa,stroke:#616161,stroke-width:2px
    
    class ReadAWBData,FindPendingTickets,FindPendingChannels,ReadManifestData,ReadDSEERs readOp
    class SaveDSEER,UpdateDSEER1,UpdateDSEER2,SaveMDEER,UpdateChannels writeOp
    class SendSOAP1,SendSOAP2,QueryTicket,QueryChannel,ConcurrentQueries soapOp
    class CheckMAWB,ValidateHAWBs,CheckResponse1,HasTickets,CheckTicketResponse,HasChannels,CheckChannelResponse,AllNumbered,CheckResponse2 decision
    class EndSuccess,StatusReleased,ReturnAnalytics success
    class NotFound,NoHAWBs,LogError1,TicketError,ChannelError,LogError2,EndError error
    class WaitTickets,WaitChannels,WaitMore,StillProcessing wait
```

## 🗄️ DATABASE OPERATIONS SUMMARY

### **READ Operations**
| Table | When | Purpose |
|-------|------|---------|
| `fa_awb` | DSEER creation | Get MAWB details |
| `fa_awb_detail` | DSEER creation | Get HAWB list |
| `fa_awb_detail_products` | DSEER creation | Get items/products |
| `fa_company` | DSEER creation | Get submitter/carrier |
| `fa_master_flight` | DSEER/MDEER | Get flight info |
| `fa_sunat_dseer` | Polling/Query | Find pending tickets/channels |

### **WRITE Operations**
| Table | When | Data Added |
|-------|------|------------|
| `fa_sunat_dseer` | DSEER creation | New declaration record |
| `fa_sunat_dseer_item` | DSEER creation | Product items |
| `fa_sunat_transmission_log` | Every SOAP call | Complete audit trail |
| `fa_sunat_mdeer` | MDEER creation | Manifest record |
| `fa_sunat_mdeer_master` | MDEER creation | MAWB linkage |
| `fa_sunat_mdeer_hawb` | MDEER creation | HAWB linkage |

### **UPDATE Operations**
| Field | When | Value |
|-------|------|-------|
| `dua_number` | Ticket polling | DUA from SUNAT |
| `channel` | Channel polling | V/F/N/E |
| `has_taxes` | Channel polling | true/false |
| `release_date` | Channel polling | Release timestamp |
| `status` | Various | PENDING→TRANSMITTED→NUMBERED→RELEASED |

## 🔄 CONDITIONAL LOGIC

### **Status Transitions**
```
PENDING → TRANSMITTED (after SOAP success)
TRANSMITTED → NUMBERED (after ticket poll success)  
NUMBERED → RELEASED (if channel = V)
NUMBERED → PHYSICAL_INSPECTION (if channel = F)
NUMBERED → DOCUMENT_REVIEW (if channel = N)
Any → ERROR (on failures)
```

### **Channel Meanings**
- **V (Verde)**: Green channel → Auto-release
- **F (Rojo)**: Red channel → Physical inspection  
- **N (Naranja)**: Orange channel → Document review
- **E**: Error/No channel assigned

### **CRON Conditions**
- **Ticket Poll**: `ticket IS NOT NULL AND dua_number IS NULL`
- **Channel Poll**: `dua_number IS NOT NULL AND (channel IS NULL OR channel IN ('N','E') OR release_date IS NULL)`
- **Priority**: `is_priority = true` (processed every minute)

This diagram shows the complete end-to-end flow from MAWB request to final customs clearance, including all database operations, SOAP calls, and conditional logic!
