# Capa

**Centro Universitário SENAC** — Análise e Desenvolvimento de Sistemas

**Trabalho Final: Site com Bento Grid Design (tema: Jogos)**

Integrantes:
- Andrey Trudes
- Breno Escobar
- Eduardo Bispo
- Leticia Gabriellen
- Matheus Pompei
- Rodrigo Barbosa
- Thiago Soares

---

# 1. O que é o Bento Grid Design

Bento Grid é uma técnica de layout inspirada nas marmitas japonesas (*bento*), onde cada compartimento tem um tamanho diferente. Na web, a ideia é a mesma: a página é dividida em cards de tamanhos variados dentro de uma grade, e cada card mostra uma informação diferente.

Essa técnica ficou popular em sites de tecnologia, como nas páginas de produto da Apple, e é bastante usada hoje em dia em portfólios e landing pages.

## Por que é importante no desenvolvimento web

- **Organização visual:** cada assunto fica em seu próprio bloco, facilitando a leitura.
- **Hierarquia:** cards maiores chamam mais atenção, então dá para destacar o que é mais importante.
- **Responsividade:** como usa CSS Grid, a grade se adapta ao tamanho da tela: no computador a página inicial usa 4 colunas e, em telas de até 700px (celular), os cards ficam empilhados em uma coluna.
- **Fácil de manter:** adicionar ou tirar um card não quebra o resto da página.
- **Visual moderno:** deixa a página bonita e limpa sem precisar de frameworks complexos.

---

# 2. Trecho do código

## 2.1 A grade Bento (`css/styleindex.css`)

Esse é o trecho principal que cria o layout Bento Grid na página inicial, definindo 4 colunas e o mapa de áreas dos cards:

```css
.bento {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
  /* "." = célula livre: os 4 cards de jogos entram nelas em ordem */
  grid-template-areas:
    "principal .        .        num1"
    "principal ranking  ranking  num2"
    ".         ranking  ranking  ."
    "generos   generos  chamada  chamada";
}

.principal { grid-area: principal; }
.avaliacao { grid-area: num1; }
.jogadores { grid-area: num2; }
.top3      { grid-area: ranking; }
.generos   { grid-area: generos; }
.avalie    { grid-area: chamada; }
```

## 2.2 Responsividade (`css/styleindex.css`)

Em telas menores (celular), a grade muda para uma coluna só e libera as áreas fixas para os cards ficarem empilhados:

```css
@media (max-width: 700px) {
  .bento {
    grid-template-columns: 1fr;
    grid-template-areas: none;
  }
  .bento > * {
    grid-area: auto;
  }
}
```

## 2.3 Exemplo de card no HTML (`index.html`)

```html
<main class="bento">
  <section class="card principal azul">
    <img src="img/zelda.jpg" alt="Zelda: Tears of the Kingdom" />
    <span class="selo">Game do mês</span>
    <div class="nota-grande">9.8</div>
    <h2>Zelda: Tears of the Kingdom</h2>
    <p>Exploração, criatividade e um mundo que parece infinito.</p>
    <button id="btn-analise">Leia a análise</button>
  </section>
</main>
```

## 2.4 Botão de curtir e pop-up de análise (`script.js`)

Nas páginas de notícias e rankings, cada card tem um botão de curtir; na página inicial, o card principal abre uma janela (`<dialog>`) com a análise do jogo:
Usamos o `<dialog>` porque ele já permanece oculto até que o `showModal()` seja chamado. Esse método adiciona o atributo `open` ao `<dialog>`, tornando-o visível.

```js
var botoes = document.querySelectorAll(".btn-curtir");

for (var i = 0; i < botoes.length; i++) {
  botoes[i].onclick = function () {
    var span = this.querySelector(".curtidas");
    span.textContent = Number(span.textContent) + 1;
  };
}

const botao = document.getElementById("btn-analise");
const popup = document.getElementById("popup-analise");
const fechar = document.getElementById("fechar-analise");

if (botao && popup && fechar) {
botao.addEventListener("click", () => popup.showModal());
fechar.addEventListener("click", () => popup.close());
}
```

---

# 3. Explicação do funcionamento

## CSS (Bento Grid)

- `display: grid` transforma o `<main class="bento">` em uma grade.
- `grid-template-columns: repeat(4, 1fr)` cria 4 colunas de tamanho igual (`1fr` significa uma fração igual do espaço disponível).
- `gap: 14px` define o espaçamento entre os cards.
- `grid-template-areas` desenha o mapa do layout por nomes: por exemplo, `principal` ocupa 2 linhas na primeira coluna, `ranking` ocupa um bloco 2x2 no centro, e `generos` e `chamada` ocupam 2 colunas cada um na base. Os pontos (`.`) representam espaços livres preenchidos automaticamente pelos 4 cards de jogos (`.cartao-jogos`).
- Cada seção recebe sua posição com `grid-area` (ex.: `.principal { grid-area: principal; }`).
- O `@media (max-width: 700px)` detecta telas pequenas, muda a grade para 1 coluna (`1fr`) e desativa as áreas (`grid-template-areas: none`), empilhando os cards na vertical.

## JavaScript

- `document.querySelectorAll(".btn-curtir")` seleciona todos os botões de curtir da página.
- O laço `for` percorre cada botão e configura o evento `onclick`.
- Ao clicar, `this.querySelector(".curtidas")` pega o contador daquele botão específico, `Number(span.textContent) + 1` converte o texto em número e soma 1.
- Na página inicial, `getElementById` pega o botão de análise (`btn-analise`), a tag `<dialog>` (`popup-analise`) e o botão de fechar (`fechar-analise`). Os métodos nativos `showModal()` e `close()` abrem e fecham o pop-up ao clicar.
- O if (`botao && popup && fechar`) garante que o pop-up só seja configurado quando esses elementos existem. Como o script.js é carregado em todas as páginas, sem essa verificação as outras páginas dariam erro no console.

## HTML e navegação

O site tem 4 páginas:
- **index.html** — página inicial em Bento Grid com destaque do mês (com pop-up de análise), estatísticas, Top 3 da semana, cards de jogos, lista de gêneros e um card de chamada para avaliar jogos.
- **noticias.html** — notícias de PC e consoles com avaliações e botão de curtir.
- **jogos.html** — rankings de jogos por gênero com botão de curtir em cada jogo.
- **equipe.html** — integrantes do grupo e tecnologias usadas.

Todas as páginas compartilham o mesmo cabeçalho de navegação (destacando a página ativa com a classe `.ativo`), o mesmo rodapé, o CSS base (`css/style.css`) e o arquivo `script.js`. Os ícones vêm da biblioteca Boxicons, carregada via CDN.

O layout Bento Grid é aplicado na página inicial. As demais páginas usam listas de cards, grade de 3 colunas (rankings) e flexbox (equipe).