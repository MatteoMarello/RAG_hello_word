# 🚀 RAG Hello World - Il Tuo Primo Sistema di Q&A Intelligente

## 📋 Contenuto del Progetto

Questo progetto contiene tutto il necessario per creare il tuo primo sistema RAG (Retrieval-Augmented Generation) funzionante:

```
rag_hello_world/
├── rag_hello_world.py      # 🎯 Script base - INIZIA DA QUI
├── rag_advanced.py          # 🔥 Versione avanzata con ottimizzazioni
├── GUIDA_RAG.md             # 📖 Guida completa (LEGGI QUESTO)
├── requirements.txt         # 📦 Dipendenze Python
├── .env.example             # 🔑 Template configurazione
└── documenti/               # 📁 Metti i tuoi PDF qui
```

---

## 🎯 Quick Start (5 minuti)

### 1. Setup Ambiente

```bash
# Clona o scarica i file in una cartella
cd rag_hello_world

# Crea virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# oppure: venv\Scripts\activate  # Windows

# Installa dipendenze
pip install -r requirements.txt
```

### 2. Configura API Key

```bash
# Opzione A: Export (consigliata)
export OPENAI_API_KEY="sk-proj-tuachiaveAPIqui"

# Opzione B: File .env
cp .env.example .env
# Poi modifica .env e inserisci la tua key
```

### 3. Aggiungi PDF

```bash
# Copia i tuoi PDF nella cartella documenti/
cp /path/to/tuoi/pdf/*.pdf documenti/
```

### 4. Esegui!

```bash
# Versione base (consigliata per iniziare)
python rag_hello_world.py

# Versione avanzata (con cache e monitoring)
python rag_advanced.py
```

---

## 🧠 Cos'è un RAG? (Spiegazione Semplice)

### Il Problema

ChatGPT sa molte cose, ma:
- Non sa NULLA sui TUOI documenti privati
- Non può leggere i tuoi PDF, contratti, manuali
- Se "allucina", inventa informazioni sbagliate

### La Soluzione: RAG

RAG = **R**etrieval + **A**ugmented + **G**eneration

```
I TUOI PDF
    ↓
[Dividi in pezzi] ← Chunks di ~1000 caratteri
    ↓
[Trasforma in numeri] ← Embeddings (vettori che rappresentano il significato)
    ↓
[Salva in database] ← Vector DB (Chroma)
    ↓
QUANDO FAI UNA DOMANDA:
    ↓
[Cerca pezzi rilevanti] ← Similarity Search
    ↓
[Passa a ChatGPT insieme alla domanda] ← Augmented Context
    ↓
RISPOSTA BASATA SUI TUOI DATI ✅
```

### Esempio Pratico

**Senza RAG:**
```
Tu: "Quanto costa il servizio per 5 furgoni?"
ChatGPT: "Non ho informazioni sui tuoi prezzi specifici."
```

**Con RAG:**
```
Tu: "Quanto costa il servizio per 5 furgoni?"

Sistema RAG:
1. Cerca "costo 5 furgoni" nei tuoi PDF
2. Trova: "€199 base + €30 per furgone extra"
3. Trova: "Cliente con 5 furgoni: €319/mese"
4. Passa questi pezzi a ChatGPT

ChatGPT: "Per un cliente con 5 furgoni, il costo è €319/mese, 
         calcolato come €199 (base) + 4×€30 (furgoni extra)."
         
         [Fonte: RAG_CALDAIE_piano.pdf, pagina 7]
```

---

## 📊 Come Funziona il Codice

### Fase 1: Caricamento (Load)

```python
loader = PyPDFLoader("documento.pdf")
documents = loader.load()  # Legge il PDF, ogni pagina = 1 documento
```

### Fase 2: Chunking (Split)

```python
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,      # Ogni pezzo max 1000 caratteri
    chunk_overlap=200     # 200 caratteri sovrapposti
)
chunks = splitter.split_documents(documents)
```

**Esempio:**
```
Documento originale (2000 caratteri):
"La caldaia Baxi Luna 3 ha un sensore di temperatura. 
Il sensore si trova nella camera di combustione..."

Diventa:

Chunk 1: "La caldaia Baxi Luna 3 ha un sensore..."
Chunk 2: "...sensore si trova nella camera di combustione..." ← overlap
```

### Fase 3: Embeddings (Vettorizzazione)

```python
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
vectorstore = Chroma.from_documents(chunks, embeddings)
```

**Cosa succede:**
- Ogni chunk viene trasformato in un vettore di 1536 numeri
- Questi numeri rappresentano il "significato" del testo
- Chunks con significato simile hanno vettori simili

