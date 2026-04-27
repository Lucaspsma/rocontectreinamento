# Logos necessárias para a apresentação ROCONTEC

Lista de todas as logos que aparecem na apresentação `rocontec-slides.html`, agrupadas por prioridade.

**Formato preferido:** SVG (escalável, nítido em projetor). Se não achar SVG, PNG com fundo transparente ≥ 400px de altura.

**Nome do arquivo:** usar exatamente o nome sugerido abaixo (kebab-case) para facilitar a integração no HTML.

---

## 🔴 Prioridade 1 — Protagonistas (aparecem em slides dedicados)

Essas são as 7 ferramentas que têm slide próprio. Sem elas, a apresentação fica incompleta.

### 1. ChatGPT (OpenAI)
- **Onde aparece:** Slide N2 (ChatGPT), Slide N5 (GPTs)
- **Arquivo sugerido:** `chatgpt.svg` ou `chatgpt.png`
- **Link oficial:** https://openai.com/brand/
- **Alternativa rápida:** https://seeklogo.com/vector-logo/446911/chatgpt
- **Dica:** pegar versão monocromática branca + versão com gradiente verde

### 2. Claude (Anthropic)
- **Onde aparece:** Slide N2 (Claude), Slide N5 (Claude Code)
- **Arquivo sugerido:** `claude.svg` ou `claude.png`
- **Link oficial:** https://www.anthropic.com/brand
- **Alternativa:** https://seeklogo.com/vector-logo/556871/claude-ai

### 3. Gemini (Google)
- **Onde aparece:** Slide N2 (Gemini)
- **Arquivo sugerido:** `gemini.svg` ou `gemini.png`
- **Link oficial:** https://about.google/brand-resource-center/logos-list/
- **Alternativa:** https://seeklogo.com/vector-logo/556872/google-gemini

### 4. NotebookLM (Google)
- **Onde aparece:** Slide N2 (NotebookLM), Slide N1 Prévia
- **Arquivo sugerido:** `notebooklm.svg` ou `notebooklm.png`
- **Link oficial:** https://notebooklm.google/ (canto superior esquerdo)
- **Dica:** se não achar, fazer print do logo no próprio site

### 5. Manus
- **Onde aparece:** Slide N2 (Manus)
- **Arquivo sugerido:** `manus.svg` ou `manus.png`
- **Link oficial:** https://manus.im/
- **Dica:** logo pode estar apenas no favicon/header do site — screenshot funciona

### 6. Lovable (⭐ tem demo ao vivo — prioridade máxima)
- **Onde aparece:** Slide N1 Prévia + Slide N5 dedicado
- **Arquivo sugerido:** `lovable.svg` ou `lovable.png`
- **Link oficial:** https://lovable.dev/
- **Dica:** o símbolo "<3" com gradiente rosa/roxo. Baixar via inspecionar elemento no site

### 7. N8N
- **Onde aparece:** Slide N5 (o que é N8N + integrações + demo)
- **Arquivo sugerido:** `n8n.svg` ou `n8n.png`
- **Link oficial:** https://n8n.io/press/
- **Alternativa:** https://github.com/n8n-io/n8n (asset no repo)

---

## 🟡 Prioridade 2 — Integrações N8N (Slide N5 "+500 integrações")

Aparecem juntas num grid no slide de integrações do N8N. 7 logos:

### 8. Gmail (Google)
- **Arquivo:** `gmail.svg` ou `gmail.png`
- **Link:** https://about.google/brand-resource-center/logos-list/

### 9. Google Sheets
- **Arquivo:** `google-sheets.svg`
- **Link:** https://about.google/brand-resource-center/logos-list/ (seção Workspace)

### 10. Google Drive
- **Arquivo:** `google-drive.svg`
- **Link:** mesmo endereço acima

### 11. WhatsApp
- **Arquivo:** `whatsapp.svg` ou `whatsapp.png`
- **Link oficial:** https://about.meta.com/brand/resources/whatsapp/whatsapp-brand/
- **Alternativa:** https://seeklogo.com/vector-logo/330171/whatsapp

### 12. Slack
- **Arquivo:** `slack.svg`
- **Link:** https://slack.com/media-kit

