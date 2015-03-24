## Objectivo

O trabalho de DAW tem como objectivo adicionar suporte, ao Thoth, para gestão de [portfólio](http://pt.wikipedia.org/wiki/Portf%C3%B3lio) dos seus utilizadores, alunos e docentes.

Este trabalho será desenvolvido em três fases. Na primeira fase será desenvolvida uma Web API que expõe a funcionalidade da aplicação, seguindo os princípios de desenho estudados nas aulas. Na segunda fase será criada uma aplicação SPA, em AngularJS, para apresentação e manipulação dos dados relativos à aplicação. Na terceira fase serão abordados aspectos não funcionais da aplicação, em particular o alojamento online.

### Integração com o Thoth

A integração com a plataforma Thoth será realizada com a disponibilização de uma versão simplificada do modelo de dados (esquema e base de dados de teste). Os alunos devem criar novas tabelas para os dados que pretendem persistir, evitando alterar tabelas existentes.

## Funcionalidades

Neste trabalho pretende-se que implemente uma API Web que expõe as seguinte funcionalidades, que suportam a apresentação e gestão de portfólio de alunos e docentes na plataforma Thoth.

### Elementos de informação do sistema

De seguida apresentam-se os vários elementos de informação que compõem o sistema a implementar.

#### Informação geral

Os alunos e docentes (doravante designados de indivíduos) têm um nome, uma foto, email pessoal (além daquele da instituição), e uma lista de interesses.

Para cada indivíduo deve ser possível indicar informação académica, nomeadamente: escola, curso, ano de início e ano de fim (se aplicável).

Os indivíduos devem poder ainda indicar as suas contas sociais, nomeadamente GitHub, Bitbuket, StackOverflow, Facebook, Twitter, LinkedIn, Google+, Instagram e outras que entretanto sejam configuradas pelo administrador do sistema.

#### Competências técnicas

Como este sistema pretende ser uma base para registo de informação pessoal, mas também técnica, deve ser possível um indíviduo indicar uma ou mais competências técnicas (e.g. NodeJS, ASP.NET Web API, LaTeX). As competências técnicas disponíveis são livres mas a aplicação deve fornecer um mecanismo para listar as que existem no sistema, de forma a minimizar utilização de nomes diferentes para a mesma competência.

#### Trabalhos

Uma das vertentes mais importantes do portfólio do indíviduo é a lista de trabalhos desenvolvidos. Um trabalho deverá conter pelo menos os seguintes campos: título, descrição sumária, descrição longa, data de realização, imagem principal, outras imagens, ligação externa, lista de co-autores, categorias, trabalho em destaque.

#### Colegas de curso

Devido a diversos factores, o contacto com os colegas de curso diminuí quando os indíviduos deixam a instituição de ensino. Para melhorar esta situação, deve ser possível criar grupos de "colegas de curso". Cada aluno pode criar um grupo, ficando responsável deste, dar-lhe um nome (e.g Turma de 2002) e convidar outros colegas para participar. Após aceitar participar no grupo, qualquer membro deve poder colocar mensagens no grupo. Um aluno pode pertencer a vários grupos.

#### Sistema de recomendação

Deve ser possível adicionar recomendações de alunos, docentes e turmas. Estas recomendações deve ser aprovadas, ou recusadas, pelo destinatário da recomendação.


#### Sistema de recompensas

Para cativar os utilizadores a preencher informação neste sistema, deve ser criado um sistema de recompensas na forma de [crachá](http://www.priberam.pt/dlpo/crach%C3%A1). Deve existir um crachá a premiar a edição de elementos em cada um dos tipos de informação do sistema (informação geral, competências, trabalhos, grupo de colegas e recomendação). Pode obter crachás [aqui](https://www.google.pt/search?biw=1920&bih=962&tbm=isch&q=badges+gamification&revid=1217235563&sa=X&ei=02cPVbrlB4X3Uu60gPgC&ved=0CC8Q1QIoBQ). Estes crachás devem ser apresentados na página do utilizador, e deve existir uma descrição associada a cada um de forma a compreender como foi alcançado.



### Restrições do sistema

Toda a informação descrita deve ser configurável ao nível da visibilidade (a configuração pode ser hierárquica). Ou seja, deve ser possível indicar se está disponível de forma pública, para utilizadores autenticados, ou apenas para o próprio.
