# Especificação de Requisitos de Software
## Projeto: Lost in the Depths

### Equipe:
**Felipe Lapolli, Oscar André, Renan Prazeres**
### Disciplina:
 **Engenharia de Software**


# 1. INTRODUÇÃO
Esta seção tem por objetivo documentar o projeto referente ao trabalho de conclusão da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas da Faculdade Cesusc. Nas próximas seções, serão apresentados os principais problemas que motivaram a realização desse trabalho, a ferramenta de planejamento estratégico (Business Model Canvas), a visão geral da solução, e a descrição dos principais usuários da ferramenta.

## 1.1 MOTIVAÇÃO
Esta seção descreve a situação atual do negócio a ser explorado pelo projeto e o impacto que a nova
solução irá prover.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-d0ef8490-7fff-1ad9-e313-4cf0c5160397"><div dir="ltr" style="margin-left:-5.4pt;" align="left">

O problema é... | Jogos nesse gênero tendem a ser mais difíceis focando mais no jogo que na história
-- | --
Que afeta... | O jogador tem que prestar mais atenção em não morrer do que na história em si.
O impacto disto é... | A falta de entendimento da história e da lição que o jogo quer passar, assim não aproveitando o jogo por completo
A solução seria... | a solução seria que o jogo tem que agradar a todos os estilos de jogadores, balanceando perfeitamente a história com a gameplay sem dificultar muito para jogadores que queiram apenas apreciar a história, mas também um nível de dificuldade bom para eles terem um desafio e agradar aquele que quer um jogo mais difícil

</div><br /></b><!--EndFragment-->
</body>
</html>

## 1.2 BUSINESS MODEL CANVAS
Esta seção apresenta o Business Model Canvas, mais conhecido como Canvas, uma ferramenta de
planejamento estratégico formatada em nove blocos, que permite desenvolver, discutir e visualizar o
modelo de negócio relacionado ao projeto proposto. Neste sentido, são apresentadas algumas sugestões de
operação e geração de valor do negócio ao mercado, e de mapeamento de possíveis fluxos e processos.


