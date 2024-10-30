# Protótipo:

<h3> As duas primeiras páginas tem como finalidade mostrar ao usuario informações como as principais noticias do mundo dos games, teorias, misterios e easter eggs dos jogos antigos. </h3>

![png1](https://github.com/user-attachments/assets/d5a13470-c6cf-446d-b270-ee07c4f6e805)

-------------------------------------

<h3> A primeira é uma visualização do artigo selecionado na pagina anterior e a segunda é basicamente a pagina de filtros de busca na qual, se você 
clicar por mais de 5 segundos em um elemento seja ele produtora console ou os jogos vc vai pra uma pagina detalhando mais sobre. </h3>

![png2](https://github.com/user-attachments/assets/828e58a3-191e-4a08-8fda-be1461216211)

-------------------------------------

<h3> Esta primeira pagina é a visualização de quando você seleciona uma produtora e a segunda e no caso dos consoles. </h3>

![png3](https://github.com/user-attachments/assets/a1ed2732-f40f-45ed-9ec6-2fa18507d7b6)

-------------------------------------

<h3> Já esta é a visualização detalhada dos jogos e a segunda é dos eventos em que contará com uma lista de eventos e um mapa dos mais próximos de você. Utilizando o sensor de localização </h3>

![png4](https://github.com/user-attachments/assets/463077ce-dbb1-4dd9-920e-ccf1808133d1)

-------------------------------------

<h3> Por ultimo temos o nosso mini-Tamagotchi que será utilizado alguns sensores para promover uma melhor interação, ele tem como objetivo simular o brinquedo que fez parte da infância de muita gente. </h3>

![png5](https://github.com/user-attachments/assets/a583e148-d264-4b5a-91d8-a6063593b1a1)


----------------------
# Descrição dos Widgets:

<h3> 1. Scaffold </h3>
<p>Este widget servirá como molde para nossa aplicação, atuando como um esqueleto.</p>

<h4>Principais parâmetros: </h4>
<p>appBar : barra de navegação do aplicativo; <br>
body : o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos;</p>

<h3> 2. AppBar  </h3>
<p> Por sua vez esse Widget simplificadamente servirá para implementar a barra superior de navegação do aplicativo. </p>

<h4> Principais parâmetros: </h4>
<p> Title: Text Para definir o título que ficara na nossa appBar; <br>
centerTitle: Para definir o título no centro da appBar; <br>
backgroundColor: Define a cor de fundo da appBar; <br>
textTheme: Define as propriedades e aparências do título ou texto da appbar. <br> </p>

<h3> 3. Text  </h3>
<p>  Este Widget servirá para implementar textos na nossa aplicação, que será colocado atraves das classes. </p>

<h4> Principais parâmetros: </h4>
<p>  Posicionamento do texto: .textAling; <br>
Direcionamento do Texto: .textDirection; <br>
maxLines : quantidade maxima de linhas que haverá; <br>
style : Define questões de aparência(Tamanho e estilo da fonte e cor). <br> </p>


<h3> 4. Image </h3>
<p> Este widget servirá para basicamente colocar imagens na nossa aplicação.  </p>

<h4> Principais parâmetros: </h4>
<p> AssetImage: Consegue implementar imagens do banco local de assets; <br> <br>

Width: Define a largura da imagem a ser mostrada; <br>
Height: Define a altura da imagem a ser mostrada; <br>
Alignment: Ajusta o alinhamento da imagem;  <br> <br>

Fit: encarrega-se de “encaixar” a imagem dentro do espaço disponibilizado, as opções mais usadas são: <br> <br>
Cover (Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada; <br>
Fill (Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida; <br>
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada. <br>

BorderRadius: este define a imagem com uma borda arredondada; <br>
Border: Basicamente define bordas na imagem. <br>

 </p>

<h3> 5. Column </h3>
<p> Este será utilizado para comportar e suportar os elementos de forma vertical. </p>

<h4> Principais parâmetros: </h4> <br>
<p> children: outros widgets que são inseridos na column;  <br>
mainAxisAlignment: a forma de como os elementos serão alinhados verticalmente; <br>
mainAxisSize: serve para delimitar o tamanho da column. <br>
</p>


<h3> 6. flutter_image_slideshow </h3>

<p>Será utilizado para a implementação do slideshow superior que vai estar passando automaticamente entre as imagens.</p>

<h4> Principais parâmetros: </h4>
<p>Width: Define a largura do slideshow a ser mostrada; <br>
Height: Define a altura do slideshow a ser mostrada; <br>
initialPage: Basicamente definará a pagina inicial do slideshow. <br>
indicatorColor: Define a cor da bolinha de navegação do slideshow. <br>
isLoop: define se o slideshow estara em loop (repetição) <br>
autoPlayInterval: define a velocidade de passagem das imagens do slideshow. <br>
</p>

<h3> 7. List view </h3>

<p> Este será utilizado para implementar uma lista vertical rolavel de itens. Por meio do metodo .Builder que será construido automaticamente de acordo com a lista</p>

<h4>Principais Parâmetros:</h4>
<p> itemAccount: basicamente a quantidade de itens que tera a lista. normalmente se coloca o lenght da sua list. <br>
scrollDirection: é simplificadamente a direção do scroll vertical ou horizontal <br>
padding: cria um espaço dentro do elemento. <br>
</p>

<h3> 8. List Tile <h3>

<p> Esse será utilizado para implementar os itens da ListView.<p>

<h4> Principais Parâmetros: </h4>
<p> leading: permite que um widget seja posicionado antes do text, ou seja nossos ícones; <br>
title: é o título principal de nossa "lista" de itens; <br>
onTap: quando o listTile for tocado, o CallBack será chamado. <br> </p>


<h3>9. BottomNavigationBar</h3>

<p>Será utilizada para implementar a barra inferior de navegação.</p>


<h4>Principais Parâmetros:</h4>
<p>BottomNavigationBarItem: será os itens da barra de navegação. <br>
icon: definir os icones dos itens. <br>
label: definir o texto inferior dos itens. <br>
currentIndex: será a pagina em que o usuario se encontra atualmente. <br>
onTap: executara a função que levara para a outra pagina. <br>
selectedItemColor: mudara a cor do item ao clicar e ser direcionado para a outra pagina <br> </p>



<h3>10. Container</h3>

<p>Será utilizado para comportar widgets filhos e personalizar específicas areas.</p>

<h4>Principais parâmetros:</h4>
<p>children: widgets que serão inseridos no container; <br>
Width: Define a largura da imagem a ser mostrada; <br>
Height: Define a altura da imagem a ser mostrada; <br>
Color: Ajusta a cor do container; <br>
Margin: Ajusta a margem do container; <br>
BorderRadius: este define o container com uma borda arredondada; <br>
Border: Basicamente define as bordas do container; <br>
transform: Serve para manipular a posição do container, dimensionando ou rotacionando; <br>
padding: cria um “espaço” em volta do elemento dentro das bordas delimitadas; <br>
Alignment: ajusta o alinhamento do conteúdo do container; <br> </p>


<h3> 11. TextField </h3>

<p>Este será utilizado para a entrada de dados para o processamento dos dados e assim mostrar os resultados requeridos na lista.</p>

<h4>Principais parâmetros:</h4>

<p>border: definira a borda da caixa de texto. <br>
labelText: definira o texto de visualização da caixa. <br>
onChanged: será utilizado para quando o usuario mudar o valor ele executar uma função. <br>
Controller: será utilizado para manipular os dados inseridos pelo o usuario. <br> </p>


<h3>12. Flutter_map</h3>

<p>Este será utilizado para a implementação do nosso mapa interativo.<p/>


<h4>Principais Parâmetros:<h4>
<p> options: configurações do mapa que só é possível ser utilizado através do MapOptions. <br>
MapOptions: possui diversos parâmetros para se utilizar, iremos usar o Center e as variações do zoom. <br> <br>
.zoom: Nível de zoom inicial do zoom; <br>
.minZoom: Nível mínimo do zoom; <br>
.MaxZoom: Nível máximo do zoom. <br>
<br>
plugin: flutter_map_location_marker<br>
<br>
será utilizado para mostrar a localização do usuario. <br>
<br>
link: https://github.com/tlserver/flutter_map_location_marker
</p>


<h3> 13. AnimatedContainer</h3>

<p>Este será utilizado para a implementação de pequenas animações no nosso tamagotchi</p>

<h4>Principais Parâmetros:</h4>

<p> duration: definará a duração da animação em segundos <br>
transform: Permite aplicar rotações ao container <br>
curve: Define a curva de animação. <br> </p>

<h3>14. Stack</h3>

<p>Será utilizado para mostrar pequenos icons que definará se o tamagotchi esta feliz ou triste sobrepondo os outros widgets.</p>

<h4>Principais Parâmetros:</h4>
<p>Icons: para definir os icones.</p>

<h3> 15. Row</h3>

<p>Este será utilizado para organizar os botões em uma linha horizontal, para ir para outras páginas no tamagotchi</p>

<h4>Principais Parâmetros:</h4>
<p>children: widgets que serão inseridos nesta linha horizontal;<br>
mainAxisAlignment: a forma de como os elementos serão alinhados horizontalmente;<br>
mainAxisSize: serve para delimitar o tamanho do row. <br></p>


<h3>16. ElevatedButton</h3>

<p>Este é utilizado para criar botões com caracteristicas pre-definidas</p>

<h4>Principais parâmetros:</h4>
<p>onPressed() Este parâmetro é para quando o botão for pressionado, ele executar alguma ação, nesse caso, o botão está sendo utilizado para direcionar para outra página, logo essa funcionalidade devera ser implantada nesse parâmetro. <br>
Text: Define o Texto do botão <br>
Style: Serve para definir alguns parâmetros de estilo como cor de fundo ou elevação do botão <br>
backgroundColor: Cor de fundo <br>
Elevation: Faz um efeito visual de elevação do botão <br>
Shape: Serve para definir o arredondamento da figura<br>
BorderRadius: determina o raio da borda<br> </p>