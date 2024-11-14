#  🖥️ Desenvolvimento técnico

<details>
<summary> <b>Classes Utilizadas e suas Funcionalidades</b> </summary>

#### Classe Arte
Sua utilização é precisa para a estrutura da tela das artes da artista, ele fornece um apoio na estruturação do titulo, subtitulo, descrição e Img como variável *String*, e espaçamento como um *Double* por ser uma variável de coordenação.

```
class Arte{
  final String? titulo; // O sinal de *?* significa que o item não é obrigatório
  final String subtitulo; // *Final* é responsável por identificar que será preenchido depois 
  final String descricao;
  final double espacamento;
  final String? img;

  Arte({
    this.titulo, // Se tiver o ? não precisa colocar o *required*, pois não é obrigatório
    required this.subtitulo, // *required this.* Identifica que esse armazém precisará ser preenchido obrigatoriamente
    required this.descricao,
    required this.espacamento,
    this.img,
  });
}
```


### Classe Biografia
Assim como a classe arte, esse utiliza das mesmas variáveis, entretanto, para ser usado na tela de biografia da Kojima.

```
class Biografia{
  final String? titulo;
  final String subtitulo;
  final String texto;
  final double espacamento;
  final String? imagem;

  Biografia({
    this.titulo,
    required this.subtitulo,
    required this.texto,
    required this.espacamento,
    this.imagem,
  });
}
```

### Classe Projetos
Essa classe é de extrema importância no portfolio da artista, ele separa por categoria e subcategoria os projetos, apresenta descrições e imagens de cada trabalho. Nas variáveis que utilizam o *List*, usam de grandes listas que contem o conteúdo da tela.

```
class Projetos{
  final String? titulo;
  final String categoria;
  final String subCategoria;
  final List? subtitulo;
  final List descricao;
  final List imagem;
  final List? tamanhoImg;

  Projetos({
    this.titulo,
    required this.categoria,
    required this.subCategoria,
    this.subtitulo,
    required this.descricao,
    required this.imagem,
    this.tamanhoImg,
  });
}
```
</details>

<details>
<summary> <b>Estruturas Importantes do Projeto</b> </summary>

#### Configuração de Telas do Projeto

```
class _MyHomePageState extends State<MyHomePage> {
  int telaAtual = 1;

  void trocandoTela(int novaTela) {
    setState(() {
      telaAtual = novaTela;
    });
  }

  final List<Widget> telas = [
    const ArtePage(),
    const BiografiaPage(),
    const ProjetosPage(),
  ]; ...

```

####  Direcionamento Link
Existem duas estruturas necessárias para que o link funcione: a primeira, que está dentro do Body, é mais focada na apresentação visual; já a segunda, conecta a parte visual ao seu propósito de direcionar o usuário para o vídeo.

Ao clicar no link irá para o vídeo + Style do Texto:

```
            GestureDetector(
              onTap: () {
                IrParaSite();
              },
              child: Text(
                'Acompanhe em vídeo a sua evolução.',
                style: TextStyle(
                  color: Color.fromARGB(255, 255, 255, 255),
                  fontSize: 18,
                  fontWeight: FontWeight.w100,
                  decoration: TextDecoration.underline,
                  decorationColor: Colors.white,
                ),
                textAlign: TextAlign.center,
              ),
            ),
```
Ao apertar o link, este código será acionado para que a ida ao vídeo seja assíncrona, e caso não dê certo o usuário receber um aviso que não pôde fazer o lauch (abrir).

```
Future<void> IrParaSite() async {
  final Uri uri = Uri.parse('https://www.youtube.com/watch?v=29-muYSp0zg');
  if (!await launchUrl(
    uri,
    mode: LaunchMode.externalApplication,
  )) {
    throw "Cannot launch";
  }
}
```

#### Identificação de Categorias e Subcategorias da Tela

```
class _ProjetosPageState extends State<ProjetosPage> {
  String selectedTab = projetos[0].categoria; // Aba inicial selecionada. O [0] é usado para apresentar qual conteúdo será mostrado, sendo essa informação inserida no preeenchimento de conteúdo das classes
  String selectedSubCategoria = projetos[0].subCategoria; // Aba inicial selecionada

  @override
  Widget build(BuildContext context) {
    return SafeArea(
      child: SingleChildScrollView(
        padding: EdgeInsets.fromLTRB(15, 0, 15, 0),
        child: Column(
          children: [
            SizedBox(height: 100),

            Image(
              image: AssetImage(projetos[0].titulo!),
              width: 200,
            ),

            SizedBox(height: 60),

            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                _areaBotoesCategoria('Jogos', projetos[0].subCategoria), // Subcategoria dos trabalhos de jogos da artista
                _areaBotoesCategoria('Gerais', projetos[3].subCategoria),  // Subcategoria dos trabalhos gerais da artista
              ],
            ),
            SizedBox(height: 40),
            _conteudoCategorias(), // Mostra o conteúdo atual da tela
          ],
        ),
      ),
    );
  }
```

#### Botões que mostram visualmente e funcionalmente as categorias dos projetos da Ayami
```
Widget _areaBotoesCategoria(String tabName, subSelecionada) {
    bool isSelected = selectedTab == tabName;

    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 4.0),
      child: ElevatedButton(
        onPressed: () {
          setState(() {
            selectedTab = tabName; // Atualiza a aba selecionada
            selectedSubCategoria = subSelecionada;
          });
        },
        style: ElevatedButton.styleFrom(
          foregroundColor: Colors.white, // Cor do texto para ambos os estados
          backgroundColor: Colors.transparent,
        ),
        child: Text(
          tabName,
          style: TextStyle(
            color: isSelected
                ? Color.fromARGB(255, 141, 0, 0)
                : const Color.fromARGB(255, 255, 255, 255), // Cor dinâmica do t
            fontSize: 20,
            fontWeight: FontWeight.w700,
            fontFamily: "Castoro",
          ),
        ),
      ),
    );
  }
```

