# ER
—

## A1
ok

## A2
Atores de APIs externas não clarificam qual a API que vai ser usada. 
Um utilizador bloqueado tem que especializar o utilizador autenticado, senão não conseguem identificar quem é. 
User stories são uma forma de especificação de requisitos, US007 tem um e.g., o que indica que podem haver outros items; devia ser explicito todos os items pelos quais se poderia filtrar os dados. 
Zen mode não é importante o suficiente para justificar prioridade média. 
US604 unlock appeal não deve ser prioridade alta se criar o appeal é prioridade baixa

## A3
Uso de espaço nos wireframes não é consistente entre páginas. 
Tamanho relativo dos elementos pode não estar proporcional

# EBD
—

## A4
Diagrama UML muito completo, bom trabalho. 

## A5
—

## A6
No workload, items que crescem com diferentes orders de grandeza não podem ter uma dimensão estimada igual. 
Sugerem clustering sobre tabela de posts. Como está constantemente a crescer e tem alta cardinalidade, não é uma boa opção. 
Indice FTS poderia permitir pesquisar também sobre comentários, com menor peso.
Relevancia do trigger04 podia estar mais bem explicado.
Trigger para não permitir apagar dados relacionados com outros podia ser conseguido com ON DELETE RESTRICT. 
Ficheiro de populate não incluido e link no PDF já não existe no repo. 

# EAP
—

## A7
vários endpoints não têm interface html (get), só são usados via JS, podiam ter sido prefixados com /api/

## A8
svg no html torna o html mais dificil de ler e não permite usar a cache do browser de ficheiros. Seria melhor como link. 
código do pusher comentado. Se não é usado, não deve chegar à branch main. 

# PA
—

## A9
editar utilizadores como admin não volta para lista de users, vai para página do user. 
zonas protegidas não têm página de 403, redirecionam sem feedback ao utilizador. 
sem comentários no código


## A10
—
