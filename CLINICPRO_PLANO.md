# ClinicPro — Plano de Desenvolvimento
> Sistema SaaS multi-tenant de agendamento para clínicas
> Stack: Next.js 14 + Supabase + Stripe + Node.js | Deploy: VPS Hostinger + PM2 + Nginx

---

## ARQUITETURA CENTRAL

### Modelo Multi-Tenant com Isolamento Total

Cada clínica é um **tenant** identificado por `clinic_id`. O isolamento é garantido por:

1. **Row Level Security (RLS) no Supabase** — nenhuma query retorna dados de outra clínica
2. **Subdomínio por clínica** — `clinicaxyz.clinicpro.com.br`
3. **JWT com `clinic_id` embutido** — token inválido = sem acesso
4. **Middleware Next.js** — valida tenant em toda requisição

```
clinicpro.com.br          → landing page / cadastro
app.clinicpro.com.br      → painel admin (você, Lorvix)
{slug}.clinicpro.com.br   → sistema exclusivo da clínica
```

---

## BANCO DE DADOS — SUPABASE

### Tabelas principais

```sql
-- Clínicas (tenants)
clinics (
  id uuid PRIMARY KEY,
  slug text UNIQUE,           -- ex: "clinica-saude-vida"
  name text,
  logo_url text,
  primary_color text,         -- personalização visual
  secondary_color text,
  plan text,                  -- basic | pro | enterprise
  stripe_customer_id text,
  stripe_subscription_id text,
  is_active boolean,
  created_at timestamptz
)

-- Usuários da clínica
clinic_users (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  email text,
  name text,
  role text,                  -- owner | receptionist | doctor
  password_hash text,
  created_at timestamptz
)

-- Profissionais (médicos, dentistas etc)
professionals (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  name text,
  specialty text,
  bio text,
  avatar_url text,
  is_active boolean
)

-- Disponibilidade dos profissionais
availability (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  professional_id uuid REFERENCES professionals,
  weekday int,                -- 0=dom, 1=seg...
  start_time time,
  end_time time,
  slot_duration int           -- minutos por consulta
)

-- Bloqueios de agenda
schedule_blocks (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  professional_id uuid REFERENCES professionals,
  start_at timestamptz,
  end_at timestamptz,
  reason text                 -- férias, reunião, feriado
)

-- Pacientes
patients (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  name text,
  phone text,
  email text,
  cpf text,
  birth_date date,
  health_plan text,           -- convênio
  notes text,
  created_at timestamptz
)

-- Agendamentos
appointments (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  patient_id uuid REFERENCES patients,
  professional_id uuid REFERENCES professionals,
  start_at timestamptz,
  end_at timestamptz,
  type text,                  -- first_visit | return | exam | procedure
  status text,                -- scheduled | confirmed | in_progress | done | cancelled | no_show
  payment_method text,        -- health_plan | private | pix | card
  notes text,
  created_at timestamptz
)

-- Fila de espera
waitlist (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  patient_id uuid REFERENCES patients,
  professional_id uuid REFERENCES professionals,
  preferred_date date,
  status text,                -- waiting | notified | scheduled
  created_at timestamptz
)

-- Log de auditoria (LGPD)
audit_log (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  user_id uuid,
  action text,
  table_name text,
  record_id uuid,
  old_data jsonb,
  new_data jsonb,
  ip_address text,
  created_at timestamptz
)
```

### Row Level Security (RLS) — CRÍTICO

```sql
-- Habilitar RLS em todas as tabelas
ALTER TABLE appointments ENABLE ROW LEVEL SECURITY;
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
ALTER TABLE professionals ENABLE ROW LEVEL SECURITY;
-- (repetir para todas as tabelas)

-- Política: usuário só vê dados da própria clínica
CREATE POLICY "tenant_isolation" ON appointments
  USING (clinic_id = (
    SELECT clinic_id FROM clinic_users
    WHERE id = auth.uid()
  ));

-- Mesma política para todas as tabelas sensíveis
```

---

## FASES DE DESENVOLVIMENTO

---

### FASE 1 — Fundação (Semana 1-2)
**Objetivo:** Sistema rodando com autenticação e isolamento

#### Prompt para Claude Code:

