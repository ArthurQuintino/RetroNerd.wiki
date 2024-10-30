Descrição dos Widgets:

1. Scaffold
Este widget servira como molde para nossa aplicação, atuando como um esqueleto.

Principais parâmetros:
appBar : barra de navegação do aplicativo;
body : o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos;

2. AppBar
Por sua vez esse Widget simplificadamente servira para implementar a barra superior de navegação do aplicativo.

Principais parâmetros:
Title: Text Para definir o título que ficara na nossa appBar;
centerTitle: Para definir o título no centro da appBar;
backgroundColor: Define a cor de fundo da appBar;
textTheme: Define as propriedades e aparências do título ou texto da appbar.

3. Text
Este Widget servira para implementar textos na nossa aplicação, que sera colocado atraves das classes.

Principais parâmetros:
Posicionamento do texto: .textAling;
Direcionamento do Texto: .textDirection;
maxLines : quantidade maxima de linhas que haverá;
style : Define questões de aparência(Tamanho e estilo da fonte e cor).


4. Image
Este widget servira para basicamente colocar imagens na nossa aplicação.

Principais parâmetros:
AssetImage: Consegue implementar imagens do banco local de assets;

Width: Define a largura da imagem a ser mostrada;
Height: Define a altura da imagem a ser mostrada;
Alignment: Ajusta o alinhamento da imagem;

Fit: encarrega-se de “encaixar” a imagem dentro do espaço disponibilizado, as opções mais usadas são:
Cover (Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada;
Fill (Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida;
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada.

BorderRadius: este define a imagem com uma borda arredondada;
Border: Basicamente define bordas na imagem.



5. Column
Este sera utilizado para comportar e suportar os elementos de forma vertical.

Principais parâmetros:
children: outros widgets que são inseridos na column;
mainAxisAlignment: a forma de como os elementos serão alinhados verticalmente;
mainAxisSize: serve para delimitar o tamanho da column.



6. flutter_image_slideshow 

Será utilizado para a implementação do slideshow superior que vai estar passando automaticamente entre as imagens.

Principais parâmetros:
Width: Define a largura do slideshow a ser mostrada;
Height: Define a altura do slideshow a ser mostrada;
initialPage: Basicamente definara a pagina inicial do slideshow.
indicatorColor: Define a cor da bolinha de navegação do slideshow.
isLoop: define se o slideshow estara em loop (repetição)
autoPlayInterval: define a velocidade de passagem das imagens do slideshow.


7. List view

Este sera utilizado para implementar uma lista vertical rolavel de itens. Por meio do metodo .Builder que sera construido automaticamente de acordo com a lista

Principais Parâmetros:
itemAccount: basicamente a quantidade de itens que tera a lista. normalmente se coloca o lenght da sua list.
scrollDirection: é simplificadamente a direção do scroll vertical ou horizontal
padding: cria um espaço dentro do elemento.

8. List Tile 

Esse sera utilizado para implementar os itens da ListView.

Principais Parâmetros:
leading: permite que um widget seja posicionado antes do text, ou seja nossos ícones;
title: é o título principal de nossa "lista" de itens;
onTap: quando o listTile for tocado, o CallBack será chamado.


9. BottomNavigationBar

Será utilizada para implementar a barra inferior de navegação.


Principais Parâmetros:
BottomNavigationBarItem: sera os itens da barra de navegação.
icon: definir os icones dos itens.
label: definir o texto inferior dos itens.
currentIndex: sera a pagina em que o usuario se encontra atualmente.
onTap: executara a função que levara para a outra pagina.
selectedItemColor: mudara a cor do item ao clicar e ser direcionado para a outra pagina



10. Container

Será utilizado para comportar widgets filhos e personalizar especificas areas.

Principais parâmetros:
children: widgets que serão inseridos no container;
Width: Define a largura da imagem a ser mostrada;
Height: Define a altura da imagem a ser mostrada;
Color: Ajusta a cor do container;
Margin: Ajusta a margem do container;
BorderRadius: este define o container com uma borda arredondada;
Border: Basicamente define as bordas do container;
transform: Serve para manipular a posição do container, dimensionando ou rotacionando;
padding: cria um “espaço” em volta do elemento dentro das bordas delimitadas;
Alignment: ajusta o alinhamento do conteúdo do container;


11. TextField

Este sera utilizado para a entrada de dados para o processamento dos dados e assim mostrar os resultados requeridos na lista.

Principais parâmetros:

border: definira a borda da caixa de texto.
labelText: definira o texto de visualização da caixa.
onChanged: sera utilizado para quando o usuario mudar o valor ele executar uma função.
Controller: sera utilizado para manipular os dados inseridos pelo o usuario.


12. Flutter_map

Este sera utilizado para a implementação do nosso mapa interativo.


Principais Parâmetros:
options: configurações do mapa que só é possível ser utilizado através do MapOptions.
MapOptions: possui diversos parâmetros para se utilizar, iremos usar o Center e as variações do zoom.
.zoom: Nível de zoom inicial do zoom;
.minZoom: Nível mínimo do zoom;
.MaxZoom: Nível máximo do zoom.

plugin: flutter_map_location_marker

sera utilizado para mostrar a localização do usuario.

link: https://github.com/tlserver/flutter_map_location_marker


13. AnimatedContainer

Este sera utilizado para a implementação de pequenas animações no nosso tamagotchi

Principais Parâmetros:

duration: definara a duração da animação em segundos
transform: Permite aplicar rotações ao container
curve: Define a curva de animação.

14. Stack

Sera utilizado para mostrar pequenos icons que definara se o tamagotchi esta feliz ou triste sobrepondo os outros widgets.

Principais Parâmetros:
Icons: para definir os icones.

15. Row

Este sera utilizado para organizar os botões em uma linha horizontal, para ir para outras paginas no tamagotchi

Principais Parâmetros:
children: widgets que serão inseridos nesta linha horizontal;
mainAxisAlignment: a forma de como os elementos serão alinhados horizontalmente;
mainAxisSize: serve para delimitar o tamanho do row.


16. ElevatedButton

Este é utilizado para criar botões com caracteristicas pre-definidas

Principais parâmetros:
onPressed() Este parâmetro é para quando o botão for pressionado, ele executar alguma ação, nesse caso, o botão está sendo utilizado para direcionar para outra página, logo essa funcionalidade devera ser implantada nesse parâmetro.
Text: Define o Texto
Style: Serve para definir alguns parâmetros de estilo como cor de fundo ou elevação do botão
backgroundColor: Cor de fundo
Elevation: Faz um efeito visual de elevação do botão
Shape: Serve para definir o arredondamento da figura
BorderRadius: determina o raio da borda