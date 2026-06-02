## 🧠 LLM nedir?

**LLM (Large Language Model)** = “Büyük Dil Modeli”

Basit tanım:

> İnsan diliyle yazılmış metinleri anlayan ve yeni metin üretebilen yapay zekâ modelleridir.

---

### 🔥 Ne yapar?

* Soru cevaplar
* Kod yazar
* Özet çıkarır
* Çeviri yapar
* Metin üretir

---

### 🧩 Örnek LLM’ler

* OpenAI → GPT modelleri
* Google → Gemini
* Meta → LLaMA
* Anthropic → Claude

---

### 🧠 LLM nasıl çalışır?

Temel fikir:

> Bir sonraki kelimeyi tahmin eder

Örnek:

```text
Türkiye'nin başkenti ...
```

Model → “Ankara” der çünkü eğitim verisinden bunu öğrenmiştir.

---

### ⚠️ LLM sınırı

LLM’ler:

* Güncel bilgiyi bilmeyebilir
* Yanlış ama “mantıklı görünen” cevap verebilir
* Kendi özel verine erişemez

👉 İşte burada RAG devreye girer

---

# 🔎 RAG nedir?

**RAG = Retrieval Augmented Generation**

Basit tanım:

> LLM + dış veri kaynağı (doküman, database, internet)

---

### 🧠 Mantık

Normal LLM:

```text
Soru → Model → Cevap
```

RAG:

```text
Soru → Dokümanlardan bilgi çek (retrieval)
     → LLM'e ekle
     → Cevap üret (generation)
```

---

### 📦 Örnek

Sen soruyorsun:

> “Şirketimizin iade politikası nedir?”

LLM tek başına:

❌ Bilemez

RAG ile:

1. PDF / database aranır
2. ilgili metin bulunur
3. LLM’e verilir
4. doğru cevap oluşturulur

---

### 🧩 RAG bileşenleri

1. **Embedding modeli**

   * Metni sayısal vektöre çevirir

2. **Vector Database**

   * FAISS
   * Pinecone

3. **Retriever**

   * En alakalı parçaları bulur

4. **LLM**

   * Cevabı üretir

---

### 🔥 Neden RAG kullanılır?

* Güncel bilgi eklemek için
* Şirket verisi kullanmak için
* Halüsinasyonu azaltmak için
* Özel dokümanlarla chatbot yapmak için

---

# ⚖️ LLM vs RAG

| LLM                   | RAG                      |
| --------------------- | ------------------------ |
| Sadece model bilgisi  | Harici bilgi + model     |
| Güncel değil olabilir | Güncel veri kullanabilir |
| Genel cevaplar        | Özel veriyle cevap       |

---

# 🚀 En basit düşünce

* **LLM = beyin**
* **RAG = internet / kitaplık**
* İkisi birlikte = akıllı asistan

---

# 💡 Senin öğrenme yolun için kritik

Sen LangChain öğreniyorsun ya:

👉 %80 LLM
👉 %20 RAG
👉 sonra Agent + Tools

---

İstersen sana bir sonraki adımda:

👉 “LangChain ile sıfırdan RAG sistemi (adım adım proje)” kurdurabilirim.
