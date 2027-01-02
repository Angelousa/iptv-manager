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
