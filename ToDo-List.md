### Personagens 3D e Animação
* Pedir ajuda ao Gonçalo para reaproveitar animações já feitas por ele, e aplicá-las aos corpos actualmente existentes

### Sensores Fisiológicos
* Ler em tempo real os dados provenientes dos sensores fisiológicos, e filtrá-los pela informação mínima relevante: ex: Frequência cardiaca, Musculos activos (true/false) e respectiva intensidade de activação muscular. 
* Enviar os dados simplificados (obtidos a partir dos sensores) para unity através de websockets ou outra tecnologia de comunicação semelhante.
* Guardar a informação dos sensores do lado do unity, e utilizá-la para por exemplo determinar se o utilizador já fez o exercício de "segurar uma bola imaginária".

### Lógica de Interacção
Sessão 1
* Mostrar texto de Introdução, onde é explicado o funcionamento da vela (scene 1) (mostrar a vela junto com a descrição)
* Lógica de Interação vela, quando o utilizador clica na vela, a vela acende-se e faz display de uma animação, passa-se para a cena seguinte
* Utilizador escolhe um nome para o seu avatar, quando clica no ok/next, o nome é guardado e passa-se para a cena seguinte
* Mostrar texto onde é explicado o funcionamento do ME-Meter (mostrar o ME-Meter)
* O utilizador tem que clicar no ME-meter. Ao clicar, o Me-Meter muda o seu nível para o nível indicado pelo utilizador (ao clicar). Passado algum tempo (60 segundos) do utilizador ter clicado, passa-se para a cena seguinte.
* Mostrar texto onde é introduzida a I-BOX (Mostrar a I-Box)
* Mostrar mais texto
* Nova utilização do ME-Meter, agora o utilizador tem que voltar a especificar o seu nível emocional.
* Mostrar texto de fecho de sessão
* Mostrar vela acesa, o utilizador tem que carregar na vela para a apagar e assim terminar a sessão

Sessão 2
(Reutilizar, sempre que possível, lógica das sessões anteriores)
* Interacção Vela
* Interacção Me-meter (O utilizador tem que especificar o seu estado emocional)
* Mostrar Texto de introdução ao Mindfulness exercise
* Mindfullness exercice. Consiste em fazer play de um video (qq coisa parecida a isto: https://www.youtube.com/watch?v=QNmMH6tqiMc). Depois de visualizar o video, é pedido ao utilizador para relaxar (isto é medido com os sensores fisiológicos). Se o conseguir fazer com sucesso (ou se passar um determinado tempo), passa para a fase seguinte. Se o utilizador conseguir relaxar, ganha pontos adicionais que vão aparecer na I-Box.
* Mostrar texto de Introdução ao BASICPH.
* BASICPH. É dado ao utilizador um conjunto de cartas (pertencendo cada uma delas a uma das categorias do BASICPH). O utilizador deve atribuir cada carta à categoria certa, arrastando-a para junto da letra correspondente. Por cada carta classificada correctamente, o utilizador ganha pontos que são adicionados à sua I-Box.
* Não me lembro, tenho que falar com o Nuno
* Não me lembro, tenho que falar com o Nuno
* Interacção Me-Meter
* Mostrar texto de fecho de sessão
* Mostrar vela acesa, o utilizador tem que carregar na vela para a apagar e assim terminar a sessão

Sessão 4 (alterada)
* Me-Meter (se remover-mos o me-meter da sessão 1, temos que colocar aqui a introdução ao me-meter).
* **(novo)** Introdução ao exercício de Facial Mindfulness
* **(novo)** Exercício de Facial Mindfulness. É mostrada ao utilizador uma imagem da cara do avatar. O utilizador pode clicar em partes da cara (testa, sobrancelhas/olhos, bochecha esquerda, bochecha direita, boca), para indicar que partes da cara estão activas num determinado momento (as partes seleccionadas devem ficar avermelhadas). Ao clicar de novo voltam a ficar com a cor normal. É pedido ao utilziador para fazer expressões faciais à medida que vai seleccionando as áreas activa da cara. 
* Introdução ao exercício de Breathing Regulation
* Exercício de Breathing Regulation. Aqui aparece o avatar do utilizador na cena, com a animação **breathing_exercise**. Depois desta animação pode usar-se a animação **idle_stationary** que na realidade é uma animação de respirar relaxadamente. 
* Introdução ao exercício de Active/Shaking Meditation
* Parte 1 do exercício de Active/shaking Meditation, é tocada uma música, e o avatar do utililizador dança (usar as animações criadas para o efeito: **dancing**). A musica deverá ser o **"gan gan style"**. Neste exercício usa-se o sensor de hearthbeat para detectar o batimento cardiaco do utilizador (deverá subir). 
* Parte 2 do exercício de Active/shaking. Parecido ao anterior, mas em vez de dançar ao som de uma musica, o utilizador deverá abanar-se energicamente (o Avatar também tem uma animação própria para o efeito: **shaking** e **shaking2**, usar uma delas ou as duas animações).
* Introdução ao exercício de Progressive Muscle relaxation.
* Parte 1 do Exercício de progressive muscle relaxation. O avatar apareçe fazendo uma animação de fechar uma bola imaginária na mão (animação: **squeezing_ball_with_one_hand**) (não é preciso ter a bola para já). O utilizador deve fazer o mesmo. Vamos usar o sensor muscular para medir a tensão nos musculos da mão. No fim de contrair deverá relaxar (usar animação **idle_stationary** se for preciso).
* Parte 2 do exercício de PMR. O utilizador deverá esticar os braços para a frente, depois para cima, depois relaxar. O Avatar deverá fazer o mesmo (animação: **streaching_exercise**).
* Parte 3 do exercício de PMR. O Utilizador deve imaginar que é um caracol e que aparece um perigo, o que faz o caracol recolher-se para dentro da sua casa. O utilizador deverá levantar os ombros às orelhas e encostar a orelha ao peito. O avatar faz o mesmo (animação: **snail_exercice**). **Colocar a imagem do caracol por cima do background**.
* **(novo)** Parte 4 do exercício de PMR. O utilizador deve-se imaginar na praia e como se estivesse a fazer força e afundar os pés na areia (animação: **sand_exercise**). 
* IBox: Inner sensations. O utilizador deve escolher uma cor para o fundo da IBox de acordo com cores que representem um estado de relaxamento. Apareçem vários borrões de tinta, ao escolher um a cor da Ibox deve mudar. 
* Apagar a vela e fechar a sessão. 
