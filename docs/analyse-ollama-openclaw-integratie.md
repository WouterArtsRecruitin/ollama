# Analyse: Ollama & OpenClaw Integratie in Dagelijkse Werkzaamheden

## Inhoudsopgave

1. [Samenvatting](#samenvatting)
2. [Wat is Ollama?](#wat-is-ollama)
3. [Wat is OpenClaw?](#wat-is-openclaw)
4. [Fase 1: Ollama Integreren](#fase-1-ollama-integreren)
5. [Fase 2: OpenClaw Toevoegen](#fase-2-openclaw-toevoegen)
6. [Gecombineerde Architectuur](#gecombineerde-architectuur)
7. [Praktische Use Cases per Werkdomein](#praktische-use-cases-per-werkdomein)
8. [Hardware & Systeemvereisten](#hardware--systeemvereisten)
9. [Beveiligingsoverwegingen](#beveiligingsoverwegingen)
10. [Implementatie Roadmap](#implementatie-roadmap)

---

## Samenvatting

Deze analyse beschrijft een **twee-fasen aanpak** voor het integreren van AI in dagelijkse werkzaamheden:

- **Fase 1 — Ollama**: Lokale LLM-infrastructuur opzetten als fundament. Dit biedt privacy, geen API-kosten, en directe toegang tot AI-modellen.
- **Fase 2 — OpenClaw**: Een autonome AI-agent bovenop Ollama plaatsen die taken daadwerkelijk *uitvoert* via messaging-platforms, cron-jobs en geautomatiseerde workflows.

De combinatie van Ollama + OpenClaw creëert een **volledig lokale, privacy-vriendelijke AI-assistent** die niet alleen vragen beantwoordt, maar ook acties onderneemt.

---

## Wat is Ollama?

Ollama is een open-source platform (geschreven in Go) voor het lokaal draaien van Large Language Models. Het biedt:

| Feature | Details |
|---|---|
| **REST API** | `http://localhost:11434` met endpoints voor chat, generatie, embeddings |
| **Model Management** | Docker-achtig model pulling/tagging (`ollama pull`, `ollama run`) |
| **GPU-ondersteuning** | NVIDIA CUDA, AMD ROCm, Apple Metal |
| **Modellen** | LLaMA 3, Gemma 3, Qwen 2.5/3, DeepSeek R1, Mistral, en 100+ andere |
| **Features** | Streaming, tool calling, structured outputs, multimodal (vision), embeddings |
| **Kosten** | Gratis — draait volledig lokaal |

### Kernarchitectuur (uit deze codebase)

```
Ollama Server (Gin/Go)
├── /api/chat          → Chat completions met berichtgeschiedenis
├── /api/generate      → Tekst generatie (streaming)
├── /api/embed         → Embeddings voor RAG
├── /api/tags          → Lokale modellen beheren
└── GPU Scheduler      → Slim geheugenbeheer over meerdere modellen
```

---

## Wat is OpenClaw?

OpenClaw (voorheen Clawdbot/Moltbot) is een open-source **autonome AI-agent** ontwikkeld door Peter Steinberger. Het verschil met een chatbot: OpenClaw *doet* dingen.

| Feature | Details |
|---|---|
| **Interface** | WhatsApp, Telegram, Discord, Signal, Slack, iMessage |
| **LLM Backend** | Claude, GPT, DeepSeek, of **Ollama** (lokaal) |
| **Taken** | E-mail lezen/beantwoorden, agenda beheren, code deployen, web browsen |
| **Skills** | 100+ vooraf geconfigureerde AgentSkills + custom skills |
| **Geheugen** | Persistent geheugen over sessies heen |
| **Kosten** | Gratis + open-source (breng je eigen API key of gebruik Ollama) |
| **Adoptie** | ~300.000-400.000 gebruikers, 140k GitHub stars (feb 2026) |

---

## Fase 1: Ollama Integreren

### Stap 1.1 — Installatie & Eerste Model

```bash
# Installeer Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Trek een instruct-model voor dagelijks gebruik
ollama pull qwen3:8b

# Trek een coder-model voor technische taken
ollama pull qwen2.5-coder:7b

# Trek een embedding-model voor RAG/zoeken
ollama pull nomic-embed-text
```

**Aanbevolen startmodellen:**

| Model | Gebruik | RAM nodig |
|---|---|---|
| `qwen3:8b` | Algemeen: e-mail, samenvatten, brainstormen | ~6 GB |
| `qwen2.5-coder:7b` | Code schrijven, review, debugging | ~6 GB |
| `deepseek-r1:8b` | Redeneren, complexe analyses | ~6 GB |
| `llama3.2:3b` | Snelle, lichte taken | ~3 GB |
| `nomic-embed-text` | RAG, document zoeken | ~1 GB |

### Stap 1.2 — Dagelijkse Workflow Integraties

#### A) IDE Integratie (Ontwikkelaars)
- **Continue.dev** (VS Code/JetBrains) → Koppel aan lokale Ollama voor code completion
- **Aider** → AI pair programming met lokale modellen
- Configuratie: wijs naar `http://localhost:11434`

#### B) Terminal/CLI Gebruik
```bash
# Snel een vraag stellen
ollama run qwen3:8b "Vat dit samen: $(cat rapport.txt)"

# Code review
ollama run qwen2.5-coder:7b "Review deze code op bugs: $(cat app.py)"

# Shell scripts genereren
ollama run qwen3:8b "Schrijf een bash script dat alle .log bestanden ouder dan 7 dagen verwijdert"
```

#### C) Workflow Automatisering met n8n
- Koppel Ollama aan n8n voor geautomatiseerde pipelines
- Voorbeeld: Git commit history → Ollama samenvatting → Slack notificatie
- Bespaart gemiddeld **4-5 uur per week** op DevOps-taken

#### D) Document Processing (RAG)
- Open WebUI als grafische interface bovenop Ollama
- Upload documenten → maak doorzoekbare kennisbank
- Ideaal voor interne documentatie, handleidingen, contracten

### Stap 1.3 — Optimalisatie

```bash
# GPU versnelling (5-10x sneller)
# NVIDIA: installeer CUDA drivers
# AMD: installeer ROCm
# Apple: Metal werkt automatisch

# Context length verhogen voor lange documenten
# In Modelfile of via API parameter: num_ctx: 32768

# Meerdere modellen tegelijk (met scheduler)
# Ollama beheert automatisch GPU-geheugen
```

---

## Fase 2: OpenClaw Toevoegen

### Stap 2.1 — Installatie & Ollama Koppeling

```bash
# Installeer OpenClaw
# (Volg installatie-instructies op docs.openclaw.ai)

# Koppel aan lokale Ollama (geen echte API key nodig)
export OLLAMA_API_KEY="ollama-local"

# Of via configuratie
openclaw config set models.providers.ollama.apiKey "ollama-local"
```

### Stap 2.2 — Model Configuratie

Configureer in `openclaw.json`:
```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "ollama/qwen3:8b",
        "fallbacks": ["ollama/qwen2.5-coder:7b"]
      }
    }
  }
}
```

Het **primary + fallback patroon** is krachtig:
- `qwen3:8b` → handelt de meeste taken af (e-mail, planning, samenvatten)
- `qwen2.5-coder:7b` → schakelt automatisch in bij code-taken

### Stap 2.3 — Messaging Platform Koppelen

Kies je primaire interface:
- **Telegram** → Meest feature-complete, ondersteunt rijke formatting
- **WhatsApp** → Meest vertrouwd, altijd bij de hand
- **Slack** → Ideaal voor werkgerelateerde taken
- **Discord** → Goed voor technische communities

### Stap 2.4 — AgentSkills Configureren

Selectief skills inschakelen via `openclaw.json`:
```json
{
  "skills": {
    "allowBundled": ["gmail", "calendar", "github", "web-browse", "file-manager"]
  }
}
```

**Top skills voor dagelijks gebruik:**

| Skill | Functie |
|---|---|
| `gmail` | E-mail lezen, filteren, samenvatten, beantwoorden |
| `calendar` | Agenda-items aanmaken, herinneringen, planningen |
| `github` | PR reviews, issue management, CI/CD monitoring |
| `web-browse` | Web research, content ophalen |
| `file-manager` | Bestanden organiseren, hernoemen, opschonen |
| `shell` | Terminal commando's uitvoeren |

---

## Gecombineerde Architectuur

```
┌──────────────────────────────────────────────────────┐
│                    Jouw Apparaat                       │
│                                                        │
│  ┌─────────────┐    ┌──────────────────────────────┐  │
│  │   Ollama     │◄───│        OpenClaw Agent         │  │
│  │  (LLM Engine)│    │                              │  │
│  │             │    │  ┌─────────┐ ┌────────────┐  │  │
│  │  qwen3:8b   │    │  │  Skills  │ │  Geheugen   │  │  │
│  │  coder:7b   │    │  │ (gmail,  │ │ (persistent)│  │  │
│  │  embed-text │    │  │  github, │ │             │  │  │
│  │             │    │  │  cal...) │ │             │  │  │
│  └─────────────┘    │  └─────────┘ └────────────┘  │  │
│                      │                              │  │
│                      │  ┌──────────────────────┐   │  │
│                      │  │   Cron Scheduler      │   │  │
│                      │  │ (dagelijks, elk uur)  │   │  │
│                      │  └──────────────────────┘   │  │
│                      └──────────────────────────────┘  │
│                           │                            │
│                           ▼                            │
│                  ┌─────────────────┐                   │
│                  │ Telegram/Slack/ │                   │
│                  │ WhatsApp/etc.   │                   │
│                  └─────────────────┘                   │
└──────────────────────────────────────────────────────┘
```

**Dataflow:**
1. Je stuurt een bericht via Telegram/WhatsApp
2. OpenClaw ontvangt het en bepaalt welke skill(s) nodig zijn
3. OpenClaw stuurt prompt naar Ollama (lokaal, `localhost:11434`)
4. Ollama verwerkt met het juiste model en stuurt response terug
5. OpenClaw voert de actie uit (e-mail versturen, agenda-item aanmaken, etc.)
6. Resultaat wordt teruggestuurd via je messaging platform

---

## Praktische Use Cases per Werkdomein

### Softwareontwikkeling

| Taak | Tool | Voorbeeld |
|---|---|---|
| Code completion | Ollama + Continue.dev | Inline suggesties in VS Code |
| PR review | OpenClaw + GitHub skill | "Review PR #42 en geef feedback" |
| Bug analyse | OpenClaw + shell skill | "Check de logs en vind de oorzaak van de 500 error" |
| Documentatie | Ollama API | Automatisch docstrings genereren |
| CI/CD monitoring | OpenClaw cron | Dagelijks overzicht van gefaalde builds |

### Kantoor & Administratie

| Taak | Tool | Voorbeeld |
|---|---|---|
| E-mail triage | OpenClaw + gmail skill | 2x/dag: inbox scannen, categoriseren, samenvatting sturen |
| Vergadernotities | Ollama API | Audio transcriptie → samenvatting met actiepunten |
| Rapportages | OpenClaw + file skill | Wekelijks data verzamelen en rapport genereren |
| Planning | OpenClaw + calendar skill | "Plan volgende week een meeting met team X" |

### Onderzoek & Analyse

| Taak | Tool | Voorbeeld |
|---|---|---|
| Literatuuronderzoek | OpenClaw + web-browse | "Zoek recente papers over X en maak een samenvatting" |
| Data-analyse | Ollama + RAG | Upload dataset → stel vragen in natuurlijke taal |
| Marktonderzoek | OpenClaw cron | Dagelijks: trending topics monitoren |
| Document samenvatting | Ollama API | PDF/rapport → kernpunten |

### Dagelijkse Briefing (Automatisch)

Configureer een cron-job in OpenClaw voor een **ochtend-briefing** (bijv. 07:00):

```
Goedemorgen! Hier is je briefing:

📧 E-mail: 3 urgente berichten, 12 nieuw, 5 newsletters gearchiveerd
📅 Agenda: 2 meetings vandaag (10:00 standup, 14:00 klantgesprek)
🔧 GitHub: 1 PR wacht op review, CI groen, 2 nieuwe issues
🌤️ Weer: 12°C, bewolkt, geen regen verwacht
```

---

## Hardware & Systeemvereisten

### Minimum (functioneel)
| Component | Specificatie |
|---|---|
| RAM | 16 GB |
| GPU | Niet verplicht (CPU werkt, maar 5-10x langzamer) |
| Opslag | 20 GB vrij (voor 2-3 modellen) |
| OS | macOS, Linux, of Windows |

### Aanbevolen (comfortabel)
| Component | Specificatie |
|---|---|
| RAM | 32 GB |
| GPU | NVIDIA met 8+ GB VRAM (RTX 3060+) |
| Opslag | SSD met 50+ GB vrij |
| OS | Linux of macOS |

### Optimaal (meerdere grote modellen)
| Component | Specificatie |
|---|---|
| RAM | 64 GB |
| GPU | NVIDIA met 16+ GB VRAM (RTX 4080/4090) |
| Opslag | NVMe SSD met 100+ GB vrij |
| OS | Linux |

**Vuistregel:** Een 7B-model heeft ~6 GB RAM/VRAM nodig. Een 32B-model ~24 GB.

---

## Beveiligingsoverwegingen

### Sterke punten
- **Volledig lokaal**: Geen data verlaat je machine (bij gebruik van Ollama)
- **Geen abonnement**: Geen vendor lock-in, geen API-kosten
- **Open-source**: Controleerbare code

### Risico's en mitigatie

| Risico | Ernst | Mitigatie |
|---|---|---|
| OpenClaw skills met brede permissies | Hoog | Skills als untrusted code behandelen; lees code voor activatie |
| Prompt injection via e-mail/berichten | Midden | Input sanitization; beperk automatische acties |
| Malicious third-party skills | Hoog | Alleen vertrouwde skills installeren; vermijd onbekende repos |
| Data exfiltratie via skills | Hoog | Netwerk monitoring; sandboxed runs voor riskante tools |
| Model hallucinations bij kritieke taken | Midden | Menselijke review voor belangrijke acties; geen auto-send |

### Best Practices

1. **Principle of Least Privilege**: Geef OpenClaw alleen de minimale toegang die nodig is
2. **Review voor actie**: Laat OpenClaw *voorstellen* doen in plaats van direct uit te voeren voor kritieke taken
3. **Audit log**: Houd bij welke acties automatisch zijn uitgevoerd
4. **Gescheiden modellen**: Gebruik een apart model voor code vs. communicatie
5. **Regelmatige updates**: Houd Ollama en OpenClaw up-to-date

---

## Implementatie Roadmap

### Week 1-2: Fundament (Ollama)
- [ ] Ollama installeren en configureren
- [ ] 2-3 modellen downloaden (instruct + coder + embedding)
- [ ] IDE integratie opzetten (Continue.dev of vergelijkbaar)
- [ ] Basis terminal-gebruik leren (`ollama run`)
- [ ] Open WebUI installeren voor grafische interface

### Week 3-4: Verdieping (Ollama)
- [ ] RAG pipeline opzetten met eigen documenten
- [ ] n8n of vergelijkbare workflow tool koppelen
- [ ] Custom Modelfiles maken voor specifieke taken
- [ ] GPU-optimalisatie configureren
- [ ] Meten: welke taken kosten nu minder tijd?

### Week 5-6: Uitbreiding (OpenClaw)
- [ ] OpenClaw installeren en koppelen aan Ollama
- [ ] Primair messaging platform kiezen en configureren
- [ ] 3-5 basis AgentSkills activeren (gmail, calendar, web-browse)
- [ ] Eerste custom skill schrijven voor een eigen workflow
- [ ] Testen met lage-risico taken

### Week 7-8: Automatisering (OpenClaw)
- [ ] Ochtend-briefing cron-job configureren
- [ ] E-mail triage automatiseren
- [ ] GitHub/development workflow skills inrichten
- [ ] Persistent geheugen fine-tunen
- [ ] Beveiligingsreview uitvoeren

### Week 9+: Optimalisatie
- [ ] Meten en evalueren: tijdsbesparing per workflow
- [ ] Skills uitbreiden op basis van behoeften
- [ ] Grotere/betere modellen uitproberen als hardware het toelaat
- [ ] Team-breed uitrollen (indien van toepassing)

---

## Conclusie

De combinatie **Ollama + OpenClaw** biedt een unieke propositie:

| Eigenschap | Voordeel |
|---|---|
| **Volledig lokaal** | Privacy gewaarborgd, geen data naar externe servers |
| **Geen kosten** | Geen API-fees, geen abonnementen |
| **Autonome agent** | Niet alleen antwoorden, maar daadwerkelijk taken uitvoeren |
| **Messaging-first** | Bereikbaar via platforms die je al gebruikt |
| **Modulair** | Begin klein, schaal op wanneer nodig |

**Start met Ollama** als fundament — leer de modellen kennen, integreer in je IDE en terminal. **Voeg daarna OpenClaw toe** als de autonome laag die je dagelijkse taken automatiseert. De gefaseerde aanpak minimaliseert risico en maximaliseert leercurve.

---

## Bronnen

- [Ollama documentatie](https://docs.ollama.com)
- [OpenClaw documentatie](https://docs.openclaw.ai)
- [OpenClaw + Ollama setup](https://docs.openclaw.ai/providers/ollama)
- [Ollama blog over OpenClaw](https://ollama.com/blog/openclaw)
- [Best Ollama Models for Coding](https://www.codegpt.co/blog/best-ollama-model-for-coding)
- [DevOps Workflows with Ollama & n8n](https://www.hashstudioz.com/blog/devops-workflows-with-ai-my-ollama-n8n-journey/)
- [OpenClaw AgentSkills](https://docs.openclaw.ai/tools/skills)
- [Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-openclaw-skills)
- [OpenClaw Security Analysis](https://www.helpnetsecurity.com/2026/02/12/openclaw-scanner-open-source-tool-detects-autonomous-ai-agents/)
