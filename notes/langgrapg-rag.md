Bu üç teknolojiyi bir şirketteki roller gibi düşünebilirsin:

| Teknoloji     | Görevi                                                     |
| ------------- | ---------------------------------------------------------- |
| **LangChain** | LLM uygulamasını kurar                                     |
| **LangGraph** | AI Agent'ın nasıl düşüneceğini ve karar vereceğini yönetir |
| **LangSmith** | Sistemi izler, test eder ve hata ayıklar                   |

---

# 1. LangChain Nedir?

LangChain, LLM'lerle uygulama geliştirmek için kullanılan framework'tür.

Örneğin kullanıcı:

> "İstanbul'un nüfusu nedir?"

diye sordu.

LangChain şunları yapabilir:

```text
Kullanıcı Sorusu
      ↓
Prompt Oluştur
      ↓
LLM'e Gönder
      ↓
Cevabı Al
      ↓
Kullanıcıya Göster
```

Bunun yanında:

* RAG sistemleri
* Doküman okuma
* PDF analiz
* Veritabanı sorgulama
* Tool kullanımı

gibi işleri de yönetir.

Python örneği:

```python
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(
    model="gemini-2.5-pro"
)

response = llm.invoke(
    "Türkiye'nin başkenti nedir?"
)

print(response.content)
```

---

# 2. LangGraph Nedir?

LangGraph, LangChain'in üzerine kurulmuş Agent framework'üdür.

Bir AI Agent'ın:

* Ne zaman düşüneceğini
* Ne zaman araç kullanacağını
* Ne zaman internette arama yapacağını
* Ne zaman cevap vereceğini

belirler.

Normal LangChain:

```text
Soru
 ↓
LLM
 ↓
Cevap
```

LangGraph:

```text
Soru
 ↓
Düşün
 ↓
Araç Kullan
 ↓
Bilgi Topla
 ↓
Tekrar Düşün
 ↓
Cevap Ver
```

Örneğin:

> "İstanbul'dan Berlin'e en ucuz uçuşu bul"

sorusu geldi.

Agent:

1. Soruyu analiz eder.
2. Uçuş API'sine gider.
3. Sonuçları toplar.
4. Karşılaştırır.
5. En uygun seçeneği sunar.

Bu akışı LangGraph yönetir.

---

# 3. LangSmith Nedir?

LangSmith geliştirici aracıdır.

Kod yazmaz.

Agent geliştirmez.

Ama sistemin içinde neler olduğunu gösterir.

Örneğin chatbot yanlış cevap verdi:

```text
Türkiye'nin başkenti?
↓
İstanbul
```

LangSmith ile görürsün:

```text
Kullanıcı Sorusu
      ↓
Retriever
      ↓
Vector Database
      ↓
Prompt
      ↓
Gemini
      ↓
Output
```

ve hangi aşamada hata olduğunu bulursun.

---

## Basit Benzetme

Bir araba düşün:

### LangChain

Motor.

Arabayı çalıştırır.

### LangGraph

Şoför.

Nereye gidileceğine karar verir.

### LangSmith

Gösterge paneli ve servis bilgisayarı.

Sorun varsa gösterir.

---

## Günümüzde AI Geliştiricilerinin Öğrenme Sırası

1. Python
2. LLM Temelleri
3. Prompt Engineering
4. LangChain
5. RAG
6. Vector Database

   * Chroma
   * FAISS
   * Pinecone
7. LangSmith
8. LangGraph
9. MCP (Model Context Protocol)
10. AI Agent geliştirme

Senin gibi zaten React, Node.js ve yazılım geliştirme geçmişi olan biri için kritik eşik genellikle **LangChain + RAG** öğrenmektir. Bunları öğrendikten sonra LangGraph ve LangSmith çok daha anlamlı hale gelir. En çok talep gören projeler de şu anda "PDF ile konuşan chatbot", "şirket içi bilgi asistanı" ve "AI Agent" türü uygulamalardır.
