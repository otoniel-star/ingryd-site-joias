# Ingryd Joias — Catálogo Digital & Vitrine Editorial

Catálogo digital *mobile-first* desenvolvido para a **Ingryd Joias**, projetado para oferecer uma experiência visual sofisticada com atendimento direto via **WhatsApp**, além de um painel administrativo seguro para gerenciamento prático das peças pelo celular ou computador.

---

## 💎 Visão Geral

- **Foco em Conversão:** Sem fricção de carrinho de compras ou cadastro demorado. A cliente escolhe a peça e clica em **"Pedir pelo WhatsApp"**, abrindo a conversa com o link direto da joia, nome, valor e referência já preenchidos.
- **Card de Prévia no WhatsApp:** Cada peça possui seu link exclusivo (`/joia/nome-da-peca`) com tags Open Graph que exibem automaticamente a foto real da joia, nome e preço ao compartilhar o link.
- **Design Editorial & Mobile-First:** Paleta refinada (*ivory*, *espresso* e toques dourados), tipografia clássica (Cormorant Garamond e Inter) e layout fluido otimizado para telas de smartphones.
- **Painel Administrativo Prático:** A administradora pode cadastrar, editar, ocultar e excluir joias, gerenciar até 3 fotos por peça, definir selos/destaques e atualizar o contato da loja sem precisar mexer em código.

---

## 🚀 Funcionalidades

### 1. Vitrine & Catálogo Interativo
- **Filtros Dinâmicos:** Filtro rápido por categoria (Anéis, Colares, Brincos, Pulseiras, Alianças) e por material (Ouro, Prata, Semijoia).
- **Busca em Tempo Real:** Localização instantânea por nome, categoria ou material.
- **Destaques e Selos:** Marcação de peças em destaque (priorizadas no topo da vitrine) e selos customizados (ex.: *"Mais Vendida"*, *"Lançamento"*).
- **Cards com Status:** Exibição clara de disponibilidade (*Disponível*, *Sob encomenda*, *Esgotado*), preço formatado em Reais (BRL) e tags de material.
- **Botão Compartilhar:** Uso da *Web Share API* nativa no celular (compartilhamento direto para WhatsApp e redes sociais) e cópia de link no computador.

### 2. Galeria Visual & Zoom HD
- **Carrossel de Fotos:** Suporte a até 3 fotos por peça com miniaturas e navegação por toque (*swipe*).
- **Lupa de Zoom (Desktop):** Efeito de lente de alta definição ao passar o cursor do mouse sobre a imagem.
- **Pinch-to-Zoom (Mobile):** Toque duplo e gesto de pinça para ampliar os detalhes da joia em tela cheia sem quebrar a rolagem do catálogo.

### 3. Páginas Institucionais & Suporte
- **Navegação Completa:** Cabeçalho elegante com menu responsivo e rodapé institucional.
- **Páginas Editoriais Dedicadas:**
  - `/sobre` — História, essência e valores da Ingryd Joias.
  - `/cuidados` — Guia prático de preservação de joias em ouro, prata e semijoias.
  - `/garantia` — Orientações sobre termos de garantia com canal direto de suporte.
  - `/trocas` — Política clara de trocas e devoluções.
- **Botão Direto de Dúvidas:** Botão de WhatsApp em cada página com assunto contextualizado.

### 4. Painel Administrativo (`/admin`)
- **Acesso Protegido:** Login exclusivo via Supabase Auth com validação de perfil de administradora no servidor.
- **Gestão de Peças:** Cadastro completo com nome, categoria, material, preço, status, descrição, coleção, selo e toggle de destaque.
- **Compressão Leve no Navegador:** As fotos da câmera do celular são otimizadas automaticamente antes do envio ao storage, economizando tempo e dados no 4G.
- **Gerenciador de Imagens:** Reordenação de fotos e definição visual de qual é a capa principal da peça.
- **Configurações da Loja:** Atualização rápida do número de WhatsApp e nome comercial sem tocar em código.

---

## 🔒 Segurança & Arquitetura

- **Row Level Security (RLS):** Visitantes têm permissão apenas para leitura de produtos ativos (`is_active = true`) e contato público da loja.
- **Storage Privado Seguro:** O bucket de fotos (`jewelry-images`) não fica exposto publicamente. A aplicação assina URLs temporárias apenas para as imagens de produtos visíveis.
- **Proteção Server-Side:** Operações de escrita e leitura do painel rodam com checagem de permissão de administrador no servidor (`createServerFn`). Nunca exponha a `SUPABASE_SERVICE_ROLE_KEY` no código cliente nem suba o arquivo `.env` para o GitHub.

---

## 🛠️ Tecnologias Utilizadas

- **Frontend:** React 19, TypeScript, Tailwind CSS v4.
- **Roteamento & SSR:** TanStack Start v1 / TanStack Router.
- **Banco de Dados & Autenticação:** Supabase (PostgreSQL, Supabase Auth, Supabase Storage).
- **Validação de Dados:** Zod.
- **Ícones & UI:** Lucide React, componentes shadcn/ui.
- **Manipulação de Imagens & Gestos:** `react-zoom-pan-pinch`.
- **Testes Automatizados:** Vitest.

---

## 💻 Como Rodar o Projeto Localmente

### Pré-requisitos
- [Node.js](https://nodejs.org/) (versão 20 ou superior) ou [Bun](https://bun.sh/).
- Git instalado.

### Passo a Passo

1. **Clonar o repositório:**
   ```bash
   git clone https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
   cd SEU_REPOSITORIO