#### Conteúdo da Categoria
Um conjunto de condições que verifica se o botão selecionado deve direcionar para parte de jogos ou gerais, se o selecionado for jogo, abrirá o conteúdo relacionado, se for geral, igualmente.

```
Widget _conteudoCategorias() {
    if (selectedTab == 'Jogos') {
      return Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Row(
            children: projetos
                .where((projeto) => projeto.categoria == 'Jogos') // Filtra por categoria 'Jogos'
                .map((categoria) {
              return Row(
                children: [
                  _areaBotoesSubCategoria(categoria.subCategoria),
                ],
              );
            }).toList(),
          ),

          SizedBox(height: 20),

          _conteudoSubCategorias(selectedTab, selectedSubCategoria, context)
        ],
      );
    } else if (selectedTab == 'Gerais') {
        return Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: projetos
                  .where((projeto) => projeto.categoria == 'Gerais') // Filtra por categoria 'Gerais'
                  .map((categoria) {
                return Row(
                  children: [
                    _areaBotoesSubCategoria(categoria.subCategoria),
                  ],
                );
              }).toList(),
            ),

            SizedBox(height: 30),

            _conteudoSubCategorias(selectedTab, selectedSubCategoria, context)
          ],
        );
    }
    return SizedBox.shrink();
  }
}
```

#### Botões que mostram visualmente e funcionalmente as subcategorias dos projetos da Ayami
```
Widget _areaBotoesSubCategoria(String subCategoriaNome) {
    bool isSelected = selectedSubCategoria == subCategoriaNome;

    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 2),
      child: ElevatedButton(
        onPressed: () {
          setState(() {
            selectedSubCategoria =
                subCategoriaNome; // Atualiza a aba selecionada
          });
        },
        style: ElevatedButton.styleFrom(
          foregroundColor: Colors.white, // Cor do texto para ambos os estados
          backgroundColor: Colors.transparent,
          fixedSize: Size(MediaQuery.of(context).size.width * 0.3, 50),
          padding: EdgeInsets.fromLTRB(5, 0, 5, 0),
        ),
        child: Text(
          subCategoriaNome,
          textAlign: TextAlign.center,
          style: TextStyle(
            color: isSelected
                ? Color.fromARGB(255, 141, 0, 0)
                : const Color.fromARGB(255, 255, 255, 255), 
            fontSize: 15,
            fontWeight: FontWeight.w700,
            fontFamily: "Castoro",
          ),
        ),
      ),
    );
  }
```

#### Conteúdo de Subcategoria
Construção do conteúdo de acordo com a categoria escolhida.

```
Widget _conteudoSubCategorias(selectedTab, selectedSubCategoria, BuildContext context) {
  if (selectedTab == 'Jogos') {
    for(int i = 0; i<3; i++){
      if(selectedSubCategoria == projetos[i].subCategoria){
        return Padding(
          padding: EdgeInsets.fromLTRB(20, 0, 20, 0),
          child: Column(
            children: [
              Text(
                projetos[i].descricao[0],
                textAlign: TextAlign.justify,
                style: TextStyle(
                  color: Color.fromARGB(255, 255, 255, 255),
                  fontSize: 16,
                  fontWeight: FontWeight.w100,               
                ),        
              ),

              SizedBox(height: 30),

              Image(
                image: AssetImage(projetos[i].imagem[0]),
                width: double.infinity,
                fit: BoxFit.fill,
              ),

              SizedBox(height: 50),
            ],
          ),
        );
      }
    }
  }
  else if (selectedTab == 'Gerais') {
    return Padding(
      padding: const EdgeInsets.fromLTRB(20, 0, 20, 0),
      child: Column(
        mainAxisAlignment: MainAxisAlignment.start,
        crossAxisAlignment: CrossAxisAlignment.start,
        children: projetos[3].subtitulo!.asMap().entries.where((entry) => selectedSubCategoria == projetos[3].subCategoria).map((entry) {
          int i = entry.key;
          return Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text(
                projetos[3].subtitulo![i],
                textAlign: TextAlign.start,
                style: const TextStyle(
                  color: Color.fromARGB(255, 141, 0, 0),
                  fontSize: 18,
                  fontWeight: FontWeight.bold,
                  fontFamily: "Castoro",
                ),
              ),
              const SizedBox(height: 10),
              Text(
                projetos[3].descricao[i],
                style: const TextStyle(
                  color: Color.fromARGB(255, 255, 255, 255),
                  fontSize: 16,
                  fontWeight: FontWeight.w100,
                ),
              ),
              const SizedBox(height: 20),
              Image(
                image: AssetImage(projetos[3].imagem[i]),
                width: MediaQuery.of(context).size.width * projetos[3].tamanhoImg![i],
                fit: BoxFit.fill,
              ),
              const SizedBox(height: 50),
            ],
          );
        }).toList(),
      ),
    );
  }
  return SizedBox.shrink();
}
```
</details>

<details>
<summary><b>Implementação de uma nova Fonte</b></summary>

 - Primeiro foi preciso baixar a fonte de preferência e colocá-la na pasta de fontes:  
<b> app_ayamikojima>fonts>CastoroTitling-Regular.ttf </b>  

 - A parte da implementação dela foi feita no <b>Pubspec.yaml</b>:

```
 assets:
     - img/

  fonts:
    - family: Castoro
      fonts:
        - asset: fonts/CastoroTitling-Regular.ttf
```
</details>

📲 [Assista ao vídeo do App Aqui](https://youtu.be/G-PvN4gFWFY?si=qdfNtdJf7zmLhmsM)


