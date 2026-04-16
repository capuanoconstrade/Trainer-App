# Trainer App - Vicie

App personalizzata per tracking nutrizionale, digiuno intermittente e palestra.

## Come metterla online (guida passo-passo)

### Step 1: Crea repository su GitHub

1. Vai su https://github.com/new
2. Nome: `trainer-app` (o quello che preferisci)
3. Lascialo **Public** (Vercel free funziona anche con private ma è piu semplice public)
4. NON spuntare "Add README" (ne abbiamo gia uno)
5. Click "Create repository"

### Step 2: Carica i file

Dalla pagina del repo appena creato, clicca "uploading an existing file" e carica TUTTO il contenuto di questa cartella, oppure usa Git da terminale:

```bash
cd percorso/alla/cartella
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/TUO_USERNAME/trainer-app.git
git push -u origin main
```

### Step 3: Deploy su Vercel

1. Vai su https://vercel.com e fai login con GitHub
2. Click "Add New..." → "Project"
3. Importa il repo `trainer-app`
4. Lascia tutte le impostazioni di default (Vercel rileva Vite automaticamente)
5. Click "Deploy"

Dopo 1-2 minuti avrai un URL tipo `trainer-app-xxx.vercel.app`.

### Step 4: Aggiungi alla home del telefono

1. Apri l'URL dal browser del telefono (Chrome su Android)
2. Menu (tre puntini) → "Aggiungi a schermata Home"
3. L'icona appare sulla home come un'app normale

### Aggiornamenti futuri

Modifichi un file su GitHub (puoi anche dalla UI web), Vercel ridepliega in automatico in 1 minuto. Ricarichi l'app sul telefono e vedi le modifiche.

## Dati

Tutti i dati sono salvati in **localStorage** sul browser del tuo telefono. Non vanno da nessuna parte, restano solo sul tuo dispositivo. Se cancelli la cronologia del browser, perdi i dati.

## Sviluppo locale (opzionale)

Se vuoi provarla sul tuo PC:

```bash
npm install
npm run dev
```

Apri http://localhost:5173
