# Server-basert Chatbot med Gemma (EXPO-konsept)

Dette dokumentet beskriver arkitekturen, serverkonfigurasjonen på Ubuntu (`192.168.4.20`) og kildekoden for en interaktiv **bachelor-chatbot**. Chatboten lar EXPO-besøkende skanne en QR-kode for å chatte direkte med oppgaven deres.

---

## 1. Systemarkitektur

For at besøkende skal kunne bruke sin egen mobil, kjører chatboten på en server fremfor lokalt på Mac-en:

```mermaid
graph TD
    Mobil[Besøkendes Mobil] -- HTTPS / QR-kode --> WebClient[Web-grensesnitt / index.html]
    WebClient -- API forespørsel --> Nginx[Nginx Reverse Proxy / SSL]
    Nginx -- Lokalt rute (Port 11434) --> Ollama[Ollama Server]
    Ollama -- LLM-kjøring --> Gemma[Gemma 2:2b / 9b]
```

*   **Ollama (LLM Engine):** Kjører lokalt på Ubuntu-serveren.
*   **Nginx (Reverse Proxy):** Håndterer HTTPS-forespørsler (kryptering), som er et krav for at moderne nettlesere på mobiler skal tillate kommunikasjon med API-et uten å utløse "Mixed Content"-feil.

---

## 2. Serveroppsett på Ubuntu (`192.168.4.20`)

Følg disse stegene for å klargjøre serveren din:

### Steg 1: Installer Ollama
Kjør installasjonsskriptet for Linux:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Steg 2: Konfigurer nettverk og CORS-tilgang
Ollama må konfigureres til å lytte på alle nettverksgrensesnitt (`0.0.0.0`) og godta forespørsler fra eksterne nettsider (CORS).

1. Opprett en systemd-override-fil for Ollama:
   ```bash
   sudo systemctl edit ollama.service
   ```
2. Lim inn følgende linjer i editoren (mellom de markerte kommentarene):
   ```ini
   [Service]
   Environment="OLLAMA_HOST=0.0.0.0"
   Environment="OLLAMA_ORIGINS=*"
   ```
3. Lagre og lukk filen.
4. Start Ollama-tjenesten på nytt:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl restart ollama
   ```

### Steg 3: Last ned modellen
Vi anbefaler **`gemma2:2b`** (eller tilsvarende lettvektsmodell) om serveren kjører på CPU. Den er rask og krever lite ressurser:
```bash
ollama run gemma2:2b
```
*(Skriv `/bye` for å gå ut av chatten når nedlastingen er ferdig. Modellen kjører nå som en bakgrunnstjeneste).*

---

## 3. Web-klient (HTML/JS med innsatt bachelor-kontekst)

Nedenfor er kildekoden for nettsiden. Den er designet i samme mørke glassmorfiske stil som de andre EXPO-verktøyene dine. 

Modellen blir matet med et **System-prompt** ved hver samtale, noe som tvinger den til å svare som en ekspert på akkurat deres oppgave:

```html
<!DOCTYPE html>
<html lang="no">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bachelor-Chatbot — B26-ITK11</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Outfit', sans-serif;
            background-color: #0b0c10;
        }
        .glass {
            background: rgba(255, 255, 255, 0.02);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: transparent; }
        ::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.1); border-radius: 10px; }
    </style>
