### Português
O seguinte algoritmo é uma forma simples de transformar um caso de uso de um diagrama de caso de uso para um diagrama ECB.

```
para cada Autor conectado ao caso de uso selecionado:
    crie uma Fronteira com o nome do Autor como sufixo
    conecte o Autor à fronteira recém criada

crie um Controlador com o nome do caso de uso selecionado como sufixo

para cada Fronteira:
    conecte-a ao Controlador recém criado

se não há nenhuma Entidade:
    crie uma Entidade geral

conecte o Controlador criado à Entidade
```

Embora, há algumas limitações:
- Se assume que há um caso de uso selecionado e há um autor conectado à ele.
- Não está adaptado a dar suporte para atualizações do diagrama de caso de uso, como criar mais autores, deletar autores, mudar o nome do diagrama ou até deletá-lo.
- Não atualiza conforme o usuário solicita para ser gerado o diagrama ECB para outros casos de uso utilizando o diagrama ECB gerado anteriormente.

Com isso, funciona apenas na primeira execução para um caso de uso exclusivo de um diagrama de casos de uso.

-----------------------------------------------------------------------------------------------------------------------
### English
The following algorithm is a simple way to transform an use case from an use case diagram to an Entity Control Boundary diagram.

```
for each Author connected to the selected use case:
    create a Boundary with the Author's name as sufix
    connect the Author to the just created Boundary

create a Controller with the selected use case's name as sufix

for each Boundary:
    connect it to the just created Controller

if there isn't any Entity:
    create a general Entity

connect the created Controller to the Entity
```

Although, there are some limitations:
- It assumes that there is a selected use case and there are author connected to it.
- It's not adapted to support updates on the use case diagram, like create more authors, delete authors, change the use case's name or even delete it.
- It doesn't update as the user requests to be generated the ECB diagram for other use cases using the previous generated ECB diagram.

In this sense, it's only for the first execution for an exclusive use case from an use case diagram.


