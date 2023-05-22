TG4 - Modelos de interação com aplicação de padrões GRASP

![edu trab drawio](https://github.com/CaueLonghi/MUSICHAT/assets/111789915/5fce7a09-ff98-43fd-8164-75f85b034511)


- O objeto "Comunidade" atua como um criador, criando uma nova instância de si mesmo quando o usuário seleciona uma comunidade para entrar. Isso segue o padrão Creator.

- O objeto "Comunidade" também atua como um especialista ao receber e lidar com a solicitação de entrada na comunidade. Ele tem as informações e conhecimentos necessários para avaliar a solicitação. Isso segue o padrão Expert.

- O objeto "Usuário" assume o papel de controlador ao confirmar a entrada na comunidade. Ele coordena as ações entre os objetos "Usuário" e "Comunidade". Isso segue o padrão Controller.

- O baixo acoplamento é mantido entre os objetos, conforme o objeto "Comunidade" notifica o objeto "Dono da comunidade" sobre a solicitação de entrada e o objeto "Comunidade" notifica o objeto "Usuário" sobre a aceitação da solicitação.