---
name: Editorial Clarity
colors:
  surface: '#fff8f2'
  surface-dim: '#e1d9ce'
  surface-bright: '#fff8f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf2e7'
  surface-container: '#f6ede1'
  surface-container-high: '#f0e7db'
  surface-container-highest: '#eae1d6'
  on-surface: '#1f1b14'
  on-surface-variant: '#4b463f'
  inverse-surface: '#343028'
  inverse-on-surface: '#f9efe4'
  outline: '#7c766e'
  outline-variant: '#cdc5bc'
  primary: '#000000'
  on-primary: '#ffffff'
  secondary: '#785833'
  on-secondary: '#ffffff'
  secondary-container: '#fed2a3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  background: '#fff8f2'
  on-background: '#1f1b14'
typography:
  headline-display:
    fontFamily: Newsreader
    fontSize: 38px
    fontWeight: '400'
    lineHeight: 46px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Newsreader
    fontSize: 30px
    fontWeight: '400'
    lineHeight: 38px
    letterSpacing: -0.015em
  headline-stat:
    fontFamily: Newsreader
    fontSize: 42px
    fontWeight: '300'
    lineHeight: 44px
    letterSpacing: -0.03em
  title-md:
    fontFamily: Newsreader
    fontSize: 19px
    fontWeight: '600'
    lineHeight: 26px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 22px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12.5px
    fontWeight: '400'
    lineHeight: 17px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.06em
  label-tag:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  space-xs: 0.5rem
  space-sm: 0.75rem
  space-md: 1rem
  space-lg: 1.25rem
  space-xl: 1.5rem
  space-2xl: 2rem
  space-3xl: 2.5rem
  gutter-desktop: 1.5rem
  max-width: 1240px
---

## Brand & Style

**Bússola** is a behavioral CRM for independent financial planners. The visual identity is Warm Editorial Minimalism — cream parchment backgrounds, expressive Newsreader serif for titles and stats, Plus Jakarta Sans for functional data. Cards are pure white with 1px warm-border and soft ambient shadow. No strong colors — only subtle tints for status and category tags.

### Palette quick reference
- Canvas: `#FBF9F5` · Card: `#FFFFFF` · Border: `#E9E3D8`
- Text primary: `#1C1A17` · Secondary: `#6E685F` · Tertiary: `#9E968B`
- Accent brand: `#8C6A43` (active states, week indicator)
- Alert/overdue: background `#FCF0EE`, text `#C1382A`
- Pipeline/tag tints: steel-blue `#EBF1F6/#36587A`, amber `#F4EFE6/#856133`, sage `#EBF4EE/#2E6243`, terracotta `#F8EBEA/#9B453B`

### Layout shell (all authenticated screens)
Fixed left sidebar (240px) with warm `#F6EDE1` background. Sidebar items: logo "Bússola" at top in `headline-lg`, then nav links (Semana, Clientes, Pipeline, Cockpit, Donna, Agenda, Tarefas, Categorias, Estratégia, Configurações) in `body-md`. Active link has `#1C1A17` text + left accent bar `#8C6A43`. Main content area scrolls independently with `gutter-desktop` padding and `max-width: 1240px` centered.

---

## Screens

---

### Screen 1 — Semana (Week Panel)

**URL:** `/` · **Purpose:** Weekly overview — the planner's home base.

**Header:**
- Eyebrow label `SEMANA` in `label-caps` `#8C6A43`
- Title "Painel da Semana" in `headline-display`
- Date navigator: left chevron · "Semana de 13 a 19 de outubro" center in `body-sm` Newsreader · right chevron · "Hoje" pill button (visible only when offset ≠ 0) in `secondary-container` fill

**KPI bar — 4 equal-width white cards:**
1. 📅 REUNIÕES — stat number
2. ⚠️ ATRASADAS — stat number (alert icon + `#C1382A` tint when > 0)
3. ✅ CONCLUÍDAS — stat number
4. 📋 TAREFAS — stat number

**Main body — 2 columns (7:5):**

Left — "Compromissos da semana":
- Section header in `label-caps`
- List of calendar events grouped by day. Each item: day label (`body-sm` `#6E685F`), event title (`body-lg`), time range pill, client name chip (amber tint if linked). Empty state: centered illustration + "Nenhum compromisso esta semana."

Right — "Tarefas":
- Section header + "+ Nova tarefa" ghost button
- Checkbox list. Each row: checkbox · task title (`body-lg`) · due-date pill · client chip. Overdue tasks get `#FCF0EE` row background. Completed tasks show strikethrough `#9E968B`.
- Empty state: "Nenhuma tarefa para esta semana."

---

### Screen 2 — Clientes (Client List)

**URL:** `/clientes` · **Purpose:** Full client and lead directory.

**Header:**
- Title "Clientes" in `headline-display`
- Right: search input (rounded-full, 280px) + "+ Novo cliente" filled black button

**Filter bar:**
- Pill tabs: Todos · Ativos · Leads · Arquivados
- Secondary: type filter (PF / PJ) · category tag filter dropdown

