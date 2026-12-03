# Verificação da tradução

Comparei o visualizador em português com a versão original compilada a partir da mesma revisão. A comparação abrangeu **25 inserções, em sete sequências independentes**, e **70 estados intermediários e finais**. Em cada etapa conferi a raiz, os filhos à esquerda e à direita, as cores e os destaques do nó atual, do tio e do avô. Os registros das duas versões coincidiram em todas as etapas.

A cada inserção, também conferi a ordem das chaves, a raiz preta, a ausência de pai e filho vermelhos consecutivos e a mesma altura negra nos dois ramos de cada nó.

| Valores inseridos, em ordem | Resultado observado |
| --- | --- |
| 10, 5, 15, 1 | Recoloração. A raiz 10 termina preta, os filhos 5 e 15 ficam pretos e 1 permanece vermelho à esquerda de 5. |
| 10, 5, 15, 20 | Recoloração espelhada. A raiz 10 e os filhos 5 e 15 ficam pretos. O nó 20 permanece vermelho à direita de 15. |
| 30, 20, 10 | Rotação à direita em 30. A raiz é 20, preta, com filhos 10 e 30 vermelhos. |
| 10, 20, 30 | Rotação à esquerda em 10. A raiz é 20, preta, com filhos 10 e 30 vermelhos. |
| 30, 10, 20 | Rotação à esquerda em 10, seguida de rotação à direita em 30. A raiz é 20, preta, com filhos 10 e 30 vermelhos. |
| 10, 30, 20 | Rotação à direita em 30, seguida de rotação à esquerda em 10. A raiz é 20, preta, com filhos 10 e 30 vermelhos. |
| 10, 20, 30, 15, 25 | A raiz 20 e seus filhos 10 e 30 terminam pretos. O 15 é filho direito de 10 e o 25 é filho esquerdo de 30, ambos vermelhos. |

## Interface

O JAR foi aberto pelo ponto de entrada normal. Testei a inserção pelo botão e pela tecla Enter, o avanço de uma etapa, o retorno à anterior, o salto à última etapa e a limpeza da árvore. Os limites de navegação desabilitaram os botões correspondentes. A duplicata 20 e a entrada 2147483648 (fora da faixa de `int`) preservaram a árvore e produziram avisos em português. O filtro de digitação também rejeitou uma letra. Conferi os títulos e contadores na largura padrão e a leitura dos textos acentuados nas capturas.

Uma limitação da versão original foi preservada: a visualização usa a chave −1 como marcador interno de ausência de nó. Por isso, o valor −1 não é adequado para demonstrar o desenho. As sequências acima usam chaves positivas.

## Capturas da aplicação em português

**1. Recoloração.** Na inserção de 1, o pai 5 e o tio 15 estão vermelhos. O painel explica por que os dois passam a pretos e o avô 10 passa temporariamente a vermelho.

![Recoloração com pai 5, tio 15 e avô 10](capturas/01-recoloracao.png)

**2. Rotação.** Na sequência 30, 10, 20, a primeira rotação já alinhou os três nós. A tela identifica o próximo ajuste, uma rotação à direita em 30.

![Árvore alinhada antes da rotação à direita no avô 30](capturas/02-rotacao.png)

**3. Resultado.** Ao fim da mesma inserção, 20 é a raiz preta e os filhos 10 e 30 são vermelhos.

![Estado final após a rotação dupla](capturas/03-resultado.png)
