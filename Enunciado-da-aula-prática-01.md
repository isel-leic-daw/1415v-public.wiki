Desenvolva uma aplicação sobre labirintos 2D, MaZe. Tenha em conta os seguinte requisitos:

Os labirintos são compostos por salas com uma a quatro portas para outras salas. Cada sala tem um identificador curto e um nome. As portas para outras salas encontrar-se a norte, este, sul e oeste. Não existe o conceito de sala de entrada ou saída. A descrição de um labirinto indica qual é a sala de entrada. As salas de saída são as que tiverem uma ligação especial de saída. 

![/api/mazes/simple](https://cloud.githubusercontent.com/assets/174127/6466350/d67b3526-c1be-11e4-91e9-d3413820aa64.jpeg)

* Deve ser criada uma **API HTTP** para acesso acesso à informação sobre:
  * o labirinto, ou seja, o seu nome e sala de entrada
  * cada uma das salas, sendo na resposta indicado o nome da sala, e as ligações disponíveis para outras salas
  * o labirinto deve estar acessível em `/api/mazes/<nomedolabirinto>` (e.g. `/api/mazes/simple`)
  * as salas do labirinto devem estar acessíveis a partir de URL(s) à sua escolha

* Deve implementar uma **Aplicação Cliente** para navegação no labirinto
  * nesta aplicação é indicado o URL do labirinto numa caixa de texto
  * depois de indicar o URL do labirinto e clicar num botão para iniciar a aplicação:
       * (A) entra na sala inicial
       * (B) são apresentas as opções de ligação para outras salas
       * (C) é escolhida uma das opções 
       * (D) a aplicação entra na sala indicada pela opção escolhida
       * (E) se a escolha for a saída, a aplicação termina
       * (F) caso contrário, volta a (B)
  * deve mostrar o registo de actividade no labirinto (salas visitadas, e direcção usada) numa caixa de texto
  * a aplicação cliente deve estar acessível em `/walker/index.html`

* A Web API deve ser desenvolvida em NodeJS e o cliente em HTML usando AJAX para comunicar com a API. Na implementação do cliente deve configurar o módulo _static_ para servir o conteúdo estático a partir do sistema de ficheiros (i.e. `app.use(express.static(path.join(__dirname, 'public')));`).

* Deve fazer deploy da aplicação para o heroku e usar a seguinte convenção de nomes de aplicação: `daw-1415v-li61d-g00-maze`. 
* A raiz do site deve apresentar dois _hyperlinks_, um para o labirinto (e.g. `/api/mazes/simple`) e outro para o cliente (`/walker/index.html`). 


* Sugere-se a utilização do seguinte objecto JSON para representar um labirinto.

```javascript
{
  "_id" : "simple",
  "title" : "A Beginner's Maze",
  "rooms" : {
      "room0":{"title":"Entrance Hallway", "doors":[1,1,1,0]},
      "room1":{"title":"Hall of Knives", "doors":[1,1,1,0]},
      "room2":{"title":"Library", "doors":[1,1,0,0]},
      "room3":{"title":"Trophy Room", "doors":[0,1,0,1]},
      "room4":{"title":"Pantry", "doors":[0,1,1,0]},
      "room5":{"title":"Kitchen", "doors":[1,0,1,0]},
      "room6":{"title":"Cloak Room", "doors":[1,0,0,1]},
      "room7":{"title":"Master Bedroom", "doors":[0,0,1,0]},
      "room8":{"title":"Fruit Closet", "doors":[1,1,0,0]},
      "room9":{"title":"Den of Forks", "doors":[0,0,1,1]},
      "room10":{"title":"Nursery", "doors":[1,0,0,1]},
      "room11":{"title":"Laundry Room", "doors":[0,1,1,0]},
      "room12":{"title":"Smoking Room", "doors":[1,0,1,1]},
      "room13":{"title":"Dining Room", "doors":[1,0,0,1]},
      "room14":{"title":"Sitting Room", "doors":[0,1,1,0]},
      "room15":{"title":"Standing Room", "doors":[1,1,1,0]},
      "room16":{"title":"Hobby Room", "doors":[1,0,1,0]},
      "room17":{"title":"Observatory", "doors":[1,1,0,0]},
      "room18":{"title":"Hot House", "doors":[0,1,0,1]},
      "room19":{"title":"Guest Room", "doors":[0,0,1,0]},
      "room20":{"title":"Servant's Quarters", "doors":[1,0,0,1]},
      "room21":{"title":"Garage", "doors":[0,0,0,1]},
      "room22":{"title":"Tool Room", "doors":[0,0,1,1]},
      "room23":{"title":"Banquet Hall", "doors":[1,1,0,1]},
      "room24":{"title":"Spoon Storage", "doors":[0,0,1,1]}
    }
}
```

As salas (room##) são organizadas no labirinto de acordo com a seguinte imagem. O _array_ `doors` indica as ligações abertas (`0`) para outras salas pela ordem `[Norte, Oeste, Sul, Este]`.

![](https://cloud.githubusercontent.com/assets/174127/6481004/5daff0f8-c251-11e4-99db-285c3ec651f4.png)
