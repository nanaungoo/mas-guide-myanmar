# ၂.၃ - How MAS Works

## 📌 အကျဉ်းချုပ်

MAS သည် tasks များကို agents များကြား **distribute** လုပ်ပြီး **communication** ဖြင့် goals များကို အကောင်အထည်ဖော်ပါသည်။

---

## 🔄 MAS Workflow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Perception  │ ──→ │   Reasoning  │ ──→ │   Planning   │
└──────────────┘     └──────────────┘     └──────────────┘
                                               │
                                               ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│Orchestration │ ←── │ Interaction  │ ←── │    Action     │
└──────────────┘     └──────────────┘     └──────────────┘
```

---

## 👁️ Step 1: Perception (ကြည့်ရှုခြင်း)

Agents များသည် ပတ်ဝန်းကျင်ကို **ကြည့်ရှု** ပြီး **data စုဆောင်း** ပါသည်။

### Perception Sources

| Source | ဖော်ပြချက် |
|--------|-----------|
| **Direct Signals** | တိုက်ရိုက် signals များ |
| **Environment Changes** | ပတ်ဝန်းကျင် ပြောင်းလဲမှုများ |
| **Sensor Data** | Sensor မှ ဒေတာများ |
| **User Input** | User မှ ထည့်သွင်းမှုများ |

### Stigmergy (Indirect Communication)

Agents များသည် **environment ကိုပြောင်းလဲ** ခြင်းဖြင့် **သွယ်ဝိုက်၍ ဆက်သွယ်** နိုင်ပါသည်။

---

## 🧠 Step 2: Reasoning (တွေးခေါ်ခြင်း)

Modern MAS တွင် reasoning ကို **Large Language Model (LLM)** ဖြင့် ပံ့ပိုးပေးပါသည်။

### LLM ၏ အခန်းကဏ္ဍ

| စွမ်းဆောင်ရည် | ဖော်ပြချက် |
|----------------|-----------|
| **Understanding** | Complex user intent နားလည်ခြင်း |
| **Multi-step Reasoning** | အဆင့်များစွာ တွေးခေါ်ခြင်း |
| **Planning** | Goal achievement အတွက် plan ရေးဆွဲခြင်း |
| **Decision-making** | အကောင်းဆုံးလုပ်ဆောင်ချက် ရွေးချယ်ခြင်း |

---

## 📋 Step 3: Planning (အစီအစဉ်ရေးဆွဲခြင်း)

### Planning Process

```
1. Goal Definition     → ရည်မှန်းချက် သတ်မှတ်ခြင်း
2. Task Decomposition  → Tasks များခွဲခြင်း
3. Resource Assessment → Resources များအကဲဖြတ်ခြင်း
4. Strategy Selection  → မဟာဗျူဟာ ရွေးချယ်ခြင်း
5. Timeline Creation   → Timeline ဖန်တီးခြင်း
```

---

## ⚡ Step 4: Action (လုပ်ဆောင်ခြင်း)

Agents များသည် **planned actions** များကို environment အတွင်း **execute** လုပ်ပါသည်။

### Action Types

| Type | ဖော်ပြချက် |
|------|-----------|
| **Information Gathering** | Data စုဆောင်းခြင်း |
| **Computation** | တွက်ချက်ခြင်း |
| **Communication** | ဆက်သွယ်ခြင်း |
| **Environment Modification** | ပတ်ဝန်းကျင် ပြောင်းလဲခြင်း |

---

## 🤝 Step 5: Interaction (အပြန်အလှန်ဆောင်ရွက်ခြင်း)

Agents များ **isolation တွင် အလုပ်မလုပ်** ပါ။ အချင်းချင်း **ဆက်သွယ်** ပါသည်။

### Interaction Types

| Type | ဖော်ပြချက် |
|------|-----------|
| **Communication** | Message passing |
| **Coordination** | Task alignment |
| **Negotiation** | Bargaining |
| **Collaboration** | Joint effort |
| **Competition** | Resource competition |

---

## 🎼 Step 6: Orchestration (စီမံခန့်ခွဲခြင်း)

Modern MAS သည် **orchestration principle** အပေါ် အခြေခံပါသည်။

### Orchestration ဆိုတာဘာလဲ?

Complex task ကို **structured agentic workflow** အဖြစ် ပြောင်းလဲခြင်း။

### Orchestration Components

| Component | ဖော်ပြချက် |
|-----------|-----------|
| **Orchestrator** | Workflow ကို စီမံခန့်ခွဲသူ |
| **Graph Structure** | Agents များချိတ်ဆက်ပုံ |
| **Sequence** | အဆင့်များ သတ်မှတ်ခြင်း |
| **Information Flow** | Data စီးဆင်းပုံ |

### Orchestration ဥပမာ

```
User Request
    ↓
Orchestrator
    ↓
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Research   │ ──→ │   Writer    │ ──→ │   Editor    │
│   Agent     │     │   Agent     │     │   Agent     │
└─────────────┘     └─────────────┘     └─────────────┘
    ↓
Final Output
```

---

## 📝 နိဂုံး

MAS workflow သည် **perception, reasoning, planning, action, interaction** နှင့် **orchestration** အဆင့်များဖြင့် **complex problems** များကို ဖြေရှင်းပါသည်။

---

**နောက်စာ**: [2.4 - Agentic AI](04-agentic-ai.md)
