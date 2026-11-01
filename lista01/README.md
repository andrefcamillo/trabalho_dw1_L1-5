# Lista 01 ? Posicionamento e display

Respostas transcritas do arquivo `respostas.txt` fornecido no ZIP. Os exemplos pr?ticos est?o em [parte_c](./parte_c/).

Parte A — Múltipla escolha


1. (b) block
Justificativa: Elementos com display: block ocupam toda a largura disponível do elemento pai e começam em uma nova linha, fazendo também com que o próximo elemento fique em outra linha.


2. (c) <span>
Justificativa: A tag <span> é um elemento inline por padrão. Ela ocupa somente o espaço necessário para seu conteúdo e não provoca quebra de linha. Já elementos como <div>, <p> e <section> são elementos block.


3. (c) width e height
Justificativa: Elementos inline não permitem definir normalmente valores de width e height. Suas dimensões são determinadas principalmente pelo conteúdo que possuem.


4. (b) none remove do fluxo; hidden mantém o espaço.
Justificativa: display: none faz com que o elemento desapareça completamente e deixe de ocupar espaço no layout. Já visibility: hidden apenas torna o elemento invisível, mantendo o espaço que ele ocupava.


5. (b) Flui na linha, como inline, e aceita width/height, como block.
Justificativa: O inline-block permite que os elementos fiquem lado a lado, como os elementos inline, mas também possibilita definir width, height, margin e padding.


6. (c) static
Justificativa: position: static é o posicionamento padrão dos elementos HTML. Nesse modo, eles seguem normalmente o fluxo do documento.


7. (c) À sua própria posição normal no fluxo.
Justificativa: Quando usamos position: relative, o elemento continua ocupando seu espaço original, mas pode ser deslocado em relação à sua posição normal usando propriedades como top, left, right e bottom.


8. (b) Ao ancestral mais próximo com position diferente de static.
Justificativa: Um elemento com position: absolute utiliza como referência o ancestral mais próximo que tenha um posicionamento diferente de static, como relative, absolute, fixed ou sticky.


9. (c) A viewport (janela do navegador).
Justificativa: O position: fixed posiciona o elemento em relação à janela do navegador. Por isso, ele continua no mesmo lugar da tela mesmo quando a página é rolada.


10. (b) position diferente de static (ou ser um flex/grid item).
Justificativa: O z-index é usado para controlar a ordem de sobreposição dos elementos. Em geral, ele funciona quando o elemento possui um posicionamento diferente de static, além de também funcionar em determinados itens de flexbox e grid.


11. (b) Permanece no fluxo até atingir o limite de rolagem e então “gruda” na viewport.
Justificativa: O position: sticky mantém o elemento em seu fluxo normal até que a rolagem atinja o limite definido, como top: 0. A partir desse ponto, ele permanece fixado enquanto estiver dentro dos limites de seu contêiner.


12. (b) O espaço é liberado e os demais elementos podem ocupá-lo.
Justificativa: Elementos com position: absolute ou position: fixed são retirados do fluxo normal da página. Dessa forma, o espaço que eles ocupavam deixa de ser reservado para eles.


Parte B — Dissertativas e análise de código


13. Explique, com suas palavras, a diferença entre display: inline e display: inline-block. Dê um exemplo prático de uso para cada um.

Explicação: O display: inline permite que os elementos fiquem na mesma linha, mas não permite definir normalmente valores de width e height. Já o inline-block também mantém os elementos lado a lado, porém permite controlar sua largura, altura, margens e espaçamentos.
Exemplo de uso do inline: Pode ser utilizado para destacar ou modificar uma parte específica de um texto, como uma palavra dentro de um parágrafo usando <span>.
Exemplo de uso do inline-block: Pode ser usado para criar botões ou itens de um menu que ficam lado a lado e precisam possuir tamanhos definidos.


14. Considere o código:
<div class ="pai">
<span class =" filho "> texto </ span >
</ div >
. pai { position : relative ; width : 300 px ; height : 200 px ; }
. filho { position : absolute ; bottom : 0; right : 0; }
Descreva onde o .filho será posicionado e por quê.

O elemento .filho ficará localizado no canto inferior direito do elemento .pai.
Isso acontece porque .pai possui position: relative, tornando-se a referência para o posicionamento do elemento filho. Como .filho possui position: absolute, junto com bottom: 0 e right: 0, ele será colocado junto à parte inferior e à direita do .pai.


15. O que mudaria no posicionamento do .filho da questão anterior se a regra .pai {
position: relative; } fosse removida? Justifique.

Se o position: relative for removido, o .pai volta a utilizar o posicionamento padrão, que é static. Dessa forma, ele deixa de ser a referência para o elemento .filho.
O .filho procurará então outro ancestral que tenha um posicionamento diferente de static. Caso não encontre nenhum, seu posicionamento será calculado em relação ao elemento de referência padrão da página.


16. Compare position: fixed e position: sticky, indicando: (a) a referência de posi-
cionamento; (b) se acompanham a rolagem; (c) um caso de uso típico para cada um.

(a) Referência de posicionamento:
* fixed: O elemento é posicionado em relação à viewport, ou seja, à janela do navegador.
* sticky: O elemento inicialmente segue o fluxo normal da página e passa a ficar fixo quando atinge o limite definido, como top: 0.
(b) Comportamento durante a rolagem:
* fixed: Permanece no mesmo lugar da tela independentemente da rolagem.
* sticky: Acompanha a rolagem normalmente até atingir o ponto definido e, depois, permanece fixo dentro dos limites do seu contêiner.
(c) Exemplos de utilização:
* fixed: Botões de voltar ao topo, menus fixos ou elementos que precisam permanecer visíveis na tela.
* sticky: Cabeçalhos de tabelas, menus de navegação ou títulos que devem permanecer visíveis durante uma determinada seção.


17. Por que, ao usar display: inline-block para montar um menu horizontal, costuma
aparecer um pequeno espaço entre os itens? Cite uma forma de eliminá-lo.

Motivo: Quando elementos inline-block são escritos separados por espaços ou quebras de linha no código HTML, o navegador pode interpretar esses espaços como espaços de texto entre os elementos.
Soluções: Uma opção é remover os espaços e quebras de linha entre os elementos. Outra possibilidade é utilizar font-size: 0 no elemento pai e depois definir novamente o tamanho da fonte nos elementos filhos.


18. Explique a diferença prática entre display: none e visibility: hidden e indique
uma situação em que cada uma é mais adequada.

Diferença: display: none remove o elemento da página e também libera o espaço que ele ocupava. Já visibility: hidden apenas deixa o elemento invisível, mantendo seu espaço no layout.
Exemplo de uso do display: none: Menus dropdown ou abas que devem aparecer somente quando o usuário realizar alguma ação.
Exemplo de uso do visibility: hidden: Espaços destinados a mensagens de erro em formulários, quando queremos que a aparição da mensagem não altere a posição dos outros elementos.