```
Crie um projeto Next.js 14 com App Router chamado "clinicpro".

Configuração inicial:
- Supabase para banco e auth
- TypeScript
- Tailwind CSS + Shadcn UI
- Middleware para multi-tenant por subdomínio

O middleware deve:
1. Ler o subdomínio da requisição (ex: "drcosta" de drcosta.clinicpro.com.br)
2. Buscar a clínica no Supabase pela coluna slug
3. Se não encontrar, redirecionar para 404
4. Injetar clinic_id no header para todas as rotas

Criar as tabelas SQL: clinics, clinic_users, professionals
Habilitar RLS com política de isolamento por clinic_id

Criar tela de login que:
- Valida que o usuário pertence à clínica do subdomínio
- Gera JWT com clinic_id embutido
- Redireciona para /dashboard
```

**Entregável:** Login funcionando + isolamento por subdomínio

---

### FASE 2 — Agenda (Semana 2-3)
**Objetivo:** Coração do sistema — agendamento completo

#### Prompt para Claude Code:

```
No projeto clinicpro, criar o módulo de agenda.

Tabelas: appointments, professionals, availability, schedule_blocks, patients

Telas a criar:
1. /agenda — visão semanal estilo Google Calendar
   - Coluna por profissional
   - Cards coloridos por status do agendamento
   - Clique no horário vazio abre modal de novo agendamento
   - Clique no agendamento existente abre modal de detalhes

2. Modal de novo agendamento:
   - Buscar ou criar paciente pelo nome/telefone
   - Selecionar profissional
   - Selecionar tipo (primeira consulta, retorno, exame)
   - Mostrar apenas horários disponíveis (sem conflito)
   - Selecionar convênio ou particular

3. /profissionais — CRUD de profissionais
   - Nome, especialidade, foto
   - Configurar horários disponíveis por dia da semana
   - Adicionar bloqueios de agenda

Toda query deve filtrar por clinic_id do JWT.
Usar RLS do Supabase como segunda camada de segurança.
```

---

### FASE 3 — Pacientes (Semana 3-4)
**Objetivo:** Cadastro e histórico de pacientes

#### Prompt para Claude Code:

```
Criar módulo de pacientes no clinicpro.

Telas:
1. /pacientes — listagem com busca por nome, telefone, CPF
2. /pacientes/[id] — perfil completo com:
   - Dados pessoais e contato
   - Convênio
   - Histórico de consultas (todas as passadas)
   - Próximas consultas agendadas
   - Campo de observações internas
   - Botão "Novo agendamento" que pré-preenche o paciente

Implementar busca rápida global (Cmd+K):
- Digitar nome ou telefone
- Resultados em tempo real
- Clicar abre perfil do paciente ou agenda consulta

LGPD: todas as alterações em dados de pacientes
devem ser registradas na tabela audit_log com
old_data e new_data em JSON.
```

---

### FASE 4 — Comunicação (Semana 4-5)
**Objetivo:** Lembretes automáticos e confirmações

#### Prompt para Claude Code:

```
Criar sistema de notificações automáticas no clinicpro.

Usar Twilio (WhatsApp/SMS) ou Evolution API para WhatsApp.

Criar tabela notification_templates:
- clinic_id
- type (confirmation | reminder_24h | reminder_2h | cancellation)
- channel (whatsapp | sms | email)
- message_template (com variáveis: {{patient_name}}, {{date}}, {{time}}, {{professional}})

Criar cron job com node-cron que roda a cada hora:
1. Busca agendamentos confirmados para as próximas 24h → envia lembrete
2. Busca agendamentos confirmados para as próximas 2h → envia lembrete
3. Nunca envia duplicado (coluna notified_24h, notified_2h boolean)

Tela /configuracoes/notificacoes:
- Ativar/desativar cada tipo de notificação
- Editar template da mensagem por tipo
- Testar envio com número próprio
```

---

### FASE 5 — Personalização Visual (Semana 5)
**Objetivo:** Cada clínica com sua identidade

#### Prompt para Claude Code:

```
Implementar personalização visual por tenant no clinicpro.

Na tabela clinics já existem: primary_color, secondary_color, logo_url, name

Criar sistema de tema dinâmico:
1. Middleware lê as cores da clínica e injeta como CSS variables no <head>
2. Tailwind usa var(--primary) e var(--secondary) nos componentes principais
3. Logo da clínica aparece no sidebar e na tela de login

Tela /configuracoes/aparencia (só para role=owner):
- Upload de logo (salvar no Supabase Storage)
- Picker de cor primária e secundária
- Preview em tempo real de como ficará
- Salvar altera imediatamente para todos os usuários da clínica

O sistema de login de cada subdomínio deve mostrar
o logo e cores da clínica, não a marca ClinicPro.
```

---