**Client table / card grid (desktop = table):**
Columns: Nome · Tipo (PF/PJ badge) · Status pill (ativo=sage, lead=amber, arquivado=muted) · Categoria chip · Último contato · Pipeline · Ações (3-dot menu)

Each row is clickable → opens client detail sheet from right.

Empty state: "Nenhum cliente encontrado." with "+ Adicionar primeiro cliente" CTA.

**New Client Dialog (modal):**
- Title "Novo cliente" in `title-md`
- Fields: Nome*, Email, Telefone, Tipo (PF/PJ toggle), Status (ativo/lead), Categoria (select), Pipeline stage (select), Origem (select: Instagram, Google Ads, Indicação…), Campanha
- Footer: Cancel · "Criar cliente" primary button

---

### Screen 3 — Cliente Detalhe (Client Detail Sheet)

**Layout:** Right-side sheet sliding over content, 640px wide, full height. Close ×.

**Top section:**
- Avatar initials circle (amber `#FED2A3`) · Client name in `headline-lg` · Type badge (PF/PJ)
- Status pill · Category chip · Pipeline stage chip
- Row of meta: email, phone, last contact date with clock icon
- Action buttons: "Registrar contato" (outline) · "Arquivar" (outline) · "Reativar" (conditional)

**Tabs:** Perfil · Notas · Documentos · Tarefas · Análise IA

**Tab: Perfil**
- Section "Dados pessoais": CPF/CNPJ, RG, birthday, address fields in 2-col grid
- Section "Contexto comportamental": textarea with character counter (max 2000), placeholder explaining AI use
- Section "Datas importantes": list of date cards (label + day/month/year) + "Adicionar data" link
- Section "Tags de campanha": comma-separated chips

**Tab: Notas**
- Toggle: "Nota de contato" / "Contexto comportamental"
- Textarea with `maxLength` counter
- "Salvar nota" button
- Below: chronological list of note cards — date header, content, delete icon on hover

**Tab: Documentos**
- Info banner: "Transcrições (.pdf, .txt) são indexadas pela IA. Contratos e imagens são armazenados mas não processados."
- Upload button → drag-drop zone
- Document list: file name · type badge (indexado=sage / não indexado=muted) · upload date · delete icon

**Tab: Tarefas**
- "+ Nova tarefa" button
- Task list with checkbox, title, due date, status. Clicking opens TaskEditSheet.

**Tab: Análise IA**
- "Gerar análise comportamental" primary button
- Loading skeleton while generating
- Generated text displayed in a white card with `body-md` line-height
- Error state: amber banner "Adicione ao menos uma nota ou documento para gerar a análise."

---

### Screen 4 — Pipeline

**URL:** `/pipeline` · **Purpose:** Kanban view of leads across sales stages.

**Header:**
- Title "Pipeline" in `headline-display`
- Right: toggle "Ver finalizados" + count badge

**Kanban board — horizontal scroll, columns:**
Novo · Primeiro contato · Reunião agendada · Reunião realizada · Fechamento · Contrato enviado · Em andamento · Finalizado

Each column:
- Header: stage name in `label-caps` + card count badge
- Cards: client name (`body-lg`) · type badge · category chip · days-since-last-contact in `body-sm` `#6E685F`
- "Finalizado" column is collapsed/dimmed by default, revealed by toggle
- Drag handle on left edge of card
- On drop: card animates to new column, finalized_at date shown on Finalizado cards

Empty column: dashed border card "Vazio"

---

### Screen 5 — Cockpit

**URL:** `/cockpit` · **Purpose:** Business metrics and KPIs.

**Header:**
- Title "Cockpit" in `headline-display`
- Period selector: pill shortcuts (Este mês, Mês anterior, últimos 3 meses, Personalizado) + active period label chip in `#8C6A43`
- Custom date picker (date range inputs, shown when "Personalizado" selected)

**KPI row — 4 cards:**
MRR Estimado · Clientes ativos · Novos leads · Taxa de conversão

Each card: icon · `label-caps` label · `headline-stat` value · trend arrow vs previous period

**Charts section — 2 columns:**
Left: "Leads por origem" — donut chart (warm palette tints)
Right: "Pipeline por estágio" — horizontal bar chart

**Table: "Atividade do período"**
Columns: Cliente · Tipo · Status · Última interação · Tarefas abertas

---

### Screen 6 — Donna (AI Daily Briefing)

**URL:** `/briefing` · **Purpose:** AI-generated daily briefing for the planner.

**Header:**
- Title "Donna" in `headline-display` with ✨ icon
- Date navigator (same pattern as Semana) — left/right arrows + "Hoje" pill

**KPI bar — 3 cards:**
📅 Reuniões · ⚠️ Tarefas atrasadas · ✅ Tarefas abertas

**Briefing card:**
- Header row: "✨ Briefing Donna · IA" in `title-md` · "Gerado às HH:MM" in `body-sm` `#9E968B` · "Regenerar" ghost button with refresh icon
- Content: markdown-rendered briefing text in `body-md` with `space-md` line spacing. Sections separated by thin `#E9E3D8` dividers.
- Loading state: animated skeleton lines (3–5 lines placeholder)
- Empty state (no briefing yet): centered "Gerar briefing do dia" primary button + description "Donna analisa suas reuniões, tarefas e clientes para preparar seu dia."