**Esempio visivo (semplificato):**
```
"Guasto caldaia"      → [0.8, 0.2, 0.1] 
"Caldaia rotta"       → [0.79, 0.21, 0.12] ← Molto simile!
"Pizza margherita"    → [0.1, 0.9, 0.3]    ← Molto diverso
```

### Fase 4: Retrieval (Ricerca)

```python
retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
```

Quando fai una domanda:
1. La domanda viene trasformata in vettore
2. Il sistema cerca i 3 chunks con vettori più simili
3. Questi chunks vengono recuperati

### Fase 5: Generation (Risposta)

```python
qa_chain = RetrievalQA.from_chain_type(llm=ChatGPT, retriever=retriever)
response = qa_chain.invoke({"query": "La mia domanda"})
```

Il sistema costruisce questo prompt per ChatGPT:
```
Contesto:
[Chunk 1]: ...testo rilevante...
[Chunk 2]: ...altro testo rilevante...
[Chunk 3]: ...altro testo rilevante...

Domanda: La mia domanda

Rispondi usando SOLO il contesto fornito.
```

---

## 💡 Concetti Chiave da Capire

### 1. Perché Dividere in Chunks?

**Problema:** ChatGPT ha un limite di ~100K token (parole). Un PDF può averne milioni.

**Soluzione:** Dividi in pezzi piccoli (~1000 caratteri). Così:
- Invii solo i pezzi rilevanti (non tutto il PDF)
- Risparmi token (= risparmi soldi)
- Risposte più precise

### 2. Cosa Sono gli Embeddings?

**Analogia:** È come dare "coordinate geografiche" alle parole.

Parole simili → Coordinate vicine:
- "Roma" e "Italia" → Vicine
- "Roma" e "Pizza" → Più lontane
- "Roma" e "Quantum Physics" → Molto lontane

**In pratica:**
```python
text_embedding_3_small trasforma:
"Errore caldaia" → [0.234, -0.891, 0.456, ..., 0.123] (1536 numeri)
```

Questi numeri "capturano" il significato. Il modello sa che:
- "errore caldaia" è simile a "guasto caldaia"
- ma diverso da "pizza napoletana"

### 3. Perché Chroma (Vector Database)?

**Problema:** Hai 1000 chunks. Come trovi velocemente i 3 più rilevanti?

**Soluzione Naive (lenta):**
```python
for chunk in tutti_i_chunks:  # 1000 iterazioni
    similarity = calcola_distanza(domanda, chunk)
```

**Soluzione Chroma (veloce):**
- Usa algoritmi di ricerca approssimata (HNSW)
- Trova i top-k in millisecondi anche con milioni di chunks

### 4. Overlap nei Chunks: Perché?

**Senza overlap:**
```
Chunk 1: "La caldaia ha un sensore di temp"
Chunk 2: "eratura nella camera di combustione"
```
→ Informazione spezzata! 🚫

**Con overlap (200 caratteri):**
```
Chunk 1: "La caldaia ha un sensore di temperatura..."
Chunk 2: "...di temperatura nella camera di combustione..." 
```
→ Contesto preservato! ✅

---

## 📈 Costi e Performance

### Costi OpenAI (Febbraio 2024)

**Embeddings (text-embedding-3-small):**
- $0.02 per 1 milione di token
- 1 PDF (20 pagine) ≈ 50K token → $0.001

**GPT-4o-mini:**
- Input: $0.15 per 1M token
- Output: $0.60 per 1M token
- 1 query (3 chunks + risposta) ≈ 2K token → $0.001

**Budget Realistico:**
- Setup (indicizza 50 PDF): ~$0.10
- 100 query di test: ~$0.10
- Produzione (1000 query/mese): ~$1-2

### Performance

**Velocità:**
- Setup database (50 PDF): ~2-5 minuti
- Query singola: ~2-4 secondi
- Cache hit: <100ms

**Qualità:**
- Dipende da: chunk_size, retrieval_k, prompt template
- Test su dati reali: ~85-95% accuracy
- False positives gestibili con "confidence score"

---

## 🎓 Per il Tuo Progetto RAG CALDAIE

### Architettura Consigliata

```
┌─────────────────┐
│  WhatsApp Bot   │ ← Interfaccia tecnico
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  FastAPI Backend│ ← Il tuo server Python
└────────┬────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌───────┐  ┌──────────┐
│ Chroma│  │ OpenAI   │
│ Vector│  │ GPT-4o   │
│  DB   │  │ mini API │
└───────┘  └──────────┘
```

### Step di Sviluppo (4 settimane)

**Week 1 - Hello World (QUI SEI ORA):**
- ✅ RAG base funzionante
- ✅ Test con PDF locali
- ✅ Comprensione architettura

**Week 2 - API Backend:**
```python
# FastAPI endpoint
@app.post("/api/ask")
def ask_rag(question: str):
    response = rag.ask(question)
    return {"answer": response["result"]}
```

