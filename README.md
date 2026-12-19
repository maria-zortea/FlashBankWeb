# FlashBank Web

O FlashBank Web é um projeto acadêmico de internet banking que une a agilidade das fintechs com a proximidade e transparência das cooperativas de crédito. A interface foi projetada com foco em usabilidade, acessibilidade e atalhos inteligentes para facilitar a rotina financeira no desktop, livre de poluição visual ou anúncios indesejados.

## Funcionalidades 

* **Autenticação:** Tela de login com alternância de visibilidade de senha, criação e troca de contas. A sessão e os dados são persistidos localmente via localStorage.
* **Dashboard:** Resumo claro do saldo disponível com rendimento mensal, atalho para extrato, cartão ativo em destaque, grade de ações rápidas e últimas movimentações financeiras.
* **Pix:** Área dedicada para envio, recebimento e gerenciamento de transferências.
* **Cartões:** Visualização de limite utilizado e disponível com barra de progresso, status da fatura, benefícios e serviços rápidos.
* **Investimentos:** Painel completo com total investido, rendimento nos últimos 12 meses, gráfico de evolução patrimonial por período, distribuição da carteira por categoria e tabela de produtos.
* **Cofrinhos:** Organização de metas financeiras individuais com barras de progresso e funcionalidade interativa para guardar dinheiro.
* **Crédito:** Área voltada para consulta e acompanhamento de opções de crédito.
* **Minha Conta e Privacidade:** Dados pessoais ocultos por padrão para prevenção contra exposição indesejada, além de atalhos de segurança e privacidade.

## Tecnologias Utilizadas

* **React**
* **Vite**
* **HTML5, CSS3 & JavaScript**
* **LocalStorage API**

## Arquitetura do Projeto

O código fonte foi organizado separando responsabilidades entre componentes, páginas, dados e regras de negócio:

```text
FlashBankWeb/
├── index.html                  
├── vite.config.js              # Configurações do Vite
├── package.json                # Dependências e scripts do projeto
├── eslint.config.js            # Configuração de padronização de código
├── public/                     # Arquivos estáticos servidos diretamente 
├── pages/                      # Páginas HTML de entrada das demais telas
│   ├── home.html
│   ├── pix.html
│   ├── cartoes.html
│   ├── investimentos.html
│   ├── cofrinhos.html
│   ├── credito.html
│   └── minha-conta.html
├── css/                        # Estilização modularizada
│   ├── base/                   # Reset, tokens de design e tipografia
│   ├── components/             # Estilos de botões, cards, inputs, badges e ícones
│   ├── layout/                 # Estrutura global 
│   ├── pages/                  # Estilos específicos de cada tela
│   └── main.css                # Importação central de estilos
└── src/
    ├── assets/icons/           # Ícones da interface
    ├── components/             # Componentes compartilhados 
    ├── data/                   # Dados demonstrativos em JSON 
    ├── lib/                    # Regras centrais 
    ├── pages/                  # Telas React 
    ├── Login.jsx               # Componente principal da tela de Login
    └── main.jsx              # Pontos de montagem React para cada página HTML
```

## Como Rodar o Projeto

Antes de começar, certifique-se de ter instalado:
* Node.js, compatível com a versão do Vite instalada.
* Gerenciador de pacotes `npm` ou `yarn`

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/maria-zortea/FlashBankWeb.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd FlashBankWeb

3. **Instale as dependências:**
   ```bash
   npm install
   ```

4. **Inicie o servidor de desenvolvimento do Vite:**
   ```bash
   npm run dev
   ```

5. O Vite informa o endereço local no terminal. Para gerar e visualizar a versão de produção:

   ```sh
   npm run build
   npm run preview
   ```

O login fica em `index.html`. Cada tela interna tem um HTML em `pages/` que carrega sua entrada React correspondente em `src/`.

## Login de demonstração

CPF `123.456.789-09` · senha `12345678`.

Também é possível criar contas pela tela de login. O cadastro, a sessão e os dados de cada conta são armazenados no `localStorage` do navegador e separados pelo CPF. Como não há servidor, esse fluxo serve apenas para demonstração; não use dados reais nem senhas importantes.


Não há backend: o usuário de demonstração e os dados das telas são fixtures locais. O estado editável fica no `localStorage` do navegador.

## Autores
Projeto desenvolvido por:
* Eduardo Jones Uhlmann
* Maria Eduarda Zanin Zortea
* Ruan Carlos Kestring