### 13. Notion
- **Arquivo:** `notion.svg` ou `notion.png`
- **Link:** https://notion.so (baixar do header do site)

### 14. Supabase
- **Arquivo:** `supabase.svg`
- **Link oficial:** https://supabase.com/brand-assets

### 15. Telegram
- **Arquivo:** `telegram.svg` ou `telegram.png`
- **Link:** https://telegram.org/tour/screenshots

### 16. Airtable
- **Arquivo:** `airtable.svg` ou `airtable.png`
- **Link:** https://airtable.com/company (footer)

### 17. Stripe
- **Arquivo:** `stripe.svg` ou `stripe.png`
- **Link oficial:** https://stripe.com/br/newsroom/information

---

## 🟢 Prioridade 3 — Opcional (nice to have)

Se sobrar tempo ou quiser polir:

### 18. OpenAI (logo institucional)
- **Arquivo:** `openai.svg`
- **Link:** https://openai.com/brand/
- **Uso:** se quiser adicionar "by OpenAI" no slide ChatGPT

### 19. Anthropic (logo institucional)
- **Arquivo:** `anthropic.svg`
- **Link:** https://www.anthropic.com/brand
- **Uso:** se quiser adicionar "by Anthropic" no slide Claude / Claude Code

### 20. Google (logo institucional)
- **Arquivo:** `google.svg`
- **Link:** https://about.google/brand-resource-center/
- **Uso:** co-branding nos slides Gemini e NotebookLM

---

## 🏢 Cases Nexus (slides 43-45)

Se quiser dar visual aos cases (hoje estão com placeholder), baixar logos dos clientes:

### Case 1 — Stella (Gisele Fragoso)
- **Arquivo:** `gisele-fragoso.png`
- **Onde achar:** site ou Instagram dela
- **Observação:** confirmar com o cliente se pode usar em material comercial público

### Case 2 — Bia (Attivar Uniformes)
- **Arquivo:** `attivar.png`
- **Onde achar:** site attivar.com.br ou LinkedIn
- **Observação:** idem

### Case 3 — Auditor Fiscal (Saquetto Industrial)
- **Arquivo:** `saquetto.png`
- **Onde achar:** site saquetto.ind.br
- **Observação:** idem

---

## 📝 Como organizar nesta pasta

```
recursos/logos/
├── README.md                 (este arquivo)
├── chatgpt.svg
├── claude.svg
├── gemini.svg
├── notebooklm.svg
├── manus.svg
├── lovable.svg
├── n8n.svg
├── gmail.svg
├── google-sheets.svg
├── google-drive.svg
├── whatsapp.svg
├── slack.svg
├── notion.svg
├── supabase.svg
├── telegram.svg
├── airtable.svg
├── stripe.svg
├── openai.svg               (opcional)
├── anthropic.svg            (opcional)
├── google.svg               (opcional)
├── gisele-fragoso.png       (opcional — case)
├── attivar.png              (opcional — case)
└── saquetto.png             (opcional — case)
```

---

## ✅ Depois que baixar

Me avisa. Eu delego ao frontend-developer a substituição dos monogramas/placeholders pelas logos reais. A troca afeta:

- **Slides N2** — ChatGPT, Claude, Gemini, NotebookLM, Manus (troca `.tool-logo.c-openai`, `.c-claude`, etc. por `<img>`)
- **Slide "Os outros 4 copilotos"** (N2 consolidado) — mesma troca nos 4 cards
- **Slide Lovable** (N5) — substitui o "L" estilizado pelo logo real
- **Slide integrações N8N** (N5) — substitui os 7 `.logo-cell` text-only por `<img>` em grid
- **Slide prévia do dia** (N1) — substitui monogramas dos 5 mini-cards por logos reais

---

## 🎯 Mínimo viável

Se for pouco tempo, baixe só a **Prioridade 1 (7 logos)**. O resto pode ficar com placeholder texto que já está bom.

**Ordem de importância se for escolher:**
1. ChatGPT (100% da sala vai usar)
2. Lovable (você vai fazer demo ao vivo)
3. Claude (aparece 2x — N2 e Claude Code)
4. N8N (protagonista do N5)
5. Gemini, NotebookLM, Manus (fecham o esquadrão)
