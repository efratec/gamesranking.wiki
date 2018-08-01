GamesRanking - API Rest referente ao CRUD e regras de negócios do jogo do GamesRanking

# Configuração do DataSource
=> Foi configurado o banco HSQL no arquivo "application.properties" de teste e no de produção para facilitação dos testes:
spring.datasource.driver-class-name=org.hsqldb.jdbcDriver
spring.datasource.url=jdbc:hsqldb:mem:.
spring.datasource.username="sa"
spring.datasource.password=

# Migração com Flyway
Ao inicializar o serviço, automaticamente através da ferramenta flyway, é criada a tabela que será utilizada nos testes, localizado em "src\main\resources\db\migration"

# Serviços da API
=> Lista Jogadores = http://localhost:8080/players 
=> Salvar jogador = http://localhost:8080/players/save
=> Atualizar jogador = http://localhost:8080/players/update
=> Excluir jogador = http://lcoalhost:8080/{id}

