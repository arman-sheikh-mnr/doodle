# Load Balancing Hub — Project Instructions

## 1. Concept: The "Load Balancing Hub"

Aapka local app ek **Middleman** ki tarah kaam karega. VS Code ko lagega ki wo ek hi bade super-computer se baat kar raha hai, lekin piche aapka **Manager** requests ko distribute karega.

---

## 2. Yeh Kaam Kaise Karega? (Step-by-Step)

### Step A: The Pool (API Khazana)

Aap apne saare API keys ko ek list ya database mein save karenge.

```
OpenAI_Pool:  [Key1, Key2, Key3, Key4, Key5]
Claude_Pool:  [Key1, Key2, Key3]
Gemini_Pool:  [Key1, Key2, Key3...]
```

### Step B: The Smart Router (Dimaag)

Jab aap VS Code mein kuch type karenge, toh request pehle aapke **Manager** ke paas jayegi. Manager dekhega:

- **Task Type:** Kya yeh coding hai? → Send to **Claude Pool**. Kya yeh general explanation hai? → Send to **OpenAI Pool**.
- **Token Count:** Agar file bahut badi hai, toh seedha **Gemini Pool** ko bhej do.

### Step C: Round-Robin Rotation (Bari-Bari)

Yeh sabse important part hai. Rate limits se bachne ke liye Manager **"Round-Robin"** algorithm use karega.

1. Pehli request → `OpenAI_Key_1` se gayi.
2. Doosri request → `OpenAI_Key_2` se gayi.

Isse kisi bhi ek account par load nahi padega aur aap **24/7** bina ruke kaam kar sakenge.

### Step D: Error & Failover (Backup Plan)

Maano `Claude_Key_1` ki limit khatam ho gayi aur error aaya (`429 Rate Limit`). Aapka Manager turant user ko error dikhane ki jagah, piche se `Claude_Key_2` try karega. Aapko pata bhi nahi chalega aur kaam hota rahega.

---

## 3. Architecture Structure

| Component          | Responsibility                                                              |
| ------------------ | --------------------------------------------------------------------------- |
| **Input (VS Code)**    | Aapka editor jahan aap code likhte hain.                                    |
| **Manager (Local App)**| Saare accounts ki keys ko "Rotate" karna aur model choose karna.            |
| **Output (Multiple APIs)** | 10-15 alag-alag accounts jo parallel mein chal rahe hain.             |

---

## 4. Iska Fayda Kya Hai?

- **Zero Downtime:** Ek account block hua toh doosra taiyar hai.
- **Maximum Context:** Aap Gemini ke 3 accounts use karke 3 alag-alag badi files analyze kar sakte hain parallel mein.
- **Cost Efficiency:** Aap free tier accounts ka max utilization kar sakte hain.

---

## 5. Antigravity Mein Implementation

Antigravity mein aap ek **"Loop"** ya **"Switch"** node banayenge jo check karega:

```
Is Key 1 exhausted?
  → No  → Use Key 1.
  → Yes → Move to Key 2.
```

> **Note:** Saare accounts ke liye aapko ek local **Proxy Server** (jaise [LiteLLM](https://github.com/BerriAI/litellm) ya custom Python script) chalana padega jo in sabko **"OpenAI Format"** mein convert kar de, taaki VS Code Extensions confuse na hon.
