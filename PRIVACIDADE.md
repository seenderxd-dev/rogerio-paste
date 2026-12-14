# Política de privacidade do Relic Paste

Versão de 14 de dezembro de 2026, para o Relic Paste 1.0.0.

Esta política explica o que o Relic Paste faz com dados: o que fica no seu computador, o que se conecta com a internet e o que pode chegar ao autor. Ela descreve o que o programa faz na versão 1.0.0.

## Quem é o responsável

Matheus, o autor do Relic Paste (Cult Production), é o responsável pelos dados descritos aqui.
Contato: contato@cultproduction.com.br

## O que é o Relic Paste

Um painel para o Adobe Premiere Pro e o After Effects que cola na timeline ou na composição o que você copiou. Ele tem três partes, todas no seu computador:
- o painel, dentro do Premiere Pro ou do After Effects;
- um programa auxiliar (o "ajudante");
- uma extensão do Google Chrome, opcional.

Ele não tem conta, cadastro nem anúncio.

## O que ele usa só no seu computador (não vai para o autor)

- **A área de transferência**, quando você clica em PASTE: a imagem, o arquivo ou o endereço que você copiou. A imagem é gravada no seu computador, numa pasta com o nome do projeto dentro de Documentos\Relic Paste (ou da pasta que você escolheu no painel), e colocada na timeline ou na composição. Os arquivos provisórios são apagados depois de usar, ou em até 1 dia.
- **O nome do programa de onde a imagem foi copiada** (por exemplo, "chrome" ou "discord"). Serve só para decidir se o painel pergunta antes de buscar o original na internet. Não é guardado nem enviado.
- **Extensão do Chrome:** quando você clica com o botão direito numa imagem ou vídeo e escolhe "Jogar no Premiere/After", ela recebe **só o endereço (URL) dessa imagem ou vídeo**. Ela entrega esse endereço ao ajudante no seu próprio computador, e o ajudante passa para o painel. A extensão não lê as páginas que você visita e não manda nada para a internet. Ela pede ao Chrome só quatro permissões: o menu do botão direito (contextMenus), conversar com o ajudante no seu computador (nativeMessaging), mostrar avisos (notifications) e lembrar, só neste Chrome, que você clicou em "Concordo" (storage).

## Conexões que ele faz com a internet

- **Com o site da imagem:** quando é preciso, o ajudante baixa a imagem, GIF ou vídeo original direto do site de onde ela veio. O site recebe o pedido como em qualquer visita: o seu endereço IP e o nome "RogerioPaste/<versão>". Não usa cookies, login nem sessão do navegador. Para imagens copiadas fora do navegador (Discord, e-mail), o painel pergunta antes.
- **Com o GitHub, para procurar versão nova:** ao abrir o painel, no máximo a cada 3 horas, ou quando você clica em "procurar versão nova". O GitHub recebe o seu IP e o nome do programa. Nada sobre você ou seus projetos vai junto. Uma versão nova só é instalada se você clicar em "Atualizar".
- **Com o Claude, só se você conectar:** se você conectar o Relic Paste ao Claude (Claude Desktop ou Claude Code), o Claude recebe o que pedir e as respostas: o nome do projeto, a sequência ou composição aberta, o tempo da agulha, os marcadores da timeline, os nomes dos arquivos nas pastas em que ele procurou, os links ou arquivos que ele mandou colar e a resposta do painel. Isso vai para a Anthropic pela sua própria conta do Claude, pelos termos dela; nada vai para o autor. O Relic Paste nunca se conecta ao Claude sozinho.
- **Com o Sentry, para os relatórios de problema:** só se você aceitar. Veja abaixo.

## Relatórios de problema

### A pergunta na primeira abertura
Na primeira vez que o painel abre, ele pergunta: "Mandar relatórios de problema para o autor?", com os botões "Sim, mandar" e "Não, obrigado".
- **Sim, mandar:** os problemas guardados vão sozinhos, no máximo a cada 6 horas.
- **Não, obrigado**, ou ainda sem resposta: **nada é enviado sozinho**.
- Você pode mudar a resposta quando quiser na tela "problemas", na caixinha "Mandar os problemas automaticamente para o autor".
- O botão "Mandar agora", na mesma tela, envia na hora quando você clica, menos se você escolheu "Não" (na pergunta ou desmarcando a caixinha).
- O botão "Copiar relatório" só copia o texto para você mandar à mão, se quiser. Nada sai sozinho por ele.

