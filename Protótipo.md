# Protótipo do aplicativo

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telasGeral.jpg" />

## Finalidade e widgets de cada tela

<div align="center">

### Tela de carregamento

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaCarregamentoInicial.jpg" height="600px"/>

</div>
<br><br>

<p>É a primeira tela do aplicativo, ela aparecerá temporariamente ao inicia-lo.</p>
<p>Nela terá o widget "Column" para organizar a imagem e nome. E o "Center", para centralizar os objetos.</p>

<hr>

<div align="center">

### Tela biografia

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaBiografia1.jpg" height="600px"/>
<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaBiografia2.jpg" height="600px"/>

</div>
<br><br>

<p>É a tela que aparece logo após a tela de carregamento. Ela apresentará a biografia da Ayami Kojima, contendo um conteúdo que conta sobre ela, como tudo começou, suas artes principais e algumas curiosidades. Ela é uma tela voltada para quem quer conhecer mais sobre a artista.</p>
<p>Tudo irá estar dentro de um "SingleChildScrollView", permitindo a ação de rolagem vertical da tela. O conteúdo será organizado dentro de uma "Column", contendo textos(Text) e imagens(Images). Algumas imagens ficarão na mesma linha, para isso, será utilizado o "Row". A tela se inicia com um "Container" contendo a imagem da artista.</p>

<hr>

<div align="center">

### Tela processo criativo

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaProcesso1.jpg" height="600px"/>
<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaProcesso2.jpg" height="600px"/>

</div>
<br><br>

<p>A tela mostrará o processo de criação e o estilo artísticos apresentado pela Ayami Kojima. É uma tela focada em quem gosta de artes e gostaria de saber o processo utilizado por uma das maiores artistas de jogos no mundo.</p>
<p>Os widgets seguem o mesmo padrão da tela anterior, contendo tudo dentro de um "SingleChildScrollView", e os textos(Text) e imagens(Image) organizados dentro de uma "Column".</p>

<hr>

<div align="center">

### Tela trabalhos

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaTrabalhos1.jpg" height="600px"/>
<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telaTrabalhos2.jpg" height="600px"/>

</div>
<br><br>

<p>Por fim, a tela trabalhos irá mostrar alguns dos projetos feitos pela Ayami Kojima, tanto em jogos, quanto na sua carreira de freelancer.</p>
<p>É uma tela mais complexa por conter diferentes navegações, onde o usuário poderá escolher em ver seus trabalhos em jogos e os gerais. Se for escolhido os trabalhos em jogos, aparecerá as opções de diferentes games onde ela trabalhou. Ao clicar em algum, mostrará as artes realizadas e uma descrição geral.
Se o escolhido for gerais, irá aparecer as opções novelas e revistas produzidas pela artista. Ao clicar em algum, mostrará o nome, descrição e imagens.</p>
<p>Os diferentes widgets utilizados nessa tela serão o de "Navigator", responsável por atribuir a navegação ao clicar nos respectivos botões. E o de "CarouselSlider", que será utilizado para arrastar de modo horizontal as imagens das revistas e novelas.</p>