# Árvore rubro-negra · visualizador de inserção

**Autora do projeto original:** [Ayşe Feyza Serbest (afeyzaayus)](https://github.com/afeyzaayus/Red-Black-Tree-Visualization).
**Tradução para o português do Brasil e documentação:** Gustavo Silva Mesquita.

A autora autorizou a publicação desta edição em português. [Código original usado na tradução](https://github.com/afeyzaayus/Red-Black-Tree-Visualization/tree/ccd112d8cb600d80b10e7a781138dd6fc63ca1b1).

O visualizador registra a árvore logo após a inserção e após cada ajuste. É possível voltar a uma etapa para comparar o desenho com a explicação ao lado. Esta edição traduz a interface, as explicações dos casos, as legendas e os comentários didáticos para português do Brasil.

## Executar

[Baixar o JAR em português](ArvoreRubroNegra.jar?raw=true)

Com o Java instalado, abra um terminal na pasta do JAR e execute:

```sh
java -jar ArvoreRubroNegra.jar
```

Se houver mais de uma instalação do Java, use `java -version` para identificar a que o terminal está usando. O projeto original recomenda **Java 11 ou posterior**. O JAR desta versão foi testado no Java 8u471 e no OpenJDK 26.0.1, no Windows. A aplicação usa Java Swing e abre em uma janela.

## Experimentar uma rotação

1. Digite **30** e pressione **Enter**. Faça o mesmo com **10** e depois **20**. O botão **Inserir** também confirma o número.
2. Após inserir 20, use **Avançar**. O pai 10 é vermelho e está à esquerda de 30. Como 20 entrou à direita de 10, os três estão em zigue-zague. O tio é uma folha sentinela NIL, considerada preta.
3. A primeira rotação é **à esquerda em 10**. O nó 20 sobe, e 10 passa a ser filho esquerdo de 20. O próximo ajuste pinta 20 de preto e 30 de vermelho e gira **à direita em 30**.
4. Clique em **Ir ao fim**. A raiz é 20, preta, com os filhos vermelhos 10 e 30. Use **Voltar** para rever as mudanças. **Limpar** esvazia a árvore para o próximo exemplo.

O painel à direita explica a etapa exibida. Na árvore, **V** indica vermelho e **P**, preto. Os contornos identificam o nó atual em dourado, o tio em azul e o avô em laranja. O contador acompanha a inserção mais recente. As folhas NIL são implícitas no desenho.

## Por que a árvore muda de cor ou gira?

Uma árvore rubro-negra, também chamada de vermelho-preta, é uma árvore binária de busca. As chaves menores ficam na subárvore esquerda e as maiores, na direita. Cinco propriedades limitam sua altura:

1. Cada nó é vermelho ou preto.
2. A raiz é preta ao fim da operação.
3. Toda folha sentinela NIL é preta.
4. Os filhos de um nó vermelho são pretos.
5. A quantidade de nós pretos nos caminhos de um mesmo nó até suas folhas NIL é igual. Essa contagem é a **altura negra**.

Um nó novo entra vermelho para preservar a altura negra dos caminhos já existentes. Se o pai também for vermelho, o ajuste depende da cor do tio e da posição do nó. O **tio** é o irmão do pai. O **avô** é o pai do pai.

| Situação | Ajuste |
| --- | --- |
| Caso 1 · tio vermelho | O pai e o tio passam a pretos e o avô, a vermelho. A verificação sobe até o avô e pode se repetir. |
| Caso 2 · tio preto e zigue-zague | Uma rotação no pai alinha os três nós. Esquerda-direita exige rotação à esquerda no pai. Direita-esquerda exige rotação à direita no pai. Em seguida vem o caso 3. |
| Caso 3 · tio preto e nós alinhados | O pai passa a preto e o avô, a vermelho. Gira-se à direita no avô no alinhamento esquerda-esquerda e à esquerda no avô no alinhamento direita-direita. |

As rotações preservam a ordem de busca. A inserção exige no máximo duas rotações, embora a recoloração possa subir por vários níveis. A estrutura mantém altura de ordem logarítmica. O visualizador trata a **inserção** e guarda cópias intermediárias para fins didáticos.

![Rotação dupla concluída, com a raiz 20 preta e os filhos 10 e 30 vermelhos](capturas/03-resultado.png)

As [sequências de teste e capturas da aplicação](TESTES.md) mostram as rotações simples, duplas e espelhadas e as mudanças de cor.

## Compilar a partir do código

Com o JDK 11 ou posterior, execute na pasta que contém o arquivo `RBTreeVisualizer.java`:

```sh
javac --release 8 -encoding UTF-8 -d classes RBTreeVisualizer.java
jar --create --file ArvoreRubroNegra-local.jar --main-class RBTreeVisualizer -C classes .
java -jar ArvoreRubroNegra-local.jar
```

