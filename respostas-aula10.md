Etapa 1: Configure o modelo de caixas

* **Amostra `.caixa-conteudo` (`content-box`):**
  * **Largura do conteúdo:** `240px`
  * **Largura até a borda:** `240 + 20 + 20 + 4 + 4 = 288px` (soma o conteúdo, os dois paddings e as duas bordas)
  * **Extensão total (com margens):** `288 + 12 + 12 = 312px`

* **Amostra `.caixa-borda` (`border-box`):**
  * **Largura do conteúdo:** `240 - 20 - 20 - 4 - 4 = 192px` (o padding e a borda são descontados de dentro dos 240px)
  * **Largura até a borda:** `240px`
  * **Extensão total (com margens):** `240 + 12 + 12 = 264px`

---

## Etapa 2: Defina largura, cartões e margens

* **Intervalo entre os parágrafos:** O espaço ficou em **`40px`** (e não `64px`). Isso acontece porque margens verticais vizinhas se sobrepõem (colapso de margens) e vale apenas a maior delas (`40px`).
* **Comparação com a Etapa 1:** Margens verticais se sobrepõem, mas margens horizontais sempre se somam (como os `12px + 12px = 24px` da Etapa 1).
* **Cartões:** Usando `min-height: 10rem` sem travar o `height`, o cartão tem um tamanho mínimo bonito, mas cresce junto com o texto se houver muito conteúdo.

---

## Etapa 3: Compare `em` e `rem`

* **Fonte raiz (`html`):** `16px`.
* **Com fonte de `20px` nas amostras:**
  * `.unidade-em` (`1em`): **`20px`** (usa a fonte do próprio elemento).
  * `.unidade-rem` (`1rem`): **`16px`** (usa a fonte da raiz `html`).
* **Depois de mudar a fonte das amostras para `24px`:**
  * `.unidade-em` (`1em`): mudou para **`24px`** (acompanhou a fonte local).
  * `.unidade-rem` (`1rem`): continuou **`16px`** (só muda se alterar o `html`).

---

## Etapa 4: Teste dimensões percentuais

* **Tamanho do filho (`.medida-filho`):** `120px` de largura (`50%` de `240px`) por `80px` de altura (`50%` de `160px`).
* **Trocando a altura do pai para `auto`:** A largura do filho continua `120px`, mas a altura encolhe para o tamanho da linha de texto. A altura em porcentagem só funciona quando o pai tem uma altura fixa definida; se o pai depende do conteúdo (`auto`), o navegador não tem como calcular a porcentagem.
* **Função de `max-width: 100%`:** Impede que o pai passe da largura da tela quando a janela ficar menor que `240px`, evitando barra de rolagem horizontal.

---

## Etapa 5: Controle o conteúdo excedente

* **Comparando `overflow` em `.avisos`:**
  * `visible`: O texto vaza para fora da caixa por cima do resto da página.
  * `hidden`: Corta o texto que sobra e não mostra barra de rolagem.
  * `clip`: Também corta o texto que sobra sem barra de rolagem.
  * `scroll`: Mostra barras de rolagem o tempo todo, mesmo sem precisar.
  * `auto`: Mostra a barra de rolagem só quando o texto passa da altura máxima (`9rem`).
* **Diferença entre `hidden` e `clip`:** O `hidden` esconde a barra, mas ainda permite rolar o conteúdo usando código (JavaScript) ou foco de teclado. Já o `clip` trava totalmente qualquer tipo de rolagem e apenas corta a imagem/texto na borda.
* **Teclado:** Com `tabindex="0"`, é possível selecionar a caixa usando a tecla `Tab` e ler todo o texto usando as setas para cima e para baixo.

---

## Etapa 6: Compare fluxo normal e posicionamento relativo

* **Reserva espaço no fluxo:**
  * `static`: Reserva espaço e ignora `top` e `left`.
  * `relative`: Move visualmente, mas continua reservando seu espaço original na página.
  * `absolute`: Sai do fluxo e não reserva espaço nenhum.
* **O que acontece com o Bloco C:** Com B em `static` ou `relative`, C fica parado no mesmo lugar. Quando B vira `absolute`, C sobe para ocupar o espaço vazio deixado por B.
* **Referência de B quando `absolute`:** A caixa `.palco-fluxo` (porque ela tem `position: relative`).

---

## Etapa 7: Posicione os selos dos cartões

* **Função do `position: relative` em `.atividade`:** Serve para prender o `.selo` dentro do próprio cartão. Ao desativar essa regra no DevTools, todos os selos fogem dos cartões e vão parar juntos no canto superior direito da tela inteira.
* **Função do `padding-top: 4rem`:** Abre um espaço vazio no topo do cartão para garantir que títulos grandes (ou com zoom de 200%) não fiquem escondidos atrás do selo.

---

## Etapa 8: Posicione o indicador fixo

* **Comportamento:** O `.indicador-fixo` (`position: fixed`) não reserva espaço no texto, por isso foi preciso colocar um espaçamento inferior no documento para o aviso não tampar as últimas linhas.
* **Onde ele fica preso:** Como está dentro de um `<iframe>`, ele fica preso ao canto da **janela do documento embutido**, e não da tela inteira do navegador. Quando rolamos o texto de dentro, ele fica parado; quando rolamos a página principal, o quadro inteiro sobe e desce junto.
* **Diferença para `absolute`:** O `absolute` rola junto com o conteúdo interno se a caixa tiver rolagem; o `fixed` fica parado na janela de visualização mesmo durante a rolagem.

