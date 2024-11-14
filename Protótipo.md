# Protótipo do Aplicativo

<img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/telasGeral.jpg" />

## Finalidade e Widgets de Cada Tela

---

### **Tela de Carregamento**

<div align="center">
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Bio.png" height="600px"/>
</div>

<br>

A **tela de carregamento** é a primeira a ser exibida ao iniciar o aplicativo. Ela aparece temporariamente enquanto o app está sendo carregado.

- **Widget Utilizado**: `flutter_native_splash` para criar a tela splash.

---

### **Tela de Biografia**

<div align="center">
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Bio1.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Bio2.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Bio3.png" height="600px"/>
</div>

<br>

Após a tela de carregamento, a **tela de biografia** apresenta informações sobre **Ayami Kojima**, incluindo sua história, suas artes principais e algumas curiosidades.

- **Widgets Utilizados**:
  - **SingleChildScrollView**: Permite rolar o conteúdo verticalmente.
  - **Column**: Organiza os textos e imagens.
  - **Row**: Coloca algumas imagens na mesma linha.
  - **Container**: Inicializa a tela com uma imagem da artista.

---

### **Tela de Processo Criativo**

<div align="center">
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/ArtStyle1.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/ArtStyle2.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/ArtStyle3.png" height="600px"/>
</div>

<br>

A **tela de processo criativo** exibe o processo artístico de Ayami Kojima, detalhando seu estilo e abordagem criativa. É voltada para os fãs de arte e design, interessados em conhecer os bastidores do trabalho de uma das maiores artistas de jogos do mundo.

- **Widgets Utilizados**:
  - **SingleChildScrollView**: Permite a rolagem vertical.
  - **Column**: Organiza os textos e imagens, como na tela de biografia.

---

### **Tela de Trabalhos**

<div align="center">

#### Tela de Trabalhos em Jogos

  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Trabalhos1.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/2.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/3.png" height="600px"/>


#### Tela de Trabalhos em Jogos

  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Trabalhos2.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Trabalhos3.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Trabalhos4.png" height="600px"/>
  <img src="https://github.com/CauaSilva28/App-AyamiKojima/blob/main/readmeImgs/Trabalhos5.png" height="600px"/>

</div>

<br>

A **tela de trabalhos** apresenta alguns dos projetos realizados por Ayami Kojima, tanto em sua carreira de designer de jogos quanto em seu trabalho como freelancer.

- **Funcionalidade**:
  - O usuário pode escolher ver os trabalhos relacionados a jogos ou a projetos gerais.
  - Se escolher jogos, serão exibidos diferentes jogos nos quais ela trabalhou. Ao clicar, será mostrado o trabalho artístico de Kojima com uma breve descrição.
  - Se escolher projetos gerais, aparecerão opções de revistas e novelas produzidas pela artista, com uma descrição e imagens associadas.

- **Widgets Utilizados**:
  - **Navigator**: Responsável pela navegação entre os diferentes projetos ao clicar nos botões.
  - **CarouselSlider**: Usado para deslizar as imagens das revistas e novelas horizontalmente.

---
