Welcome to the movies wiki!
Projeto mobile desenvolvido em Flutter com Mobx para o gerenciamento de estado.

Foi utilizado API para retornar as informações dos filmes:

URL:https://api.themoviedb.org/3/movie/500/recommendations

Funcionalidades Básicas:
1 - Home com filmes aleatórios e detalhe do filme selecionado
2 - Pesquisa de filmes
5 - Uma tela de favoritos

Atenção:
Para gerar novos arquivos do mobx, é necessário executar os seguintes comandos:
flutter packages pub run build_runner clean
flutter packages pub run build_runner build