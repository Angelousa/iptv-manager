# 📺 IPTV Manager

Sistema de gestão de clientes IPTV — cadastro, vencimentos, renovações, relatórios e lembretes.

**App online:** https://angelousa.github.io/iptv-manager/

---

## ✨ O que o app faz

- **Dashboard** — contadores de ativos, a vencer, vencidos; receita e lucro ativos; lista de vencendo/vencidos
- **Clientes** — cadastro completo, busca, filtro por status, renovar +30 dias, WhatsApp, editar, excluir
- **Indicações** — ranking de quem mais indicou (pra premiação)
- **Relatórios** — receita/lucro do mês, total, por mês, últimos pagamentos (com excluir)
- **Pendentes** — clientes sem telefone/data, com botão "Completar"
- **Lembretes** — registro de envio manual, badge "✓ Lembrado", excluir individual, limpar todos
- **Login** — email/senha via Supabase Auth, sessão persistente, logout
- **PWA** — instalável no celular, tela cheia, funciona offline
- **Notificações** — alerta no navegador quando cliente vence em ≤5 dias
- **Backup** — exportar/importar JSON

---

## 🔐 Acesso

- **URL:** https://angelousa.github.io/iptv-manager/
- **Login:** email + senha cadastrados no Supabase Auth
- **Onde guardar a senha:** gerenciador de senhas (Bitwarden, 1Password, etc.) — **não** anotar no código

> ⚠️ A senha **não** está neste README. Se você esquecer, pode redefinir no painel do Supabase (Authentication → Users → seu usuário → Reset password).

---

## 🏗️ Arquitetura

GitHub Pages (frontend estático)
│
├── index.html → app completo (HTML + CSS + JS)
├── manifest.json → configuração do PWA
├── sw.js → service worker (cache offline)
├── icon-192.png → ícone do PWA
└── icon-512.png → ícone do PWA
│
▼
Supabase (backend na nuvem)
├── Auth → login (email/senha)
├── PostgreSQL → tabelas: clientes, pagamentos, lembretes_enviados
└── RLS → segurança: anon bloqueado, authenticated liberado


---

## 🗄️ Banco de dados (Supabase)

**Painel:** https://supabase.com/dashboard/project/eljsmrodwfykeffcumeh

### Tabelas

| Tabela | O que guarda |
|---|---|
| `clientes` | Nome, código, telefone, servidor, datas, aplicativo, indicação, custo, valor, observações |
| `pagamentos` | Cliente, data, valor, custo, lucro (calculado), observação |
| `lembretes_enviados` | Cliente, data do envio, tipo |

### Segurança (RLS)

- `anon` → **sem acesso** (revogado)
- `authenticated` → **acesso total** (políticas `using (true)`)
- Só quem faz login consegue ler/escrever

---

## 🚨 O que fazer se algo cair

### Supabase fora do ar
1. Acesse https://status.supabase.com
2. Se for instabilidade geral, aguarde — o app volta sozinho
3. Se for problema no seu projeto, veja o painel: https://supabase.com/dashboard/project/eljsmrodwfykeffcumeh

### GitHub Pages fora do ar
1. Acesse https://www.githubstatus.com
2. Se for instabilidade geral, aguarde
3. O app continua acessível pelo arquivo local (`index.html`), mas sem sincronizar

### Esqueci a senha
1. Acesse o painel do Supabase → **Authentication** → **Users**
2. Clique no seu usuário → **Reset password**
3. Ou crie um novo usuário

### Perdi os dados
1. O Supabase faz backup automático (plano gratuito: 7 dias)
2. No painel: **Database** → **Backups**
3. Ou use o botão **💾 Backup** do app (exporta JSON)

---

## 📱 Instalar no celular (PWA)

### Android (Chrome)
1. Abra a URL do app
2. Menu (⋮) → **Instalar app** (ou **Adicionar à tela inicial**)
3. Confirme → ícone aparece na tela inicial

### iPhone (Safari)
1. Abra a URL
2. Botão **Compartilhar** (□↑) → **Adicionar à Tela de Início**
3. Confirme → ícone aparece

---

## 💾 Backup

- **Exportar:** botão **💾 Backup** no header → baixa um JSON com todos os clientes
- **Importar:** botão **📥 Importar** → seleciona o JSON → adiciona os registros
- **Recomendação:** faça backup **toda semana** (ou antes de mudanças grandes)

> ⚠️ O backup exporta **apenas clientes**. Pagamentos e lembretes ficam só no Supabase (que já tem backup automático).

---

## 🛠️ Como atualizar o app

1. Edite o `index.html` localmente
2. Suba pro GitHub (Add file → Upload files, ou git push)
3. Aguarde 1–2 min (GitHub Pages publica)
4. **Ctrl+Shift+R** no navegador (recarrega forçado)
5. Se o PWA não atualizar, vá em **F12 → Application → Service Workers → Unregister** e recarregue

---

## 🧰 Stack

| Camada | Tecnologia |
|---|---|
| Frontend | HTML + CSS + JavaScript puro |
| Backend | Supabase (PostgreSQL + Auth + RLS) |
| Hospedagem | GitHub Pages |
| PWA | manifest.json + service worker |
| Notificações | Notification API (navegador) |

---

## 📌 Notas

- **Uso pessoal** — não é multiusuário (só você tem login)
- **Dados sensíveis** — telefones de clientes ficam no Supabase; não compartilhe a senha
- **Custo** — R$ 0/mês (GitHub Pages grátis + Supabase plano gratuito)
- **Limite do Supabase grátis** — 500 MB de banco, 2 projetos ativos, 50.000 usuários/mês

---

## 📅 Histórico

- **Dez/2026** — Versão inicial: dashboard, clientes, indicações, pendentes
- **Dez/2026** — Adicionado: PWA, relatórios, notificações, login, lembretes
- **Jan/2027** — README e documentação