</head>
<body class="text-slate-100 min-h-screen flex flex-col justify-between p-4 md:p-6">

    <div class="max-w-3xl w-full mx-auto flex flex-col h-[90vh] glass rounded-[2.5rem] p-6 shadow-2xl">
        <!-- Chat Header -->
        <header class="flex justify-between items-center pb-4 border-b border-white/10 mb-4">
            <div class="flex items-center gap-3">
                <div class="bg-blue-600/20 border border-blue-500/30 text-blue-400 w-10 h-10 rounded-xl flex items-center justify-center font-bold text-lg">
                    🤖
                </div>
                <div>
                    <h1 class="font-extrabold text-sm uppercase tracking-wider">Oppgave-Assistant</h1>
                    <p class="text-[10px] text-slate-500 font-semibold uppercase">Drevet av Gemma 2 lokalt</p>
                </div>
            </div>
            <span class="text-[9px] font-black uppercase tracking-widest bg-emerald-500/10 text-emerald-400 border border-emerald-500/20 px-3 py-1 rounded-full">
                B26-ITK11
            </span>
        </header>

        <!-- Message History Container -->
        <div id="chat-box" class="flex-grow overflow-y-auto space-y-4 mb-4 pr-2 text-sm">
            <!-- Bot Welcome Message -->
            <div class="flex justify-start">
                <div class="max-w-[85%] bg-white/5 border border-white/5 rounded-2xl rounded-tl-none p-4 text-slate-200 leading-relaxed">
                    Hei! Jeg er en AI-assistent programmert med innholdet fra bacheloroppgaven til Line, Olav-Marius og Ludvig. 
                    <br><br>
                    Spør meg om hva som helst angående Europris' ERP-migrering, kostnadsprofiler, eller de strategiske anbefalingene!
                </div>
            </div>
        </div>

        <!-- Bot Typing Indicator (Hidden by default) -->
        <div id="typing-indicator" class="hidden flex justify-start mb-4">
            <div class="bg-white/5 border border-white/5 rounded-2xl rounded-tl-none px-4 py-3 text-slate-400 text-xs italic tracking-wider flex items-center gap-2">
                <span class="animate-bounce">●</span><span class="animate-bounce delay-75">●</span><span class="animate-bounce delay-150">●</span>
                Tenker...
            </div>
        </div>

        <!-- Chat Input Form -->
        <form onsubmit="sendMessage(event)" class="flex gap-2">
            <input type="text" id="user-input" required placeholder="Spør om oppgaven... (f.eks. 'Hva er konklusjonen?')" 
                   class="flex-grow bg-slate-950 border border-white/10 rounded-2xl px-5 py-3.5 text-slate-200 placeholder-slate-600 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-all text-sm">
            <button type="submit" class="bg-blue-600 hover:bg-blue-500 text-white font-bold px-6 rounded-2xl transition-colors text-sm">
                Send
            </button>
        </form>
    </div>

    <!-- Script med oppgavekontekst -->
    <script>
        // ERSTATT MED DIN SERVERS IP ELLER DOMENE (f.eks. 'https://dinserver.no/api')
        const SERVER_URL = 'http://192.168.4.20:11434/api/chat';

        // Dette er system-prompter som gir modellen rollen og kunnskapen fra rapporten deres (CAG)
        const SYSTEM_PROMPT = `
        Du er en faglig ekspert og presentasjons-assistent for bacheloroppgaven "BA26-IKT11".
        Dine skapere er Line Henriksen, Olav M. S. Liljeberg, og Ludvig V. A. Uteng fra Høgskolen i Østfold (2026).
        Oppgavens oppdragsgiver er Europris ASA.

        Her er faktaene du må basere alle svarene dine på:
        1. PROBLEMSTILLING: "Vil det være strategisk hensiktsmessig for Europris å migrere Infor M3 fra on-premise til cloud?"
        2. KONKLUSJON: Ja, det er hensiktsmessig og strategisk nødvendig for å sikre nordisk skalering (særlig etter oppkjøpet av ÖoB i Sverige) og redusere teknisk gjeld.
        3. DAGENS APPLIKASJONSPORTEFØLJE:
           - Infor M3 versjon 13.4 kjører on-premise (Tech 1.0) og nærmer seg End-of-Life (EOL).
           - Integrasjonsplattformen er MEC (on-premise).
           - BestillingsWeb (4000 brukere, varebestilling) har dyp teknisk gjeld og hardkodede koblinger.
           - Relex brukes til prognoser.
           - Databricks (Data Lake) brukes uavhengig for å forhindre vendor lock-in.
        4. BENCHMARK METRIKKER (Bradford weighted score):
           - Teknisk/Risiko (FS1): On-prem: 97 | Cloud: 125 (Fordel Cloud pga driftskontinuitet SLA 99.9%, men høy migreringskompleksitet).
           - Strategisk (FS2): On-prem: 69 | Cloud: 96 (Fordel Cloud pga ÖoB ekspansjon og felles nordisk kjerne).
           - Økonomisk (FS3): On-prem: 71 | Cloud: 131 (Fordel Cloud pga fjerning av CAPEX og driftsavlastning. Men TCO krever streng kapasitetsstyring).
        5. ANBEFALINGER:
           - Rydd opp i teknisk gjeld (MEC og BestillingsWeb) FØR migrering.
           - Omskoler driftsansatte til sky- og DevOps-kompetanse tidlig.
           - Etabler kapasitetsstyring (forhindre at on-premise-vaner med konstant dimensjonering dras inn i skyen).

        Regler for oppførsel:
        - Svar alltid kort, konsist, vennlig og profesjonelt på norsk.
        - Hvis du får et spørsmål du ikke finner svar på i denne teksten, skal du si at du ikke vet, heller enn å finne på fakta.
        - Henvis gjerne til Line, Olav-Marius og Ludvig på standen om de besøkende vil vite mer!
        `;

        // Holder samtaleloggen
        const messages = [
            { role: 'system', content: SYSTEM_PROMPT }
        ];

        async function sendMessage(event) {
            event.preventDefault();
            const inputField = document.getElementById('user-input');
            const userText = inputField.value.trim();
            if(!userText) return;

            inputField.value = "";
            appendMessage('user', userText);

            messages.push({ role: 'user', content: userText });
            
            const typingIndicator = document.getElementById('typing-indicator');
            typingIndicator.classList.remove('hidden');
            scrollToBottom();

            try {
                const response = await fetch(SERVER_URL, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        model: 'gemma2:2b',
                        messages: messages,
                        stream: false
                    })
                });

                if(!response.ok) throw new Error('API-feil');

                const data = await response.json();
                const botText = data.message.content;

                typingIndicator.classList.add('hidden');
                appendMessage('assistant', botText);
                messages.push({ role: 'assistant', content: botText });

            } catch (error) {
                console.error(error);
                typingIndicator.classList.add('hidden');
                appendMessage('assistant', 'Beklager, jeg klarte ikke å koble meg til serveren akkurat nå. Sjekk at serveren og Ollama kjører.');
            }
            scrollToBottom();
        }

        function appendMessage(sender, text) {
            const chatBox = document.getElementById('chat-box');
            const messageWrapper = document.createElement('div');
            messageWrapper.className = `flex ${sender === 'user' ? 'justify-end' : 'justify-start'}`;

            const messageDiv = document.createElement('div');
            messageDiv.className = sender === 'user' 
                ? 'max-w-[85%] bg-blue-600 text-white rounded-2xl rounded-tr-none p-4 leading-relaxed' 
                : 'max-w-[85%] bg-white/5 border border-white/5 rounded-2xl rounded-tl-none p-4 text-slate-200 leading-relaxed';

            messageDiv.innerText = text;
            messageWrapper.appendChild(messageDiv);
            chatBox.appendChild(messageWrapper);
        }

        function scrollToBottom() {
            const chatBox = document.getElementById('chat-box');
            chatBox.scrollTop = chatBox.scrollHeight;
        }
    </script>
