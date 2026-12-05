# ingryd-site-joias
# Ingryd Joias — Catálogo Digital & Vitrine Editorial

Catálogo digital mobile-first desenvolvido para a **Ingryd Joias**, projetado para oferecer uma experiência visual sofisticada com pedidos e atendimento direto via **WhatsApp**, além de um painel administrativo protegido para gerenciamento prático do acervo pelo celular ou computador.

---

## 💎 Visão Geral

- **Foco em Conversão:** Sem fricção de carrinho ou checkout burocrático. O cliente escolhe a peça e clica em **"Pedir pelo WhatsApp"**, abrindo a conversa com o nome da joia, valor e referência já preenchidos.
- **Design Editorial & Mobile-First:** Paleta refinada (*ivory*, *espresso* e toques dourados), tipografia clássica (Cormorant Garamond e Inter) e layout fluido para telas de smartphones.
- **Painel Administrativo Prático:** A administradora pode cadastrar, editar, ocultar e excluir joias, reordenar fotos e alterar o contato da loja sem precisar programar.

---

## 🚀 Funcionalidades por Ciclo (PDCA)

### Ciclo 1 — Vitrine & Catálogo Interativo
- **Filtros Dinâmicos:** Filtro por categoria (Anéis, Colares, Brincos, Pulseiras, Alianças) e por material (Ouro, Prata, Semijoia).
- **Busca em Tempo Real:** Campo de busca por nome, categoria ou material.
- **Cards de Produto:** Exibição com status (*Disponível*, *Sob encomenda*, *Esgotado*), preço formatado em Real (BRL) e tags de material.
- **Link Inteligente do WhatsApp:** Geração automática da mensagem personalizada de interesse ou lista de espera.

### Ciclo 2 — Supabase & Gestão Administrativa
- **Banco de Dados Relacional:** PostgreSQL no Supabase com tabelas `products`, `store_settings`, `profiles` e controle de permissões (`user_roles`).
- **Painel `/admin` Protegido:** Login exclusivo via Supabase Auth com proteção de rota e bloqueio de cadastro público.
- **Gerenciamento de Produtos:** Cadastro completo com nome, categoria, material, preço, status, descrição e visibilidade instantânea.
- **Upload com Compressão Leve:** Redimensionamento automático no navegador antes do envio ao bucket (redução para ~1600 px e qualidade 86%), economizando franquia de dados no 4G.
- **Configurações da Loja:** Campo direto no painel para atualizar o WhatsApp e o nome da loja sem alterar código.

### Ciclo 3 — Qualidade Visual & Institucional
- **Carrossel de Fotos:** Suporte a até 3 fotos por peça com miniaturas e navegação por toque (swipe).
- **Lente de Zoom (Desktop):** Efeito de lupa de alta precisão ao passar o cursor do mouse sobre a peça.
- **Pinch-to-Zoom (Mobile):** Toque duplo e gesto de pinça para ampliar os detalhes da joia em tela cheia sem travar a rolagem da página.
- **Gestão de Foto Principal:** Opção no painel para reordenar fotos e definir qual será a capa da vitrine.
- **Páginas Institucionais:** Rotas dedicadas com padrão visual editorial:
  - `/sobre` — História e posicionamento da marca.
  - `/cuidados` — Guia de conservação de joias e semijoias.
  - `/garantia` — Orientações de garantia com canal direto de suporte.
  - `/trocas` — Política clara de trocas e devoluções.
- **SEO & Open Graph:** Títulos, descrições e capas configuradas para prévias elegantes ao compartilhar no WhatsApp e redes sociais.

---

## 🔒 Segurança & Arquitetura

- **Row Level Security (RLS):** Visitantes têm permissão apenas para leitura de produtos ativos (`is_active = true`) e contato público da loja.
- **Fotos em Storage Privado:** O bucket `jewelry-images` não fica exposto publicamente. A aplicação assina URLs temporárias apenas para as imagens de produtos visíveis.
- **Funções de Servidor Autenticadas:** Operações administrativas rodam com checagem de permissão de `admin` no lado do servidor.

---

## 🛠️ Tecnologias Utilizadas

- **Frontend:** React 19, TypeScript, Tailwind CSS v4.
- **Roteamento & SSR:** TanStack Start v1 / TanStack Router.
- **Backend & Auth:** Supabase (PostgreSQL, Supabase Auth, Storage).
- **Ícones & Componentes:** Lucide React, componentes shadcn/ui.
- **Zoom & Gestos:** `react-zoom-pan-pinch`.
- **Testes:** Vitest (testes unitários de filtros, WhatsApp, regras de acesso e validações Zod).

---

## 💻 Como Rodar Localmente no VS Code

### Pré-requisitos
- Node.js (versão 20 ou superior) ou Bun.
- Git instalado.

### Passo a Passo

1. **Clonar o repositório:**
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO_GITHUB>
   cd <NOME_DO_REPOSITORIO>
