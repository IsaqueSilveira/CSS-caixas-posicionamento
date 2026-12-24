# Aula 10 — Caixas e posicionamento

## 1. Modelo de caixas

A atividade define `box-sizing: border-box` globalmente, mas `.caixa-conteudo` volta para `content-box` e `.caixa-borda` permanece em `border-box`.

Valores comuns às amostras: largura declarada de 240px, padding de 20px em cada lado, borda de 4px em cada lado e margem de 12px em cada lado.

### `.caixa-conteudo` (`content-box`)

- Largura do conteúdo: `240px`.
- Largura até a borda: `240 + 20 + 20 + 4 + 4 = 288px`.
- Extensão incluindo as duas margens: `288 + 12 + 12 = 312px`.

### `.caixa-borda` (`border-box`)

- Largura até a borda: `240px`.
- Largura do conteúdo: `240 - 20 - 20 - 4 - 4 = 192px`.
- Extensão incluindo as duas margens: `240 + 12 + 12 = 264px`.

As margens ficam fora da largura definida por `width`, nos dois modelos.

## 2. Largura, cartões e margens

A largura da página é `calc(100% - 2rem)`, limitada a `64rem` e centralizada por margens laterais automáticas.

Os cartões têm margens verticais de `1.5rem`, padding de `1.5rem`, borda de `2px` e altura mínima de `10rem`. Como não há `height` fixa, o cartão aumenta conforme o conteúdo.

Em `.margem-a` há margem inferior de 24px; em `.margem-b`, margem superior de 40px. Como são margens verticais adjacentes no fluxo normal, elas colapsam: o intervalo resultante é **40px**, e não 64px. O contexto criado por `flow-root` em `.colapso` contém os elementos flutuantes e impede o colapso de margens entre seu interior e elementos externos.

## 3. Unidades `em` e `rem`

Considerando fonte computada da raiz de 16px:

| Amostra | Fonte | Padding | Padding calculado |
|---|---:|---:|---:|
| `.unidade-em` antes | 20px | 1em | 20px |
| `.unidade-rem` antes | 20px | 1rem | 16px |
| `.unidade-em` temporária | 24px | 1em | 24px |
| `.unidade-rem` temporária | 24px | 1rem | 16px |

`em` acompanha o tamanho da fonte do próprio elemento. `rem` acompanha o tamanho da fonte do elemento raiz. Ao restaurar a fonte das amostras para 20px, os paddings voltam a 20px e 16px, respectivamente. Se o navegador apresentar outra fonte computada na raiz, o padding em `rem` deve ser calculado usando essa medida observada.

## 4. Dimensões percentuais

Com o pai em 240px × 160px e o filho com 50% de largura e altura, sem padding, borda ou margem:

- Filho: `120px × 80px`.
- Com a altura do pai alterada temporariamente para `auto`, não há uma altura explícita definida para servir de referência ao percentual vertical. Assim, a altura percentual do filho não se resolve como 80px; o comportamento passa a depender do dimensionamento automático e do conteúdo.
- `max-width: 100%` impede que o pai ultrapasse a largura disponível do contêiner quando ela for menor que 240px.

## 5. Conteúdo excedente (`overflow`)

A caixa `.avisos` tem largura de 90%, largura máxima de 28rem, altura mínima de 6rem e altura máxima de 9rem.

- `visible`: o conteúdo excedente aparece fora da caixa; não é criada uma área de rolagem.
- `hidden`: o excedente é recortado e não há barra de rolagem para o usuário, embora a área possa ser rolada programaticamente.
- `clip`: o excedente é recortado e a caixa não oferece rolagem, inclusive programática; diferentemente de `hidden`, `clip` não cria por si só um novo contexto de formatação de bloco.
- `scroll`: a área de rolagem é disponibilizada mesmo quando não há excedente.
- `auto`: barras/rolagem são disponibilizadas quando necessárias.

Configuração final: `overflow: auto`. A área deve ser alcançável por teclado quando receber foco; a verificação deve ser feita com Tab e com as teclas de rolagem apropriadas no navegador.

