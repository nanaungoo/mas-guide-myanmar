# ၂.၁ - Core Components of MAS

## 📌 အကျဉ်းချုပ်

MAS တွင် **fundamental elements ၃ ခု** ပါဝင်ပါသည် - **Agents, Environment နှင့် Interaction Mechanisms**။

---

## 🤖 Agents

Agents များသည် system အတွင်းရှိ **active, decision-making entities** များဖြစ်ပါသည်။

### Agent ၏ လက္ခဏာများ

| လက္ခဏာ | ဖော်ပြချက် |
|---------|-----------|
| **Autonomy** | တစ်ဦးချင်း အလုပ်လုပ်နိုင်ခြင်း |
| **Perception** | ပတ်ဝန်းကျင်ကို ကြည့်ရှုနိုင်ခြင်း |
| **Decision-making** | ဆုံးဖြတ်ချက်ချနိုင်ခြင်း |
| **Goal-oriented** | ရည်မှန်းချက်ရှိခြင်း |

### Agent အမျိုးအစားများ

| အမျိုးအစား | ဖော်ပြချက် | ဥပမာ |
|------------|-----------|-------|
| **Software Agents** | Program-based entities | Chatbots, data analyzers |
| **Physical Robots** | Hardware-based entities | Warehouse robots, drones |
| **Sensors** | Data collection entities | IoT sensors, cameras |
| **Humans** | Human participants | Operators, supervisors |

---

## 🌍 Environment

Environment သည် agents များ **အလုပ်လုပ်၊ ကြည့်ရှု၊ အပြန်အလှန်ဆောင်ရွက်** သော shared space ဖြစ်ပါသည်။

### Environment အမျိုးအစားများ

| အမျိုးအစား | ဖော်ပြချက် | ဥပမာ |
|------------|-----------|-------|
| **Virtual** | Simulated worlds, networks | Cloud platforms, simulations |
| **Physical** | Real-world spaces | Factory floors, warehouses |
| **Hybrid** | Virtual + Physical | IoT environments |

### Environment ၏ အခန်းကဏ္ဍ

- **Resources** ပံ့ပိုးပေးခြင်း
- **Constraints** သတ်မှတ်ပေးခြင်း
- **Indirect communication** အတွက် medium ဖြစ်ခြင်း

---

## 📡 Communication Protocols

Agents များ **အချင်းချင်း ဆက်သွယ်** နိုင်ရန် communication protocols များ လိုအပ်ပါသည်။

### Message Formats

| Format | ဖော်ပြချက် |
|--------|-----------|
| **JSON** | Lightweight, human-readable |
| **XML** | Structured, extensible |
| **Protocol Buffers** | Efficient, binary |

### Transport Protocols

| Protocol | ဖော်ပြချက် |
|----------|-----------|
| **HTTP/HTTPS** | Standard web communication |
| **MQTT** | Lightweight IoT messaging |
| **WebSocket** | Real-time bidirectional |
| **gRPC** | High-performance RPC |

### Agent Communication Languages (ACLs)

| Language | ဖော်ပြချက် |
|----------|-----------|
| **FIPA ACL** | Standard for intelligent agents |
| **KQML** | Knowledge Query and Manipulation Language |

---

## 🔄 Interaction Mechanisms

Agents များကြား **coordination** နှင့် **collaboration** အတွက် mechanisms များ။

### Coordination Methods

| Method | ဖော်ပြချက် |
|--------|-----------|
| **Auction** | Agents bid for tasks |
| **Voting** | Collective decision-making |
| **Contract Net** | Task allocation protocol |
| **Negotiation** | Bargaining and agreement |

---

## 📊 Component Interaction

```
┌─────────────────────────────────────────────┐
│              Environment                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │ Agent 1  │ │ Agent 2  │ │ Agent 3  │     │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘     │
│       │            │            │            │
│       └────────────┼────────────┘            │
│                    │                         │
│         Communication Protocols              │
│         Coordination Mechanisms              │
└─────────────────────────────────────────────┘
```

---

## 📝 နိဂုံး

MAS ၏ core components များသည် **agents, environment** နှင့် **interaction mechanisms** ဖြစ်ပြီး ဤ elements များ ပေါင်းစည်းခြင်းဖြင့် **collaborative intelligence** ပေါ်ထွက်လာပါသည်။

---

**နောက်စာ**: [2.2 - Communication Protocols](02-communication.md)
