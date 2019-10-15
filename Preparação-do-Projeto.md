A arquitetura do projeto foi baseada no conceito de arquitetura em camadas, utilizado para organização do projeto segregando cada camada por sua responsabilidade, organizando o código fonte de maneira logica, proporcionando facilidade na manutenção do código implementado. Para esta solução adotamos as seguintes camadas.

* **Model.Entidades** : Responsável por manter as entidades do ambiente (classes, estruturas, enumeradores).
* **Model.Infraestrutura** : Responsável por manter as classes de acesso a fonte de dados (banco de dados relacionais)
* **LogicaNegocio** : Responsável por impor a logica de negocio do ambiente
* **Site**: Camada de Visualização da aplicação

Estas camadas estão adicionadas no projeto porem não foram referenciadas deixando para o candidato preparar sua solução, as camadas deverão ser referenciadas da seguinte maneira : 

* **Model.Entidades** : Não tem dependência de nenhuma camada
* **Model.Infraestrutura** : Deve referenciar somente a camada **Model.Entidades**
* **LogicaNegocio** : Deve referencia as camadas **Model.Entidades** e **Model.Infraestrutura**
* **Site** : Deve referenciar somente as camadas **Model.Entidades** e **LogicaNegocio**

Após a correta implementação da solução, a mesma estará pronta para o inicio do desenvolvimento