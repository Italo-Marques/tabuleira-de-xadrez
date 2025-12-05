# ♟️ Tabuleiro de Xadrez Interativo Simples (HTML, Tailwind CSS, JavaScript)

Este projeto é uma implementação minimalista e interativa de um tabuleiro de xadrez usando tecnologias de front-end padrão. Ele foca na **estrutura** e na **manipulação do estado** do tabuleiro, permitindo que o usuário clique e mova as peças.

## ✨ Funcionalidades

* **Renderização Dinâmica:** O tabuleiro é gerado e preenchido dinamicamente com base em um array JavaScript.
* **Design Responsivo:** Utiliza **Tailwind CSS** para um layout limpo, moderno e responsivo, adaptando-se a diferentes tamanhos de tela.
* **Interatividade Básica:** Permite a **seleção de uma peça** e o **movimento para qualquer casa de destino** com um segundo clique (a lógica de movimento é intencionalmente simplificada, ignorando as regras oficiais do xadrez).
* **Peças Unicode:** Utiliza caracteres **Unicode** para representar as peças de xadrez.

## 🚀 Como Executar

1.  **Clone o repositório:**
    ```bash
    git clone [SEU_LINK_DO_REPOSITÓRIO]
    cd [NOME_DO_SEU_REPOSITÓRIO]
    ```
2.  **Abra o arquivo `index.html`** no seu navegador. O código JavaScript está incorporado no próprio arquivo, não sendo necessário um servidor ou etapas de compilação adicionais.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estrutura base da página.
* **Tailwind CSS:** Framework CSS para estilização rápida e responsiva (carregado via CDN).
* **JavaScript (ES6+):** Lógica de renderização do tabuleiro e manipulação de eventos de clique.

## 📝 Estrutura do Código

A lógica central está na função `handleCellClick(row, col)` dentro da tag `<script>`:

1.  **Seleção:** Se `selectedPiece` for nulo e a casa clicada contiver uma peça, a peça é selecionada.
2.  **Movimento:** Se `selectedPiece` não for nulo, a peça selecionada é movida para a nova casa (`boardState[row][col] = selectedPieceValue`), e a casa de origem é zerada (`boardState[originRow][originCol] = null`).
3.  **Renderização:** A função `renderBoard()` é chamada após cada seleção ou movimento para atualizar o visual do tabuleiro.

## 💡 Próximos Passos (Melhorias Sugeridas)

* Implementar a **lógica completa das regras de movimento** para cada tipo de peça (Rei, Dama, Torre, etc.).
* Adicionar **lógica de turnos** (Brancas vs. Pretas).
* Incluir a detecção de **Xeque e Xeque-Mate**.
* **Separar** o CSS e o JavaScript em arquivos externos para melhor organização.

---

**Autor:** [Seu Nome/Nome de Usuário]