## 6. Fluxo normal e posicionamento relativo

- `static`: B permanece no fluxo e os offsets `top` e `left` não produzem deslocamento.
- `relative`: B continua reservando seu espaço original no fluxo, mas é desenhado 12px para baixo e 16px para a direita. C não ocupa o espaço visual deslocado de B; sua posição no fluxo permanece a mesma.
- `absolute`: B sai do fluxo e deixa de reservar espaço. C pode ocupar o espaço que B ocupava. A referência de B é o ancestral posicionado mais próximo; neste exemplo, `.palco-fluxo` com `position: relative`.

A e C permanecem no fluxo normal. No HTML enviado, `.palco-fluxo` contém diretamente os três blocos, portanto é o ancestral posicionado que serve de referência quando B é absoluto.

## 7. Selos dos cartões

`.atividade` usa `position: relative` sem deslocamento. Isso estabelece o bloco de referência para o selo absoluto. `.selo` fica a 1rem do topo e 1rem da direita do cartão.

O padding superior de 4rem reserva espaço no cartão para o título/conteúdo não começar atrás do selo. O selo absoluto não reserva espaço no fluxo. A ordem do HTML não deve ser alterada; em largura estreita e zoom de 200%, é necessário conferir se o texto longo não fica encoberto.

## 8. Indicador fixo no documento embutido

`.documento-fixo .indicador-fixo` usa `position: fixed`, `right: 12px` e `bottom: 12px`. A referência é o viewport do documento embutido em que a regra é aplicada.

O indicador fixo não reserva espaço no fluxo: o conteúdo pode passar pela região que ele ocupa. Por isso, o documento deve reservar espaço à direita e na parte inferior com padding. Ao contrário de `absolute`, o elemento `fixed` permanece na mesma posição em relação ao viewport durante a rolagem do documento. A regra deve ficar restrita ao documento embutido, não ao documento principal. No HTML principal, o `iframe.janela-fixa` fica dentro de `.quadro-fixo`; a altura do iframe cria a janela de visualização e sua largura acompanha o contêiner.

## 9. Rolagem com título aderente

`.programacao-rolavel` tem `max-height: 14rem` e `overflow: auto`, portanto a rolagem ocorre dentro dessa região quando o conteúdo excede o limite.

`.titulo-sticky` usa `position: sticky`, `top: 0` e `z-index: 1`, além de fundo opaco. O título conserva seu espaço no fluxo e adere ao topo da área rolável durante a rolagem. Sem `top: 0`, não há o deslocamento aderente configurado. A referência é o ancestral de rolagem mais próximo, e não necessariamente o viewport. Diferentemente do indicador fixo, o título sticky participa do fluxo normal.

## 10. `float`, `clear` e contenção

- `float: left` faz a figura sair do fluxo normal para fins de posicionamento e permite que as linhas de texto a contornem. A figura continua influenciando o espaço horizontal disponível para o texto.
- `clear: both` no parágrafo final impede que ele seja posicionado ao lado de floats anteriores; ele começa abaixo deles. Isso não desativa nem remove o `float`.
- `display: flow-root` em `.noticia` cria um contexto de formatação de bloco que contém o float. Com isso, a altura/contorno do artigo considera a figura flutuante.
- Sem `flow-root`, o contorno do artigo pode não envolver a altura do float. Sem `clear`, o parágrafo final pode continuar ao lado da figura se houver espaço.

Os efeitos são diferentes: `float` altera o contorno das linhas; `clear` controla onde um elemento pode ficar em relação a floats anteriores; `flow-root` contém os floats no contexto do artigo.

## 11. Camadas sobrepostas

`.pilha` cria um contexto de empilhamento com `isolation: isolate`. `.grupo-a` tem `z-index: 1`; `.grupo-b`, `z-index: 2`; e `.filho-a`, `z-index: 99`.

