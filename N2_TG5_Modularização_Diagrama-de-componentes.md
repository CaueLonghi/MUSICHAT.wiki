# **Diagrama de Componentes**
![tg52](https://github.com/CaueLonghi/MUSICHAT/assets/99998378/8fae4c0f-6606-43c6-9b05-050df6de0219)


* **_Interface Autenticação_** se conecta com a os **_Autenticadores_** para fazer verificações de login
* Os **_Autenticadores_** permitem acesso a **_Interface do App_**, que dependem do OK do negócio, se tornando também dependente do **_Gerenciador do App_** para cada ação dentro do aplicativo, como abrir um chat ou musica.
* No **_SGBD_**, é onde fica armazenado todas as musicas e informações dos artistas e usuários comuns, toda requisição deve ser feita finalmente por lá.
* O acesso das **_Entidades_** é realizado tanto quanto pelos **_Gerenciadores_**, quanto pelas **_Interfaces_** para a exibição das informações.





