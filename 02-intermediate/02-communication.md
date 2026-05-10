# ၂.၂ - Communication Protocols

## 📌 အကျဉ်းချုပ်

MAS တွင် agents များ **အချင်းချင်း ဆက်သွယ်** နိုင်ရန် **communication protocols** နှင့် **languages** များ လိုအပ်ပါသည်။

---

## 📨 Communication ဆိုတာဘာလဲ?

Agents များ **information ဖလှယ်** ရန်နှင့် **coordinate** လုပ်ရန် communication လိုအပ်ပါသည်။

---

## 📋 Message Formats

### JSON (JavaScript Object Notation)

```json
{
  "sender": "agent-1",
  "receiver": "agent-2",
  "performative": "request",
  "content": {
    "action": "search",
    "parameters": {
      "query": "weather in Yangon"
    }
  },
  "timestamp": "2026-05-10T15:00:00Z"
}
```

### XML (eXtensible Markup Language)

```xml
<message>
  <sender>agent-1</sender>
  <receiver>agent-2</receiver>
  <performative>request</performative>
  <content>
    <action>search</action>
    <parameters>
      <query>weather in Yangon</query>
    </parameters>
  </content>
</message>
```

---

## 🔌 Transport Protocols

### HTTP/HTTPS

| ရှုထောင့် | ဖော်ပြချက် |
|----------|-----------|
| **အမျိုးအစား** | Request-Response |
| **လုံခြုံရေး** | TLS/SSL encryption |
| **ဥပမာ** | REST APIs |

### MQTT (Message Queuing Telemetry Transport)

| ရှုထောင့် | ဖော်ပြချက် |
|----------|-----------|
| **အမျိုးအစား** | Publish-Subscribe |
| **လုံခြုံရေး** | Lightweight, IoT-optimized |
| **ဥပမာ** | IoT sensor networks |

### WebSocket

| ရှုထောင့် | ဖော်ပြချက် |
|----------|-----------|
| **အမျိုးအစား** | Bidirectional |
| **လုံခြုံရေး** | Real-time, persistent |
| **ဥပမာ** | Chat applications |

### gRPC

| ရှုထောင့် | ဖော်ပြချက် |
|----------|-----------|
| **အမျိုးအစား** | Remote Procedure Call |
| **လုံခြုံရေး** | High-performance, binary |
| **ဥပမာ** | Microservices |

---

## 🗣️ Agent Communication Languages (ACLs)

### FIPA ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

FIPA ACL သည် intelligent software agents များ **အချင်းချင်း ဆက်သွယ်** နိုင်ရန် standard language ဖြစ်ပါသည်။

#### FIPA ACL Message Structure

| Field | ဖော်ပြချက် |
|-------|-----------|
| **sender** | Message ပို့သူ |
| **receiver** | Message လက်ခံသူ |
| **performative** | Message အမျိုးအစား |
| **content** | Message အကြောင်းအရာ |
| **language** | Content language |
| **ontology** | Domain knowledge |

#### FIPA ACL Performatives

| Performative | ဖော်ပြချက် |
|-------------|-----------|
| **request** | Action တစ်ခုလုပ်ဆောင်ရန် တောင်းဆိုခြင်း |
| **inform** | Information ပေးခြင်း |
| **confirm** | အတည်ပြုခြင်း |
| **disconfirm** | ငြင်းဆိုခြင်း |
| **query-if** | မေးမြန်းခြင်း (if) |
| **query-ref** | မေးမြန်းခြင်း (ref) |
| **agree** | သဘောတူခြင်း |
| **refuse** | ငြင်းဆိုခြင်း |
| **failure** | ပျက်ကွက်ခြင်း |

#### FIPA ACL Message ဥပမာ

```json
{
  "performative": "request",
  "sender": "agent-1",
  "receiver": "agent-2",
  "content": "search for weather in Yangon",
  "language": "English",
  "ontology": "weather-domain"
}
```

### KQML (Knowledge Query and Manipulation Language)

KQML သည် **knowledge sharing** အတွက် language ဖြစ်ပါသည်။

#### KQML Performatives

| Performative | ဖော်ပြချက် |
|-------------|-----------|
| **ask-if** | မေးမြန်းခြင်း |
| **ask-all** | အားလုံးမေးမြန်းခြင်း |
| **tell** | ပြောပြခြင်း |
| **untell** | ပြန်ဖျက်ခြင်း |
| **deny** | ငြင်းဆိုခြင်း |
| **insert** | ထည့်သွင်းခြင်း |
| **delete** | ဖျက်ခြင်း |

---

## 🔄 Communication Patterns

### 1. Direct Messaging

```
Agent A → Message → Agent B
Agent B → Response → Agent A
```

### 2. Broadcast

```
Agent A → Message → All Agents
```

### 3. Publish-Subscribe

```
Agent A → Topic → Message Broker
Agent B → Subscribe → Topic
Agent C → Subscribe → Topic
```

### 4. Request-Response

```
Agent A → Request → Agent B
Agent B → Response → Agent A
```

---

## 📝 နိဂုံး

Communication protocols များသည် MAS တွင် agents များ **အချင်းချင်း ဆက်သွယ်** နိုင်ရန် **essential infrastructure** ပေးပါသည်။

---

**နောက်စာ**: [2.3 - How MAS Works](03-how-mas-works.md)
