# escala_musica
Utilitário para geração de escalas de músicos semanais

## Descrição

Você deve criar uma skill que monte uma escala semanal de músicos para tocar na igreja. O usuário deve envia a instrução da escala da semana, e a skill deve retornar as pessoas com os respectivos instrumentos. A escala deve ser formada completa(violão, guitarra, baixo, bateria e teclado). Para cada instrumento, existe uma lista de preferências. Porém, a primeira pessoa da preferência não pode tocar em semanas subsequentes. Por exemplo. Se o Christian (número 1 na preferência) tocou nessa semana, não pode tocar na seguinte; quem deve tocar é o segundo na preferência(no caso , o Alan) e assim por diante. Não é permitido montar a escala com o mesmo músico tocando mais de um instrumento. A configuração da escala deve ser feita informando pelo menos um músico e um instrumento. Pode ser configurada também excluindo um músico. Se uma pessoa tocou determinado instrumento na semana passada, e o usuário quiser escalar de novo, no mesmo instrumento, sabendo que a pessoa tocou na semana passada... então deve permitir, desde que seja citado na instrução. Eu preciso que a skill guarde a escala da semana passada e a escala atual.

## Exemplos

"Vamos montar uma escala sendo o Wagner no teclado".

"A escala dessa semana não pode ter o Wesney".

"Monte uma escala com o Natan no baixo e o Christian na bateria".

"Faça a escala dessa semana com as pareferências padrão".

### Semana passada

Bateria - Christian

Teclado - Wagner

Violão - Vinicius

Baixo - Werberson

Guitarra - Pedro


### Semana atual

Bateria - Alan

Teclado - Wagner

Violão - Léo

Baixo - Pedro

Guitarra - Ravik

## Instrumentos, Instrumentistas e Preferências

### Violão

1. Vinicius
2. João
3. Léo
4. Messias
5. Werberson
6. Pedro
7. Wagner

### Guitarra

1. Ravik
2. Pedro
3. Wagner

### Baixo

1. Natan
2. Pedro
3. Werberson
4. Wagner

### Bateria

1. Christian
2. Alan
3. Wesney
4. Wagner

### Teclado

1. Wesley
2. Wagner