# Desafio 5 DevSuperior - Rest Assured
Quinto desafio do curso Java Spring Expert do Professor Nélio Alves - Dev Superior.

## Descrição do desafio:
Você deve implementar todos os testes de API para o projeto DSMovie.

Este é um projeto de filmes e avaliações de filmes. A visualização dos dados dos filmes é pública (não necessita login), porém as alterações de filmes (inserir, atualizar, deletar) são permitidas apenas para usuários ADMIN. As avaliações de filmes podem ser registradas por qualquer usuário logado CLIENT ou ADMIN. A entidade Score armazena uma nota de 0 a 5 (score) que cada usuário deu a cada filme. Sempre que um usuário registra uma nota, o sistema calcula a média das notas de todos usuários, e armazena essa nota média (score) na entidade Movie, juntamente com a contagem de votos (count).

![Diagrama de classe UML](uml_class.png)

Abaixo estão os testes de API que você deverá implementar utilizando o RestAssured. O mínimo para aprovação no desafio são 8 dos 10 testes.

**MovieContollerRA:**
- findAllShouldReturnOkWhenMovieNoArgumentsGiven
- findAllShouldReturnPagedMoviesWhenMovieTitleParamIsNotEmpty
- findByIdShouldReturnMovieWhenIdExists
- findByIdShouldReturnNotFoundWhenIdDoesNotExist
- insertShouldReturnUnprocessableEntityWhenAdminLoggedAndBlankTitle
- insertShouldReturnForbiddenWhenClientLogged
- insertShouldReturnUnauthorizedWhenInvalidToken


**ScoreContollerRA:**
- saveScoreShouldReturnNotFoundWhenMovieIdDoesNotExist
- saveScoreShouldReturnUnprocessableEntityWhenMissingMovieId
- saveScoreShouldReturnUnprocessableEntityWhenScoreIsLessThanZero


## Critérios de avaliação:
- [x] GET /movies deve retornar 200 quando não forem informados argumentos
- [x] GET /movies deve retornar 200 com página de filmes quando um título for informado
- [x] GET /movies/{id} deve retornar 200 com um filme quando o id existir
- [x] GET /movies/{id} deve retornar 404 quando id não existir
- [x] POST /movies deve retornar 422 quando informado nome em branco
- [x] POST /movies deve retornar 403 quando CLIENT logado
- [x] POST /movies deve retornar 401 quando token for inválido
- [x] PUT /scores deve retornar 404 quando id do filme não existir
- [x] PUT /scores deve retornar 422 quando id do filme não for informado
- [x] PUT /scores deve retornar 422 quando valor do score for menor que zero

## Competências avaliadas:
- Testes de API com RestAssured e Spring Boot.