![Modelo de Negócios](https://user-images.githubusercontent.com/34254218/223426775-1dcdb607-1242-4027-9d23-3d65fc6877d1.png)


## 1.3 VISÃO GERAL DA SOLUÇÃO
Esta seção apresenta de maneira detalhada as principais ideias do projeto a ser desenvolvido, destacando as
principais funcionalidades que caracterizam o sistema.

Lost in the Depths, será um jogo 2D do gênero Soulslike, Metroidvania, gêneros que em
conjunto fazem com que os monstros e mapas se tornam mais complicados de avançar muito
rápido, fazendo com que os jogadores fiquem mais tempo em algumas áreas para desbloquear ela
inteira. Inicialmente feito para PC e posteriormente para consoles. Terá monstros aquáticos
grotescos, feitos para sobreviver na escuridão, tendo desafios importantes. Evolução de
personagem em forma de árvore de pontos, onde cada gameplay é único, podendo desbloquear no
decorrer do jogo de acordo com o seu estilo de jogo, aprimorando estatísticas do personagem,
como vida, força e armas.
# 2. DETALHAMENTO DO PROCESSO DE DESENVOLVIMENTO DE SOFTWARE
Esta seção descreve as diversas fases, tarefas e atividades que compreendem o desenvolvimento do
produto de software. Um processo é um conjunto estruturado de atividades necessárias para desenvolver
um sistema de software. Além disso, são apresentadas

![image](https://user-images.githubusercontent.com/34254218/202482361-29771687-49e8-4170-bfa1-0c4e72c67618.png)
![image](https://user-images.githubusercontent.com/34254218/202482413-99e137bb-4132-4cf6-a406-40dc3f3b7994.png)
![image](https://user-images.githubusercontent.com/34254218/202482439-4d4929ae-d6de-4e40-8e4b-51a0da83dc6a.png)

# 3. ESPECIFICAÇÃO DE REQUISITOS
Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como,
por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de
negócio (RNs) e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as
informações necessárias para o projeto e implementação, assim como para a realização dos testes e
homologação da aplicação.
A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo
com a descrição abaixo:
* Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em
funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados
impreterivelmente.
* Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em
funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser
implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.
* Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não
compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma
satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões
posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo
especificada.

## 3.1 ATORES
Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-ab7cad1c-7fff-25eb-aea6-5ce14ddc8efa"><div dir="ltr" style="margin-left:-3.5pt;" align="left">

Ator | Descrição
-- | --
Jogador | Ele é o único que interage com o sistema, visto que é ele que irá jogar

</div></b><!--EndFragment-->
</body>
</html>

## 3.2 REQUISITOS FUNCIONAIS
Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são
atendidos pelo software proposto.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-f7d3554a-7fff-7401-4e05-ec526dd50273"><div dir="ltr" style="margin-left:-3.5pt;" align="left">

Requisitos Funcionais | Descrição | Prioridade
-- | -- | --
[RF 01] | O jogo tem que permitir que o jogador salve o jogo quando ele quiser | Importante
[RF 02] | O sistema tem que permitir que o jogador controle o personagem | Desejável
[RF 03] | Terá que ter uma opção para ele voltar ao menu ou fechar o jogo por completo | Essencial
[RF 04] | O sistema tem que ter um sistema de moedas | Importante
[RF 05] | O jogo contará com um sistema de conquistas | Desejável
[RF 06] | O jogo contará com um contador de tempo com o tempo que o jogador passou no total naquele save | Desejável
[RF 07] | O jogo contará com um sistema de autosave quando entrar em alguns lugares | Importante

</div></b><!--EndFragment-->
</body>
</html>

## 3.3 REQUISITOS NÃO FUNCIONAIS
Nesta seção, estão especificados os requisitos não funcionais ou atributos de qualidade que não estão
diretamente relacionados à funcionalidade de um sistema.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-3827962e-7fff-0c97-17e4-d1394617793a"><div dir="ltr" style="margin-left:-3.5pt;" align="left">

Requisitos Não Funcionais | Descrição | Prioridade
-- | -- | --
[RNF 01] | O desenvolvimento será em C# utilizando o motor gráfico da Unity | Essencial
[RNF 02] | Sistema de personalização de gráfico | Importante
[RNF 03] | O sistema de personalização de áudio | Desejável
[RNF 04] | O sistema tem que permitir que o jogador troque os controles | Desejável
[RNF 05] | O jogo terá a possibilidade de poder escolher a linguagem do jogo entre PT-BR e ENG | Desejável
[RNF 06] | O jogo tem que permitir que o usuário possa alternar entre tela cheia, modo janela e modo janela sem bordas | Desejável
[RNF 07] | O sistema tem que permitir que o usuário possa alterar a resolução do jogo | Importante

</div></b><!--EndFragment-->
</body>
</html>

## 3.4 REGRAS DE NEGÓCIO
Esta seção apresenta as regras de negócio, que são declarações que definem ou restringem algum aspecto
do negócio e que podem ser implementadas por um sistema computacional.
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-be5f0843-7fff-3c49-03d8-0c1ef9ab6ef9"><div dir="ltr" style="margin-left:-3.5pt;" align="left">

Requisitos de Negócios | Descrição | Prioridade
-- | -- | --
[RN 01] | O cliente terá até 2 horas de jogo para pedir reembolso | Essencial
[RN 02] | O pagamento será apenas através da loja digital Steam | Essencial
[RN 03] | Qualquer conteúdo de expansão do jogo não virá incluso no jogo base | Importante
[RN 04] | O jogo poderá ter outra versão com as expansões inclusas por um preço menor em relação a comprar todas separadas | Desejável

</div></b><!--EndFragment-->
</body>
</html>

# 4. DIAGRAMAS DE CASOS DE USO
Essa seção apresenta todos os requisitos funcionais da aplicação, especificados como casos de uso.
![image](https://user-images.githubusercontent.com/34254218/202489733-c2437e45-7a39-4fb1-a097-110f609fcc95.png)

# 5. REFERÊNCIAS
[TCC Desenvolvimento de jogos 2D com Android](https://repositorio.utfpr.edu.br/jspui/bitstream/1/19881/2/CT_JAVA_VI_2010_14.PDF)

[Requisito Funcional x Regra de Negócio](https://www.ateomomento.com.br/requisito-funcional-x-regra-de-negocio-quem-e-quem/)

# Documento Original
[Especificação de Requisitos](https://github.com/RenanPrazeresJunkes/Lost-In-the-Depths/files/10032250/Especificacao.de.Requisitos.pdf)

