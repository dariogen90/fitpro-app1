# 💪 FitPro — Deploy su Vercel (5 minuti)

---

## Cosa ti serve
- Account **Vercel** gratuito → https://vercel.com (login con Google/GitHub)
- **API Key Anthropic** → https://console.anthropic.com (nuovi account: $5 crediti gratuiti)

---

## Passo 1 — Ottieni la API Key Anthropic

1. Vai su **https://console.anthropic.com**
2. Login / Registrati
3. Menu sinistra → **API Keys** → **Create Key**
4. Dai un nome (es. "FitPro") → **Create Key**
5. **Copia subito la chiave** (inizia con `sk-ant-...`) — non la potrai rivedere dopo

---

## Passo 2 — Carica su Vercel

**Metodo A — Drag & Drop (più semplice):**

1. Vai su **https://vercel.com/new**
2. Clicca **Browse** e seleziona la cartella `fitpro-deploy` (questo ZIP estratto)
3. Vercel rileva tutto automaticamente → clicca **Deploy**
4. Aspetta ~30 secondi ✅

**Metodo B — CLI:**
```bash
npm install -g vercel
cd fitpro-deploy
vercel
```

---

## Passo 3 — Aggiungi la API Key al server

1. Dashboard Vercel → clicca sul progetto **fitpro**
2. **Settings** → **Environment Variables** → **Add New**
3. Inserisci:
   - **Key:** `ANTHROPIC_API_KEY`
   - **Value:** `sk-ant-la-tua-chiave-qui`
4. Clicca **Save**
5. **Deployments** → ⋯ → **Redeploy** (importante!)

---

## Passo 4 — Installa su Android

1. Apri l'URL Vercel in **Chrome** (es. `https://fitpro-xyz.vercel.app`)
2. Menu **⋮** → **Aggiungi a schermata Home**
3. Installata! 🎉

---

## Test connessione

1. Apri l'app → tab **Impostazioni**
2. Tocca **Testa connessione AI**
3. Dovresti vedere: ✅ Connessione OK

---

## Problemi comuni

| Problema | Soluzione |
|----------|-----------|
| "500 API key non configurata" | Aggiungi `ANTHROPIC_API_KEY` nelle variabili ambiente e fai Redeploy |
| "401 Unauthorized" | La API key è sbagliata — verifica su console.anthropic.com |
| L'app non si installa su Android | Usa Chrome, deve essere su HTTPS (URL Vercel) |

---

## Costi

Vercel Hobby = **gratuito**. Anthropic API = ~**$0.01–0.05** per piano generato.