### FASE 6 — Financeiro Básico (Semana 6)
**Objetivo:** Controle de pagamentos e relatórios

#### Prompt para Claude Code:

```
Criar módulo financeiro básico no clinicpro.

Tabela financial_records:
- clinic_id, appointment_id, patient_id
- amount, payment_method (pix | card | health_plan | cash)
- status (pending | paid | cancelled)
- paid_at, notes

Telas:
1. /financeiro — listagem diária/semanal/mensal
   - Filtro por período, profissional, convênio
   - Total recebido, total pendente, total cancelado
   - Exportar CSV

2. /relatorios:
   - Taxa de ocupação por profissional (%)
   - Taxa de faltas (no-show %)
   - Procedimentos mais realizados
   - Receita por convênio vs particular
   - Gráfico de agendamentos por mês

3. Ao finalizar consulta, abrir modal:
   - Confirmar forma de pagamento
   - Valor cobrado
   - Registra automaticamente no financeiro
```

---

### FASE 7 — Painel Admin Lorvix (Semana 7)
**Objetivo:** Você gerencia todas as clínicas

#### Prompt para Claude Code:

```
Criar painel administrativo em app.clinicpro.com.br
Acesso apenas com seu email (admin master).

Telas:
1. /admin/clinicas — listar todas as clínicas
   - Nome, plano, status, data de cadastro
   - Número de agendamentos no mês
   - Botão para acessar como a clínica (impersonation)

2. /admin/clinicas/nova — cadastrar nova clínica
   - Nome, slug, email do responsável
   - Plano (basic | pro | enterprise)
   - Gera senha temporária e envia por email

3. /admin/financeiro:
   - MRR (receita recorrente mensal)
   - Clínicas ativas vs inativas
   - Próximas renovações Stripe

4. Integração Stripe:
   - Webhook para ativar/desativar clínica conforme pagamento
   - Planos: Basic R$197/mês | Pro R$397/mês | Enterprise R$797/mês
```

---

### FASE 8 — Atendente IA WhatsApp 24h (Semana 8-9)
**Objetivo:** IA que agenda consultas automaticamente pelo WhatsApp, sem recepcionista

#### Como funciona:

```
Paciente manda mensagem no WhatsApp da clínica
       ↓
Evolution API recebe e envia para webhook do ClinicPro
       ↓
Backend identifica a clínica pelo número de WhatsApp
       ↓
IA (Claude/OpenAI) processa a mensagem com contexto da clínica
       ↓
IA consulta API interna: horários, profissionais, convênios
       ↓
IA responde e agenda direto no sistema se o paciente confirmar
       ↓
Agendamento aparece na agenda da recepcionista em tempo real
```

#### Prompt para Claude Code:

```
Criar módulo de Atendente IA WhatsApp no clinicpro.

Tabelas novas:
- whatsapp_numbers (clinic_id, phone_number, evolution_instance, is_active)
- whatsapp_conversations (clinic_id, patient_phone, messages jsonb, status)
- whatsapp_ai_config (clinic_id, ai_name, welcome_message, business_hours,
                      out_of_hours_message, human_takeover_keyword)

Webhook POST /api/whatsapp/webhook:
1. Recebe mensagem da Evolution API
2. Identifica clínica pelo número destino
3. Carrega histórico da conversa (últimas 10 mensagens)
4. Monta contexto para a IA com:
   - Nome e especialidades da clínica
   - Convênios aceitos
   - Profissionais disponíveis
   - Horários livres dos próximos 7 dias (via API interna)
   - Histórico da conversa atual
5. Envia para OpenAI com system prompt da clínica
6. IA decide: responder / buscar horários / confirmar agendamento / transferir humano
7. Se IA criar agendamento → inserir em appointments com source='whatsapp_ai'
8. Resposta enviada de volta pelo Evolution API

System prompt base da IA:
"Você é {ai_name}, atendente virtual da {clinic_name}.
Sua função é agendar consultas, tirar dúvidas sobre horários,
especialidades e convênios. Seja simpático e objetivo.
Ao agendar, sempre confirme: nome completo, data, horário e profissional.
Se o paciente digitar '{human_takeover_keyword}', transfira para humano.
Nunca invente informações. Se não souber, diga que vai verificar."

API interna GET /api/internal/availability?clinic_id=&professional_id=&date=
→ retorna horários livres (usada pela IA)

API interna POST /api/internal/appointments
→ cria agendamento (usada pela IA após confirmação)

Tela /configuracoes/whatsapp (role=owner):
- Conectar número WhatsApp via QR Code (Evolution API)
- Definir nome da IA (ex: "Clara", "Sofia", "Atendente")
- Editar mensagem de boas-vindas
- Definir horário comercial
- Editar mensagem fora do horário
- Definir palavra para transferir ao humano (ex: "atendente")
- Ativar/desativar IA
- Ver histórico de conversas

Tela /whatsapp/conversas:
- Listar conversas ativas
- Ver histórico completo de cada conversa
- Botão "Assumir conversa" (desativa IA para aquele contato)
- Indicador se foi agendado pela IA ou não
```

