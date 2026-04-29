# 🍽️ La Mia Cucina — Manuale & Ricettario

App web per gestire ricette e manuali di cucina, filtrabili per libro e ingrediente. Deploy diretto su Vercel o GitHub Pages — **zero dipendenze, un solo file HTML**.

## 🚀 Deploy rapido

### Vercel (consigliato)
1. Fai fork di questo repo
2. Vai su [vercel.com](https://vercel.com) → New Project → importa il repo
3. Nessuna configurazione necessaria — Vercel rileva il file `index.html`

### GitHub Pages
1. `Settings → Pages → Source: Deploy from branch → main / (root)`
2. Il sito va live su `https://<username>.github.io/<repo-name>`

---

## 📂 Struttura

```
cucina-app/
├── index.html       ← tutta l'app (HTML + CSS + JS inline)
├── README.md
└── data/            ← cartella per i tuoi PDF/appunti originali (non caricati nel sito)
    └── .gitkeep
```

---

## ✏️ Come aggiungere ricette e manuali

Apri `index.html` e trova il blocco `// ═══════════════ DATI ═══════════`.

### Aggiungere un libro
```js
var BOOKS = [
  // ...
  { id:"id-univoco", label:"Nome Autore · Titolo Libro", color:"#1a1000", icon:"📗" },
];
```

### Aggiungere una ricetta
```js
{
  id: 99,              // numero univoco
  type: "ricetta",
  title: "Nome Piatto",
  book: "id-libro",    // deve corrispondere a un id in BOOKS
  category: "Primi",   // Primi | Secondi | Zuppe | Uova | Dolci | ecc.
  tags: ["pasta", "pomodoro", "aglio"],   // ingredienti chiave per il filtro
  ingredients: [
    "320 g pasta",
    "200 g pomodori",
  ],
  time: "30 min",
  difficulty: "Facile",  // Facile | Media | Alta
  desc: "Descrizione breve del piatto…",
  steps: [
    "Primo passaggio.",
    "Secondo passaggio.",
  ],
  portions: 4,
},
```

### Aggiungere un manuale / tecnica
```js
{
  id: 200,
  type: "manuale",
  title: "Titolo Tecnica",
  book: "id-libro",
  category: "Tecniche Base",
  tags: ["burro", "farina"],
  desc: "Descrizione generale della tecnica…",
  sections: [
    { heading: "Titolo sezione", body: "Testo spiegazione…" },
    { heading: "Altra sezione", body: "Altro testo…" },
  ],
},
```

---

## 🎨 Temi disponibili

| Tema | Aspetto |
|------|---------|
| `t-crema` | Giorno caldo, avorio e oro (default) |
| `t-ebano` | Dark profondo, oro brillante |
| `t-bordeaux` | Dark rosso, rame |
| `t-ottanio` | Dark verde petrolio, acqua |
| `t-carta` | Carta da pacco, vintage |

Il tema scelto viene salvato in `localStorage` e ricordato ad ogni visita.

---

## 📖 Libri previsti

- [ ] Escoffier — Le Guide Culinaire
- [ ] Artusi — La Scienza in Cucina e l'Arte di Mangiar Bene
- [ ] Robuchon — Tutto Robuchon
- [ ] Appunti personali di cucina

---

## 📝 Note tecniche

- **Nessun framework**, nessun bundler, nessuna dipendenza npm
- Fonts: Cormorant Garamond + Cormorant SC + DM Sans (Google Fonts)
- Dati in `localStorage` (tema) — le ricette sono nel codice sorgente
- Compatibile con tutti i browser moderni e mobile

---

*Progetto personale · Aggiungere i contenuti dai libri rispettando il copyright — uso privato.*
