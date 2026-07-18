# Workshop „RAG Advanced" — Hands-on mit Notebooks

**WDSKI23A · DHBW Mannheim · Gruppenleistung Workshop (80 %)**

Ihr baut in vier Jupyter-Notebooks Schritt für Schritt die RAG-Pipeline der fiktiven
**NordLicht Logistik GmbH** aus — von naivem Vektor-Retrieval bis zur Advanced-Pipeline
mit Hybrid Search, Reciprocal Rank Fusion, Cross-Encoder Reranking, Metadaten-Filter
und einer Evaluation auf einem Gold-Testset.

**Höhepunkt:** Eine Frage, bei der selbst die voll ausgebaute Pipeline selbstbewusst
die *falsche* Antwort gibt — und was das über Relevanz vs. Gültigkeit lehrt.

## 💸 Kostenlos-Garantie

Alle Teilnehmenden können mitmachen, **ohne irgendetwas zu kaufen**:

- Nur Open-Source-Modelle von Hugging Face (Download ohne Account möglich):
  `paraphrase-multilingual-MiniLM-L12-v2` (Bi-Encoder) und
  `cross-encoder/mmarco-mMiniLMv2-L12-H384-v1` (Reranker), zusammen ca. 1 GB.
- Keine API-Keys, keine Kreditkarte, keine Registrierung bei LLM-Anbietern.
- Die Generierung ist bewusst deterministisch simuliert (Satz-Extraktion) — der
  „erweiterte Prompt" für ein echtes LLM wird trotzdem gezeigt und erklärt.
- Läuft komplett auf CPU. Google Colab (kostenlos, nur Google-Konto nötig) **oder**
  lokal mit Python ≥ 3.10.

## 🚀 Setup

### Variante A · Google Colab (empfohlen für Teilnehmende)

1. **Einmalig durch die Moderation:** Dieses Repository öffentlich auf GitHub hochladen
   und in allen vier Notebooks in der Setup-Zelle den Platzhalter `DEIN-GITHUB-NAME`
   in `DATA_URL` ersetzen (Suchen & Ersetzen, 1 Minute).
2. Teilnehmende öffnen die Notebooks direkt in Colab:
   `https://colab.research.google.com/github/DEIN-GITHUB-NAME/rag-advanced-workshop/blob/main/notebooks/01_naive_rag.ipynb`
   (analog für 02–04). Die Daten lädt die Setup-Zelle automatisch von GitHub.
3. Alternativ ohne GitHub: Notebook-Dateien + `data/`-Ordner in Colab hochladen.

### Variante B · Lokal

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab                      # dann notebooks/01_naive_rag.ipynb öffnen
```

Die Daten liegen unter `data/` und werden automatisch gefunden. Beim ersten Lauf
werden die beiden Modelle heruntergeladen (danach im Cache).

## 📁 Struktur

```
data/          nordlicht_corpus.json (12 Dokumente) · gold_testset.json (15 Fragen)
notebooks/     Teilnehmer-Notebooks 01–04 (Übungen mit TODO + Selbsttests)
loesungen/     Musterlösungen zu 01–03 (Notebook 04 ist eine Demo ohne Übung)
src_build/     Jupytext-Quellen, build_notebooks.py, smoke_test.py
```

## 🗺️ Ablauf & Übungen

| Notebook | Inhalt | Übung | ⏱️ |
|---|---|---|---|
| 01 · Naive RAG | Chunking → Embeddings → Vektorsuche → Antwort; Stresstest | Ü1: Kosinus-Ähnlichkeit + Top-k-Suche | ~20 min |
| 02 · Hybrid Search | BM25, Duell der Ranglisten, RRF | Ü2: RRF implementieren (Worked Example aus VL 3 als Selbsttest) | ~20 min |
| 03 · Reranking & Metadaten | Cross-Encoder, 🚨 die Homeoffice-Falle, der Fix | Ü3: Reranking · Ü4: Metadaten-Filter | ~25 min |
| 04 · Evaluation | Hit@3 & MRR über 5 Ausbaustufen, Chart, RAGAS-Einordnung | Demo | ~10 min |

Jede Übung hat eine ✅-Selbsttest-Zelle — läuft sie fehlerfrei, ist die Übung gelöst.

## ✅ Abdeckung der Workshop-Anforderungen (Kick-off, VL 0)

- **Konzept + Unternehmenskontext (~30 min):** Foliensatz; durchgängiger Use Case
  NordLicht Logistik (internes Wissen für Kundenservice & HR).
- **Hands-on (~60–75 min, „Mitmach-Teil"):** Notebooks 01–03 mit vier Übungen und
  Selbsttests; Notebook 04 als Live-Demo. Leitet die drei Kick-off-Leitfragen direkt her
  (Warum scheitert naives RAG? Was bringen Hybrid Search & Reranking? Welche
  Architekturentscheidung hat den größten Hebel? → Antwort: gemessen in NB 04).
- **Reflexion & Q&A (~15–20 min):** Leitfragen und vorbereitete Antworten im
  `MODERATIONSLEITFADEN.md`.
- **Lieferobjekte:** Foliensatz + dieser lauffähige Use Case (Abgabe 22.07., 22 Uhr).
- **Stack-Bezug:** BM25 + Vektorsuche (Hybrid), Cross-Encoder Reranking, Evaluation
  in RAGAS-Logik — bewusst ohne pgvector/LLM-Judge, damit alles kostenlos und in
  2 Minuten Setup für den ganzen Kurs läuft (Begründung in NB 04 und im Leitfaden).

## 🧪 Qualitätssicherung

`python src_build/smoke_test.py` prüft alle modellfreien Mechaniken (21 Checks:
Datenkonsistenz, BM25-Lehr-Momente inkl. Falle, RRF, Antwort-Extraktion, Metriken).
Die modellabhängigen Pfade einmal komplett durchlaufen lassen — Checkliste
„Generalprobe" im Moderationsleitfaden.