**Entregável:** Paciente manda mensagem no WhatsApp → IA agenda → aparece na agenda

#### Considerações importantes:

- Cada clínica precisa de um número WhatsApp próprio (chip separado)
- Evolution API roda no mesmo VPS ou em instância separada
- Conversas ficam salvas para auditoria e treinamento
- Recepcionista pode assumir qualquer conversa a qualquer momento
- Fora do horário comercial: IA continua atendendo e agendando normalmente

---

### FASE 8 — Atendente IA WhatsApp 24h (Semana 8-9)
**Objetivo:** IA que agenda consultas pelo WhatsApp automaticamente, sem recepcionista

#### Como funciona:

```
Paciente manda mensagem no WhatsApp da clínica
        ↓
Evolution API recebe e repassa para o backend
        ↓
Backend consulta histórico da conversa + dados da clínica
        ↓
OpenAI (GPT-4o) ou Claude decide a ação
        ↓
Se for agendamento → chama API interna do ClinicPro
        ↓
Confirma pro paciente e registra no sistema
```

#### Tabelas adicionais:

```sql
-- Configuração da IA por clínica
whatsapp_config (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  phone_number text,            -- número do WhatsApp da clínica
  evolution_instance text,      -- instância na Evolution API
  is_active boolean,
  ai_name text,                 -- nome da atendente: "Sofia", "Clara"...
  clinic_info text,             -- contexto: especialidades, convênios, endereço
  business_hours text,          -- horário de funcionamento humano
  handoff_message text          -- msg quando transfere pro humano
)

-- Histórico de conversas
whatsapp_conversations (
  id uuid PRIMARY KEY,
  clinic_id uuid REFERENCES clinics,
  patient_phone text,
  messages jsonb,               -- array de {role, content, timestamp}
  last_message_at timestamptz,
  status text                   -- active | handed_off | resolved
)
```

#### Prompt para Claude Code:

```
Criar módulo de Atendente IA WhatsApp no clinicpro.

Integração com Evolution API para receber e enviar mensagens WhatsApp.

Criar endpoint POST /api/whatsapp/webhook que:
1. Recebe mensagem do paciente via Evolution API
2. Busca ou cria registro em whatsapp_conversations
3. Monta histórico da conversa (últimas 20 mensagens)
4. Chama OpenAI com system prompt personalizado da clínica
5. Se a IA identificar intenção de agendamento:
   - Chama GET /api/appointments/available para ver horários
   - Chama POST /api/appointments para criar agendamento
   - Confirma pro paciente com data, hora e profissional
6. Salva resposta no histórico
7. Envia resposta via Evolution API

System prompt da IA deve incluir:
- Nome da atendente (configurável por clínica)
- Especialidades e profissionais disponíveis
- Convênios aceitos
- Endereço e horário de funcionamento
- Regra: fora do horário comercial, informa e agenda assim mesmo
- Regra: se não souber responder, transfere pro humano com aviso

Criar tela /configuracoes/whatsapp:
- Conectar número WhatsApp (QR Code da Evolution API)
- Definir nome da atendente IA
- Editar informações da clínica que a IA usa
- Ver histórico de conversas em tempo real
- Botão "Assumir conversa" para recepcionista entrar manualmente
- Ativar/desativar IA (modo só humano)

A IA nunca deve inventar informações.
Se não souber o horário disponível, consulta a API antes de responder.
```

#### Fluxo de conversa exemplo:

```
Paciente: "Oi, quero marcar uma consulta com o Dr. Carlos"
IA:       "Olá! Sou a Sofia, atendente da Clínica Saúde Total 😊
           O Dr. Carlos tem disponibilidade na terça (29/04) às 14h
           ou quinta (01/05) às 10h. Qual prefere?"
Paciente: "Terça às 14h"
IA:       "Perfeito! Para confirmar, qual seu nome completo e telefone?"
Paciente: "João Silva, 27999998888"
IA:       "Agendado! ✅
           📅 Terça, 29/04 às 14h
           👨‍⚕️ Dr. Carlos Souza
           📍 Rua das Flores, 123
           Você receberá um lembrete 24h antes. Até lá!"
```

