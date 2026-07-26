Perguntas do Fomulário de WebFrontend:

Investigação (GET vs. POST e a codificação):

Resposta:Ao utilizar method="post", os dados do formulário foram enviados de forma oculta 
no corpo da requisição HTTP (body), enquanto com method="get" os dados foram anexados visivelmente à 
barra de endereço (URL) após o sinal de "?". O método POST faz mais sentido para o formulário de inscrição 
por ser mais seguro para transmitir dados pessoais do atleta (como telefone e nascimento) e por não expor 
informações no histórico do navegador.

A reflexão:
Pergunta 1:Que tema você escolheu e por quê?

Resposta:Escolhi o tema de "Inscrição para Peneira de Futebol" por ser um assunto prático e muito comum na vida de quem joga futebol. Além disso, é perfeito para explorar diferentes controles de formulário para avaliar o perfil dos atletas, e também porque eu gosto de futebol.

Pergunta 2:Por que você usou GET ou POST no seu formulário?

Resposta:Optei pelo método POST para proteger os dados pessoais e de contato do jogador (como telefone, e-mail e data de nascimento), mantendo o envio seguro e limpo no corpo da requisição HTTP.

Pergunta 3:Cite um momento em que teve que decidir entre dois controles (por exemplo, select
ou radio ) e explique sua escolha.

Resposta:Decidi usar botões de rádio (radio) para a escolha do pé dominante, pois existiam apenas três opções fixas e diretas (Direito, Esquerdo, Ambidestro). Já para a posição de preferência no teste, optei pelo menu suspenso (select) para economizar espaço na tela e organizar as posições de forma mais clara para o avaliador.

Pergunta 4:O que você faria diferente se tivesse mais tempo?

Resposta:Com mais tempo, adicionaria um estilo visual refinado usando CSS (com as cores do clube/organizadores da peneira), responsividade para celulares e um campo de envio de arquivo (<input type="file"> com enctype="multipart/form-data") para o atleta anexar um atestado médico recente ou documento de identidade obrigatório para a realização do teste.