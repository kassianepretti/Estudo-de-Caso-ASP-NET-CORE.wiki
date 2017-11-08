
O Entity Framework Core foi lançado para o desenvolvimento de aplicações  que utilizam o framework .NET Core. Para quem não conhece o EF é um conjunto de tecnologias no ADO.NET que permite que as tabelas do banco de dados sejam manipuladas como entidades, desta forma o desenvolvedor trabalha com um alto nível e abstraindo a interação  com o banco de dados. 

O EF Core trouxe algumas novidades com adição de novos recursos e mudanças na implementação no mapeamento do código para o banco de dados, **Code First**. Ainda foram identificados alguns recursos que eram menos usados e que foram retirados da versão  Core. Já outros importantes, como **Lazy Loading** (carregamento de dados por demanda) ainda não foram adicionados. Como o EF Core ainda não está estável essa e outras funcionalidades podem ser inseridas em novas atualizações de versão. 
Abaixo estão listadas algumas mudanças importantes presentes na versão 2.0:
1. Code First
* O comando **Enable-Migration** foi removido. Não é necessário executar o comando para criação da estrutura de pastas do **Migration**. Podemos executar o comando **Add-Migration** _<nome_arquivo>_ que a estrutura será criada caso não exista; 

* A classe **EntityTypeConfiguration** foi removida. Esta era herdada pela classe que implementava a configuração dos atributos da entidade para a criação/atualização da tabela no banco de dados. Agora esta configuração é realizada direto no objeto **ModelBuilder**, o parâmetro do método **OnModelCreating**; 

* A configuração da chave primária da tabela é composta por dois métodos que se complementam: **ForSqlServerUseIdentityColumns** e **ValueGeneratedOnAdd**. O método ForSqlServerUseIdentityColumns especifica que todas as chaves primárias do banco de dados utilizarão a propriedade **IDENTITY** do SQL Server, deverá ser invocado no objeto **ModelBuilder** do método **OnModelCreating**. O método **ValueGeneratedOnAdd** deverá ser invocado na configuração do atributo da classe que será utilizado como chave primária e indica que o valor do campo será atribuído automaticamente pelo banco de dados quando um novo registro for inserido na tabela. Os tipos de dados que poderão ser setados automaticamente são **Identity**, **rowversion** e **GUID**. Para outros tipos deverá ser realizada uma configuração manual ou criação de triggers; 

* Para o relacionamento n:n a tabela associativa não existe somente no mapeamento do relacionamento entre as tabelas como nas versões anteriores EF 6.x. Deverá ser criada uma classe para representar a tabela associativa no domínio da aplicação; 

* Método OnDelete que irá definir o comportamento dos registros dependentes quando ocorrer a exclusão do registro principal. Existe os seguintes comportamentos a serem setados: 

**Cascate:** Deleta os registros dependentes em cascata;

**Restrict:** Os registros dependentes permanecem inalterados. Quando o registro principal for deletado uma exceção será lançada; 

**SetNull e ClientSetNul:** É atribuído o valor NULL para a chave estrangeira dos registros dependentes. Caso o campo não permitir o valor NULL uma exceção será lançada. 
 
2. Configurações Gerais 
* Algumas funcionalidades das versões anteriores ainda não estão presentes na versão EF Core como **Lazy Loading** e Resiliência de Conexão. A implementação destas funcionalidades pode ser contemplada em futuras atualizações.

3. Filtros 
* **Model-level query filters** está disponível na versõa EF Core 2.0. Poderá ser criado um filtro com uma expressão **LINQ** que será adicionado em todas as consultas realizadas a uma determinada tabela. O filtro deverá ser definido na entidade raiz da hierarquia no método **OnModelCreating**; 

* **EF.Function** disponível na versão EF Core 2.0, contêm funções prontas para serem utilizadas em consultas. Um dos métodos contidos é o **Like **que funciona como o comando sql sendo possível inserir os caractes '%' e '_'. 

Referências: 
* [Visão geral do Entity Framework](https://msdn.microsoft.com/pt-br/library/bb399567(v=vs.110).aspx) 
* [Entity Framework Core Quick Overview](https://docs.microsoft.com/en-us/ef/core/)
* [An Introduction To Entity Framework Core](http://www.learnentityframeworkcore.com)
* [Entity Framework Core: Criando bases de dados com Migrations](http://www.devmedia.com.br/entity-framework-core-criando-bases-de-dados-com-migrations/36776 )