**Week 3 - WhatsApp Integration:**
```python
from twilio.twiml.messaging_response import MessagingResponse

@app.post("/whatsapp")
def whatsapp_webhook(Body: str):
    # Body = messaggio tecnico
    answer = rag.ask(Body)
    
    # Invia risposta su WhatsApp
    response = MessagingResponse()
    response.message(answer["result"])
    return str(response)
```

**Week 4 - Dashboard & Deploy:**
- React frontend per upload PDF
- Deploy su Render/Hetzner
- Monitoring e logging

### Features da Aggiungere

1. **Metadata Filtering:**
```python
# Cerca solo in manuali caldaie
retriever = vectorstore.as_retriever(
    search_kwargs={
        "k": 3,
        "filter": {"doc_type": "manuale", "brand": "Baxi"}
    }
)
```

2. **Conversational Memory:**
```python
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory()
# Il bot ricorda le ultime 5 domande del tecnico
```

3. **Multi-Source Citation:**
```python
# Risposta con link diretti
"Codice E04 = Mancata accensione.
Vedi: manuale_baxi_luna3.pdf pagina 42, sezione Troubleshooting"
```

---

## 🔧 Troubleshooting

### "ImportError: No module named 'langchain'"

```bash
# Sei nel virtual environment?
which python  # Deve mostrare ./venv/bin/python

# Reinstalla
pip install -r requirements.txt
```

### "OpenAI API Key not found"

```bash
# Verifica
echo $OPENAI_API_KEY

# Se vuoto, esporta
export OPENAI_API_KEY="sk-..."
```

### "Risposte vaghe o sbagliate"

**Causa:** Chunks troppo piccoli o retrieval_k troppo basso.

**Fix:**
```python
rag = SimpleRAG(
    chunk_size=1500,     # Aumenta
    chunk_overlap=300,   # Aumenta
    retrieval_k=5        # Aumenta
)
```

### "Costi troppo alti"

**Fix:**
```python
# Usa modello più piccolo
embeddings = OpenAIEmbeddings(model="text-embedding-3-small")  # ✓
# invece di:
embeddings = OpenAIEmbeddings(model="text-embedding-3-large")   # ✗

# Usa GPT-4o-mini invece di GPT-4
llm = ChatOpenAI(model="gpt-4o-mini")  # ✓
```

---

## 📚 Risorse per Approfondire

### Documentazione Ufficiale
- [LangChain Docs](https://python.langchain.com/docs/)
- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [Chroma Database](https://docs.trychroma.com/)

### Tutorial Video
- [RAG from Scratch - Greg Kamradt](https://www.youtube.com/watch?v=sVcwVQRHIc8)
- [LangChain RAG Tutorial](https://www.youtube.com/results?search_query=langchain+rag+tutorial)

### Corsi Correlati (dal tuo piano di studi)
- **Applied Data Science Project**: Implementazione pratica
- **Fundamentals of AI**: Teoria NLP e embeddings
- **Decision Making and Optimization**: Algoritmi per routing

### Community
- [LangChain Discord](https://discord.gg/langchain)
- [r/LangChain](https://reddit.com/r/LangChain)

---

## ✅ Prossimi Passi

1. **✅ FATTO: Capisci come funziona**
   - Hai il codice base funzionante
   - Sai cos'è un RAG
   
2. **📝 ORA: Testa con i tuoi PDF**
   ```bash
   cp /path/to/manuali_caldaie/*.pdf documenti/
   python rag_hello_world.py
   ```

3. **🔄 PROSSIMO: Ottimizza**
   - Sperimenta con chunk_size
   - Testa diverse domande
   - Misura accuracy manualmente

4. **🚀 SETTIMANA 2: API Backend**
   - Crea FastAPI app
   - Endpoint `/api/ask`
   - Test con Postman

5. **📱 SETTIMANA 3: WhatsApp**
   - Integra Twilio/WhatsApp Business API
   - Webhook per messaggi
   - Test sul campo

---

## 🎯 Ricorda

> "Il miglior modo per imparare il RAG è **usarlo**. 
> Non serve capire tutti i dettagli matematici degli embeddings.
> Serve capire QUANDO e COME usarlo per risolvere problemi reali."

**Il tuo obiettivo:** Entro 4 settimane, un tecnico sul campo deve poter chiedere su WhatsApp "Codice E04 Baxi Luna?" e ricevere la risposta giusta in 3 secondi.

Tutto il resto è implementazione. 🚀

---

## 📞 Supporto

Se hai domande o problemi:

1. Rileggi la GUIDA_RAG.md (ha spiegazioni dettagliate)
2. Controlla Troubleshooting in questo README
3. Cerca su Google: "langchain [tuo errore]"
4. Chiedi su LangChain Discord

**Buon coding! 💻**
