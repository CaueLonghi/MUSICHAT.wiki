# **Diagrama de Componentes**
![tg52](https://github.com/CaueLonghi/MUSICHAT/assets/99998378/8fae4c0f-6606-43c6-9b05-050df6de0219)


* **_Interface Autenticação_** se conecta com a os **Autenticadores** para fazer verificações de login
* Os **Autenticadores** permitem acesso a **Interface do App**, que dependem do OK do negócio, se tornando também dependente do **Gerenciador do App** para cada ação dentro do aplicativo, como abrir um chat ou musica.
* No **SGBD**, é onde fica armazenado todas as musicas e informações dos artistas e usuários comuns, toda requisição deve ser feita finalmente por lá.
* O acesso das **Entidades** é realizado tanto quanto pelos **Gerenciadores**, quanto pelas **Interfaces**para a exibição das informações.