Mesmo com `z-index: 99`, o filho não aparece acima de B quando A tem `z-index: 1`, porque o filho está preso ao contexto de empilhamento de A. O contexto inteiro de A é pintado abaixo do contexto de B, cujo nível é 2. A comparação entre contextos é feita primeiro no nível dos elementos ancestrais, não comparando diretamente 99 com 2.

- A com nível 3: o contexto de A fica acima de B.
- A com `auto`: A não cria, por esse valor, um novo contexto de empilhamento; o filho posicionado pode participar do contexto de empilhamento ancestral.
- A com nível 0: A cria contexto próprio no nível 0 e mantém o filho dentro dele, abaixo de B no nível 2.
- Valor final solicitado: A com nível 1.

Não se deve adicionar `opacity`, `transform` ou outras propriedades que criem contextos de empilhamento em A.

## 12. Verificação final e acessibilidade

Verificar em janela larga, em largura aproximada de 360px e com zoom de 200%. As áreas de teste devem manter sua própria rolagem quando necessário, sem criar rolagem horizontal global desnecessária. Os cartões devem crescer com o conteúdo, e títulos/selos não devem ficar encobertos.

Verificação sugerida: percorrer a página com Tab e Shift+Tab, conferir o contorno de foco visível nos links e nas regiões que já possuem `tabindex="0"` e testar a rolagem com teclado. O HTML enviado já torna focáveis `.area-teste`, `.avisos`, `.programacao-rolavel`, `.quadro-fixo` e o `iframe`. Repetir a verificação dentro do documento embutido. Resultado esperado: o foco fica visualmente identificável e as regiões roláveis podem ser percorridas sem depender exclusivamente do mouse. A folha CSS não altera a ordem do HTML.

## Respostas finais

### 1. Por que `width: 100%` pode ultrapassar o espaço disponível com `content-box`?

Com `content-box`, `width: 100%` define apenas a largura do conteúdo. Padding e bordas são somados a essa medida; as margens também ocupam espaço externo. Por exemplo, em um contêiner de 500px, `width: 100%`, padding horizontal de 20px e bordas horizontais de 4px resultam em `548px` até as bordas (`500 + 40 + 8`), sem contar as margens. Com `border-box`, padding e bordas ficam incluídos na largura declarada.

### 2. Qual a diferença entre limitar a altura e definir o tratamento do conteúdo excedente?

`min-height` e `max-height` estabelecem limites para a dimensão da caixa, mas não determinam sozinhos o que acontece com o conteúdo que ultrapassa esses limites. `.avisos` limita sua altura a 9rem; `overflow` decide se o excedente aparece, é recortado ou pode ser percorrido por rolagem. A configuração final `auto` permite rolar quando necessário.

### 3. Quais posicionamentos mantêm espaço no fluxo e quais deixam de reservá-lo? Diferencie esse efeito de `float`.

`static`, `relative` e `sticky` mantêm o espaço original no fluxo. `absolute` e `fixed` deixam de reservar espaço. `float` também sai do fluxo normal para o posicionamento, mas o texto pode contornar a caixa flutuante; `clear` faz um elemento começar abaixo dos floats indicados. Portanto, float não tem o mesmo comportamento visual de absolute/fixed.

### 4. Por que aumentar o `z-index` do filho de A não o coloca acima de B quando A tem nível 1?

Porque A cria um contexto de empilhamento. O filho é ordenado dentro desse contexto e não pode escapar dele para competir diretamente com B. Como o contexto de A está no nível 1 e B no nível 2, B aparece acima do conjunto de A, mesmo que o filho tenha `z-index: 99` ou `999`.

### 5. Como a ordem visual pode diferir da ordem de leitura e foco definida no HTML?

Propriedades de posicionamento, float e `z-index` podem mudar onde os elementos aparecem visualmente, mas não reescrevem a ordem do documento. Leitores de tela e a navegação por Tab normalmente seguem a estrutura e a ordem de foco do HTML. Por isso, a apresentação visual deve continuar coerente com a sequência lógica do conteúdo, sem depender de posicionamento para comunicar uma ordem diferente.