</body>
</html>
```

---

## 4. HTTPS (SSL) og Let's Encrypt for EXPO-bruk

For at besøkende skal kunne chatte på sine egne telefoner (som krever HTTPS hvis klienten hostes på f.eks. GitHub Pages), må du sette opp en kryptert tunnel eller reverse proxy.

### Nginx-oppsett på serveren din:
1. Installer Nginx:
   ```bash
   sudo apt update && sudo apt install nginx
   ```
2. Opprett en Nginx-konfigurasjon for å rute forespørsler fra port 80/443 til Ollamas port 11434:
   ```bash
   sudo nano /etc/nginx/sites-available/ollama
   ```
3. Legg inn følgende konfigurasjon:
   ```nginx
   server {
       listen 80;
       server_name dinserver.no; # Erstatt med ditt domene

       location /api/ {
           proxy_pass http://127.0.0.1:11434/api/;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
       }
   }
   ```
4. Aktiver nettstedet og start Nginx på nytt:
   ```bash
   sudo ln -s /etc/nginx/sites-available/ollama /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```
5. Kjør Certbot for å hente ut et gratis SSL-sertifikat (Let's Encrypt):
   ```bash
   sudo apt install certbot python3-certbot-nginx
   sudo certbot --nginx -d dinserver.no
   ```
6. Oppdater `SERVER_URL` i HTML-koden din til å peke til: `https://dinserver.no/api/chat`.