---

### Screen 7 — Agenda

**URL:** `/agenda` · **Purpose:** Weekly calendar of events with Google Calendar sync.

**Header:**
- Title "Agenda" in `headline-display`
- Week navigator (same chevron pattern)
- Right: "+ Novo evento" filled button · "Filtrar pessoais" toggle pill

**Calendar grid:**
- 7-column week view (Mon–Sun)
- Day header: abbreviated weekday + date number. Today's column has `#8C6A43` accent underline.
- Events as rounded pill blocks: title truncated, time in `label-tag`. Google-origin events have a subtle "G" badge.
- Clicking a day opens event creation dialog prefilled with that date.
- Clicking an event opens event edit sheet.

**Event create/edit sheet (right panel):**
Fields: Título · Data início + hora · Data fim + hora · Descrição · Local · Link Meet · Vincular cliente (search select) · É pessoal (toggle)
Footer: Delete (edit only) · Cancel · Save

---

### Screen 8 — Tarefas (Tasks)

**URL:** `/tarefas` · **Purpose:** Full task list across all clients.

**Header:**
- Title "Tarefas" in `headline-display`
- Right: "+ Nova tarefa" button · filter pills: Todas / Pendentes / Concluídas / Canceladas

**Task list:**
- Grouped by status. Each item: checkbox · title (`body-lg`) · client chip · due-date pill · "Ativação automática" badge (when from rule)
- Clicking checkbox → toggles done/pending with optimistic UI
- Clicking row → opens TaskEditSheet

**TaskEditSheet (right panel, 480px):**
- "Ativação automática" amber banner at top (if from rule)
- Fields: Título · Descrição · Cliente (search select) · Data de vencimento (date picker) · Status (select)
- Info text: "Tags não disponíveis nesta versão. Regras de ativação são identificadas com o badge acima."
- Footer: Delete · Cancel · Save

---

### Screen 9 — Categorias

**URL:** `/categorias` · **Purpose:** Manage client category tags.

**Header:**
- Title "Categorias" in `headline-display`

**Content:**
- Grid of category cards (3 per row). Each card: color dot · category name in `title-md` · client count in `body-sm` · delete icon (hover)
- "+ Nova categoria" card with dashed border and `+` icon
- New category inline form: name input + color picker (6 preset swatches: steel-blue, amber, sage, terracotta, slate, sand) + "Criar" button

---

### Screen 10 — Estratégia (Strategic Plan)

**URL:** `/estrategia` · **Purpose:** AI-generated quarterly strategic plan.

**Header:**
- Title "Estratégia" in `headline-display`
- Quarter selector: "Q3 2026" pill + chevrons

**Plan generation form (when no plan exists):**
- Section "Metas do trimestre":
  - MRR atual (currency input)
  - MRR alvo (currency input)
  - Objetivo principal (textarea, 200 chars)
  - Limitações / contexto (textarea, optional)
- "Gerar plano estratégico" primary button
- Loading state: "Donna está analisando seu negócio…" with animated dots

**Generated plan display:**
- Snapshot bar: 4 mini-KPI pills (Clientes ativos · Leads · Novos leads 30d · Tarefas abertas)
- Plan content rendered as markdown in white card
- Footer: "Gerado em DD/MM/YYYY" · "Regenerar" ghost button
- History drawer: "Planos anteriores" collapsible list

---

### Screen 11 — Configurações

**URL:** `/configuracoes` · **Purpose:** App integrations and settings.

**Header:**
- Title "Configurações" in `headline-display`

**Cards stacked vertically:**

**Card: Google Agenda**
- Title + CalendarClock icon
- Description: "Conecte sua conta Google para sincronizar compromissos automaticamente."
- State A (disconnected): "Conectar Google Agenda" outline button
- State B (connected): green "Conectado: email@gmail.com" badge + "Desconectar" destructive outline button

**Card: Google Drive**
- Title + FolderOpen icon
- Description: "Conecte uma pasta do Drive para que a Donna leia seus arquivos automaticamente."
- State A: "Conectar Google Drive" button
- State B (connected, no folder): folder URL input + "Salvar pasta" button
- State C (connected + folder): "📁 Nome da Pasta" chip + "Trocar pasta" link

**Card: Links de captação de leads**
- Title + Link icon
- Description: "Compartilhe estes links em campanhas ou perfis sociais. Leads captados aparecem automaticamente no pipeline."
- For each channel (Instagram, Google Ads, Landing Page): URL display + copy button with "Copiado!" toast feedback

**Card: Tokens de API**
- Title + Key icon
- Description: "Gere tokens para conectar sua landing page diretamente ao pipeline via POST."
- Input: token name + "Gerar token" button
- On creation: one-time token display in mono font + copy button + "Não será exibido novamente" warning
- Token list: name · created date · revoke button

**Card: Segurança**
- Title + Shield icon
- "RLS ativo — seus dados são isolados por usuário." info text in sage tint card
