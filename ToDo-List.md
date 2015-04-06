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