#### Variáveis adicionais:

```env
EVOLUTION_API_URL=
EVOLUTION_API_KEY=
OPENAI_API_KEY=
```

---

## SEGURANÇA — CHECKLIST COMPLETO

### Camadas de proteção

```
Camada 1: Subdomínio → identifica o tenant
Camada 2: Middleware Next.js → valida tenant existe
Camada 3: JWT → clinic_id embutido e assinado
Camada 4: RLS Supabase → banco rejeita query de outro tenant
Camada 5: Audit log → toda alteração registrada
```

### Implementar desde a Fase 1:

- [ ] HTTPS obrigatório (Certbot já configurado no VPS)
- [ ] Rate limiting nas rotas de login (max 5 tentativas)
- [ ] Senhas com bcrypt (min 12 caracteres)
- [ ] JWT com expiração de 8h + refresh token
- [ ] Headers de segurança (CSP, HSTS, X-Frame-Options)
- [ ] Variáveis de ambiente nunca no código
- [ ] Logs de acesso com IP
- [ ] Backup automático Supabase diário

### LGPD:
- [ ] Política de privacidade por clínica
- [ ] Paciente pode solicitar exclusão dos dados
- [ ] Audit log de todas as alterações em dados pessoais
- [ ] Dados exportáveis em CSV

---

## ESTRUTURA DE ARQUIVOS

```
clinicpro/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx
│   ├── (clinic)/               ← rotas da clínica
│   │   ├── agenda/page.tsx
│   │   ├── pacientes/
│   │   ├── profissionais/
│   │   ├── financeiro/
│   │   └── configuracoes/
│   └── (admin)/                ← painel Lorvix
│       └── admin/
├── middleware.ts                ← tenant resolution
├── lib/
│   ├── supabase.ts
│   ├── auth.ts
│   └── tenant.ts
└── components/
    ├── agenda/
    ├── patients/
    └── ui/
```

---

## VARIÁVEIS DE AMBIENTE

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
TWILIO_ACCOUNT_SID=          # para SMS
TWILIO_AUTH_TOKEN=
EVOLUTION_API_URL=           # ex: http://localhost:8080
EVOLUTION_API_KEY=
OPENAI_API_KEY=              # para IA do WhatsApp
BASE_DOMAIN=clinicpro.com.br
ADMIN_EMAIL=seu@email.com
```

---

## PLANOS E PREÇOS SUGERIDOS

| Plano | Preço | Profissionais | Pacientes | Notificações | IA WhatsApp 24h |
|-------|-------|---------------|-----------|--------------|-----------------|
| Basic | R$197/mês | até 2 | ilimitado | Email | ❌ |
| Pro | R$397/mês | até 5 | ilimitado | WhatsApp + Email | ✅ |
| Enterprise | R$797/mês | ilimitado | ilimitado | WhatsApp + SMS + Email | ✅ personalizada |

> A IA WhatsApp também pode ser oferecida como add-on: **+R$150/mês** para clientes Basic.

---

## ORDEM DE EXECUÇÃO NO CLAUDE CODE

1. Fase 1 → testar login + isolamento com 2 clínicas fictícias
2. Fase 2 → testar agendamento completo
3. Fase 3 → cadastro de pacientes + histórico
4. Fase 5 → personalização visual (rende demo incrível para vender)
5. Fase 4 → notificações automáticas WhatsApp
6. Fase 8 → atendente IA WhatsApp 24h
7. Fase 6 → financeiro e relatórios
8. Fase 7 → painel admin Lorvix

> Dica: depois da Fase 3 já dá pra mostrar para potenciais clientes e fechar os primeiros contratos.
> Depois da Fase 8 o produto se vende sozinho — nenhum concorrente pequeno oferece isso.

---

## ⚠️ LEMBRETE IMPORTANTE — FALAR PARA O CLAUDE CODE NA FASE 1

O RLS usa `auth.uid()` do Supabase Auth. Isso significa que o backend deve autenticar via Supabase Auth.

**Cole isso no início da conversa com o Claude Code na Fase 1:**

> "O banco usa Supabase Auth com RLS. A função `get_clinic_id()` já está criada no banco e retorna o `clinic_id` do usuário logado via `auth.uid()`. Toda autenticação deve passar pelo Supabase Auth."
