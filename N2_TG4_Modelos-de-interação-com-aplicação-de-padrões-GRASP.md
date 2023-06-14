## Modelos de interação com aplicação de padrões GRASP

***

![buscarSelect drawio](https://github.com/CaueLonghi/MUSICHAT/assets/99998378/fbfd9f5d-5ded-4b93-9bf8-9ab844de1e0a)

***

* **Tela Login:** Responsável por exibir os campos para preenchimento do usuário e da senha. Logo envia para a **Fachada** que faz a verificação das credenciais no **Banco Login**.

* **Fachada:** A **Fachada** funciona como um **Controller**, sendo um intermediário de todos os componentes do sistema.

* **Tela Menu:** Exibe todas as principais funções do app.

* **Tela Busca:** Responsável por exibir as musicas relacionadas com a busca selecionada pelo usuário. Sendo requisitada à **Fachada** que busque no **Banco Musica**, as musicas relacionadas.

* **Tela Player:** chamada pela **Tela Busca**, exibe um player com a musica selecionada pelo usuário.