### O que é guardado no seu computador
Quando alguma operação dá errado, o painel grava em `%LOCALAPPDATA%\ClipboardPaste`:
- o código do problema (por exemplo, `conversao_falhou`) e a operação (colar, Chrome, atualizar);
- a data e a hora, e quanto tempo a operação levou;
- as versões do Relic Paste, do Premiere Pro ou do After Effects e do Windows;
- um detalhe técnico do erro (no máximo 160 caracteres): o tipo do erro e onde ele aconteceu no programa. Antes de gravar, o painel troca por marcadores (`<caminho>`, `<arquivo>`, `<endereço>`, `<email>`, `<usuário>`) os caminhos de pasta, os nomes de arquivo de mídia e de projeto, os endereços de site, os e-mails e o seu nome de usuário do Windows. **Limitação:** essa troca procura padrões conhecidos e pode deixar passar parte de algum texto. Por exemplo, num nome de arquivo com espaços, as primeiras palavras podem ficar;
- **um número desta instalação**: 8 letras e números, sorteado na primeira vez. Ele não contém o seu nome nem dados do seu computador. Mas **é sempre o mesmo** enquanto o painel estiver instalado, então junta os relatórios do mesmo computador ao longo do tempo. Por isso os relatórios **não são anônimos**: são identificados por esse número. Ele aparece na tela "problemas".

O painel também conta quantas operações deram certo e quantas deram errado desde o último envio.

### O que é enviado, se você aceitar
Os problemas guardados (até 100 por vez), com os itens acima, e a contagem de operações que deram certo e errado. Problemas iguais vão juntos, como um só com a quantidade de vezes, e cada tipo de problema vai no máximo uma vez por dia. Depois de um envio que deu certo, os problemas enviados saem da lista que espera no seu computador. Se o envio falhar (sem internet, ou o serviço recusou), eles continuam guardados e o painel tenta de novo depois.

### Para que serve
Para o autor descobrir o que mais dá errado e corrigir. Não é usado para propaganda, não é vendido e não é usado para outro fim.

### Base legal
O seu consentimento: a resposta "Sim, mandar", a caixinha marcada ou o seu clique em "Mandar agora". Você pode retirar a qualquer momento desmarcando a caixinha. Retirar não muda o que já foi enviado; para apagar isso, veja "Seus direitos" abaixo.

### Para onde vai e quem tem acesso
- O envio vai, por HTTPS, para o Sentry (Functional Software, Inc.), um serviço de registro de erros, na conta do autor, com os dados guardados em servidores na União Europeia (Alemanha).
- O Sentry recebe o pedido como em qualquer acesso, incluindo o seu endereço IP. A conta do autor está configurada para não guardar o IP, e o Sentry limpa dados sensíveis que reconhece antes de gravar.
- Os dados ficam fora do Brasil, na União Europeia.
- Quem pode ver os relatórios: o autor e o Sentry, como prestador do serviço. Eles não são compartilhados com mais ninguém.
- Até a atualização de 14 de dezembro de 2026, o Relic Paste mandava para uma planilha do Google na conta do autor. Ela continua recebendo das instalações que ainda não atualizaram e é apagada depois de 12 meses.

### Por quanto tempo fica guardado
- **No seu computador:** os últimos 300 problemas e um registro de até cerca de 1 MB. O mais antigo sai sozinho. O número da instalação fica nas configurações do painel.
- **No Sentry:** 30 dias; depois são apagados sozinhos.

## O que ele não faz

- Não tem conta, cadastro, anúncio nem análise de uso para propaganda.
- Não envia o que você copiou ou colou, nem nomes de projeto ou caminhos de pasta (com a limitação descrita acima).
- A extensão do Chrome não acessa o conteúdo das páginas.

## Seus direitos

Pela LGPD (Lei Geral de Proteção de Dados), você pode pedir confirmação, acesso, correção ou exclusão dos dados ligados à sua instalação, e retirar o seu consentimento.
- Para pedir: escreva para contato@cultproduction.com.br e informe o número da instalação, que aparece na tela "problemas". Sem esse número o autor não consegue achar os seus relatórios.
- Para parar de enviar: desmarque "Mandar os problemas automaticamente para o autor" na tela "problemas".
- Para apagar o que está no seu computador: desinstale pelo Windows (Configurações > Aplicativos > Relic Paste). O desinstalador pergunta se apaga também os registros locais.

## Mudanças nesta política

Se esta política mudar, o texto novo vem junto com a atualização do programa e a data no alto muda.

## Limitações conhecidas

- Os relatórios são identificados pelo número da instalação: não são anônimos.
- A limpeza dos detalhes técnicos é por padrões e pode deixar passar parte de algum texto.
- O número da instalação fica nas configurações do painel e pode continuar lá depois de desinstalar (não conferido).
- Este texto não passou por revisão jurídica.