---

## Etapa 9: Crie a rolagem com título aderente

* **Como funciona:** O `.titulo-sticky` (`position: sticky; top: 0`) mantém seu lugar normal no texto, mas quando rolamos a lista para baixo e ele encosta no topo (`0`), ele gruda ali (com fundo opaco para tampar o texto que passa por baixo). Sem o `top: 0`, ele perde o ponto de parada e sobe embora junto com o texto.
* **Comparação com `fixed`:** O `sticky` prende o elemento apenas dentro da caixa com rolagem (`.programacao-rolavel`), enquanto o `fixed` prende na janela inteira.

---

## Etapa 10: Use `float`, `clear` e contenção

* **Linhas de texto:** Com `float: left`, o mapa encosta na esquerda e o texto contorna o lado direito dele.
* **Afastamento (`clear: both`):** Empurra o parágrafo final para baixo do mapa. Se desativar o `clear`, o parágrafo sobe e fica do lado do mapa.
* **Contenção (`display: flow-root`):** Faz a caixa `.noticia` abraçar o mapa inteiro. Se desativar `flow-root` e `clear` juntos, a borda do artigo encolhe e o mapa vaza para fora da caixa.
* **Por que `clear` não desativa o `float`:** O mapa continua flutuando à esquerda normalmente; o `clear` apenas avisa ao parágrafo de baixo para não subir ao lado dele.

---

## Etapa 11: Organize as camadas sobrepostas

* **Quem fica por cima:** O **Grupo B (`z-index: 2`)** fica acima do Grupo A (`z-index: 1`) e também acima do Filho de A (`z-index: 99`).
* **Por que o filho com `99` (ou `999`) não passa de B:** Como o pai (Grupo A) tem `position: absolute` e `z-index: 1`, ele cria uma camada fechada (contexto de empilhamento). O `99` do filho só funciona *dentro* do Grupo A. Na disputa geral, o navegador compara apenas `Grupo A (1)` contra `Grupo B (2)`, e B ganha.
* **Testando valores em `.grupo-a`:**
  * `z-index: 3`: A passa de B (`3 > 2`), então A e o filho ficam por cima.
  * `z-index: 0`: A continua criando uma camada fechada, então B (`2`) continua vencendo o filho.
  * `z-index: auto`: A deixa de criar uma camada fechada; com isso, o filho fica livre para competir direto com B e seu `z-index: 99` finalmente coloca o filho acima de B.

---

## Etapa 12: Revise e finalize

* **Verificação:** Testando em tela pequena (`360px`) e com zoom de `200%`, a página se adaptou bem sem criar barra de rolagem horizontal na tela inteira (apenas nas áreas de teste próprias). Navegando com `Tab` e `Shift + Tab`, todos os links e caixas com rolagem (inclusive dentro do `<iframe>`) ficaram com contorno de foco visível e funcionaram pelo teclado sem cortar textos.

---

## Respostas finais

1. **Por que `width: 100%` pode ultrapassar o espaço disponível com `content-box`? Como `padding`, borda e margem entram no cálculo?**
   No `content-box`, o `width: 100%` define apenas a largura da área interna de texto. Como `padding` e `border` são somados por fora desse valor, a caixa fica maior que `100%` e vaza para fora do espaço disponível. A `margin` não aumenta o tamanho da caixa, mas cria espaço vazio por fora dela, ocupando ainda mais espaço na tela.

2. **Qual a diferença entre limitar a altura e definir o tratamento do conteúdo excedente? Use `.avisos` como exemplo.**
   Limitar a altura (`max-height: 9rem` em `.avisos`) apenas define o tamanho físico máximo da caixa. Definir o tratamento do conteúdo (`overflow`) diz ao navegador o que fazer quando o texto não cabe ali dentro: deixar vazar (`visible`), cortar (`hidden`/`clip`) ou criar barra de rolagem (`auto`/`scroll`).

3. **Quais posicionamentos mantêm espaço no fluxo e quais deixam de reservá-lo? Diferencie esse efeito do comportamento de `float`.**
   * **Mantêm espaço:** `static`, `relative` e `sticky`.
   * **Não reservam espaço:** `absolute` e `fixed` (o conteúdo de baixo sobe para ocupar o lugar deles).
   * **Diferença para `float`:** O `float` também faz a caixa pai ignorar a altura do elemento (se não houver `flow-root`), mas ao contrário do `absolute`, o texto não passa por cima ou por baixo dele — as linhas de texto contornam o elemento flutuante.

4. **Por que aumentar o `z-index` do filho de A não o coloca acima de B quando A tem nível `1`?**
   Porque o pai A (`z-index: 1`) cria um contexto de empilhamento próprio. O `z-index` do filho só serve para organizar elementos que estão dentro do mesmo pai A; para o resto da página, o grupo inteiro vale apenas `1` e perde para B que vale `2`.

5. **Como a ordem visual pode diferir da ordem de leitura e foco definida no HTML?**
   Usar `position: absolute`, `fixed` ou `float` muda apenas onde os elementos aparecem desenhados na tela, mas não muda a ordem em que foram escritos no HTML. Como leitores de tela e a tecla `Tab` seguem a ordem do código HTML, o foco pode pular de forma confusa pela tela se o visual estiver fora da ordem original.
