---
title: "Política de Privacidade do No Contact: Breakup Reset"
lang: pt
---

# Política de Privacidade do No Contact: Breakup Reset

*Esta é uma tradução. Se ela divergir da [versão em inglês](../privacy), prevalece a versão em inglês.*

Em vigor desde: 2026-12-29

Esta política explica como o No Contact: Breakup Reset (na sua Tela de Início, “No Contact”; o “App”), criado por Stanislau Malchanau (“nós”), trata as suas informações. Em resumo: **nada do que você escreve no App é enviado ao seu ex, a nós ou a qualquer outra pessoa. O App não tem função de envio nem conta. Suas mensagens, notas e datas ficam no seu iPhone e, se você usa o iCloud, no seu próprio iCloud privado, onde não podemos vê-las. O microfone só é usado enquanto você segura ou liga o botão dele, e o som nunca é gravado.**

## 1. Dados que o App guarda

O App guarda no seu aparelho:

- as mensagens que você dá à galinha em vez de enviar, com a hora, o tamanho e as suas respostas às perguntas dela (o que você esperava de uma resposta e, de manhã, se ainda quer enviar);
- os momentos que você marcou: que quis escrever, ligar ou olhar um perfil, e quando passou;
- os contatos que você anota (escreveram para você, uma resposta prática, você olhou, você enviou algo), com a hora e uma nota, se você acrescentar;
- o dia a partir do qual você conta e as suas histórias anteriores, se terminou uma e começou outra;
- o seu plano para a hora difícil, as palavras que você escreve para si e as datas difíceis que acrescenta;
- o nome e o telefone de uma pessoa sua para ligar, só se você acrescentar;
- quando você gritou no microfone, por quantos segundos e em que volume aproximado (seção 4);
- os seus ajustes, o que o App já mostrou e uma mensagem inacabada no campo.

O App nunca pergunta o seu nome nem o nome da pessoa para quem você não quer escrever.

Se você ativar “Bicar de vez” no App, o texto de cada mensagem nova é apagado dois minutos depois de ir para a galinha; ficam só a hora e o tamanho.

Essas anotações podem ser sensíveis. Não temos servidores que as recebam, não temos acesso a elas, e o App nunca as envia a um serviço de IA on-line.

## 2. iCloud

Se você estiver com sessão iniciada no iCloud, o App guarda uma cópia das suas anotações no banco de dados privado da sua própria conta do iCloud, pelo CloudKit da Apple, para que elas voltem em um iPhone novo e apareçam no segundo. O que você escreve (mensagens, notas, palavras para si, planos, datas difíceis, o nome e o número) vai para campos que o CloudKit criptografa. Essa cópia não depende de assinatura. Não podemos vê-la nem lê-la. Quando uma anotação muda, o serviço push da Apple pode acordar o App para buscar a mudança; esse aviso não leva nenhum dado seu. Você pode desativar isso para o App em Ajustes do iOS > [seu nome] > iCloud. O backup do iCloud do seu iPhone também pode incluir os dados do App, conforme os termos da Apple.

## 3. Palavras sobre morte ou se machucar

Quando você dá uma mensagem à galinha, o App a compara, no seu iPhone, com uma lista curta de frases sobre morte e sobre se machucar. Se alguma coincidir, uma linha calma oferece uma pessoa para você ligar. A coincidência não é guardada como tal, não é comunicada a ninguém, não bloqueia nada e não faz parte das nossas estatísticas de uso.

## 4. Microfone e fala

Você pode falar ou gritar em vez de digitar. É opcional, e o iOS pede a sua permissão antes.

- O microfone só escuta enquanto você segura o botão dele, ou depois que você o liga com um toque até tocar de novo, e nunca por mais de um minuto e meio seguido.
- O som é medido pelo volume, vira texto no próprio iPhone e desaparece na hora. Ele nunca é gravado, guardado ou enviado, nem a nós nem à Apple.
- As palavras aparecem no campo da mensagem, como se você as tivesse digitado.
- Se o seu iPhone ainda não tem o modelo de idioma para o reconhecimento de fala no aparelho, o iOS o baixa uma vez da Apple, por Wi-Fi. Nada do que você diz faz parte desse download.
- Depois de um grito, o App guarda a hora, o número de segundos e os decibéis aproximados. Nenhum som.

## 5. Notificações, widgets e Atividades ao Vivo

Os lembretes são programados no seu iPhone, e só se você permitir notificações. O texto deles nunca contém as suas mensagens; um lembrete antes da sua hora difícil pode repetir o plano que você escreveu. Os widgets mostram o número de dias e a galinha com dados do seu aparelho; o widget da Tela Bloqueada mostra um número sem dizer o que ele conta.

Enquanto a galinha segura a sua mensagem, uma Atividade ao Vivo pode mostrar uma barra de dois minutos, sem uma palavra sobre a mensagem. Para tirá-la na hora certa com o App fechado, o App envia ao nosso pequeno servidor de retransmissão o token push da Apple dessa Atividade ao Vivo e a hora em que ela termina. Nenhum texto, número de dias, nome, e-mail, conta ou identificador do aparelho é enviado. O servidor passa a atualização ao serviço push da Apple e apaga o token e a hora logo em seguida. Ele funciona no Cloudflare Workers; como qualquer serviço de internet, a Cloudflare vê o endereço IP de uma solicitação ao entregá-la e pode manter registros técnicos por pouco tempo, por segurança e confiabilidade, conforme a própria política de privacidade dela (https://www.cloudflare.com/privacypolicy/); nós não guardamos esse endereço. Se você desativar as Atividades ao Vivo do App nos ajustes do iOS, nada é enviado.

## 6. Compras

As assinaturas são vendidas e processadas pela Apple na App Store. Não recebemos os seus dados de pagamento. A Apple informa ao App se a sua assinatura está ativa, qual plano você escolheu e o preço dele, se a renovação está ligada e se há uma oferta disponível para a sua Conta Apple. A Apple também informa ao nosso servidor quando uma assinatura é renovada, cancelada, encerrada ou reembolsada; usamos isso só como estatística. A seção 7 diz o que disso vai para as nossas estatísticas de uso.

## 7. Estatísticas de uso e relatórios de falhas

Para saber o que ajuda e onde o App atrapalha, ele envia sinais de uso anônimos à TelemetryDeck, um serviço de análise da TelemetryDeck GmbH (Augsburgo, Alemanha) com servidores na UE. Fora o motor de código aberto Godot, que desenha o mundo da galinha e não envia nada, o código dela é o único no App que não vem da Apple nem de nós.

Um sinal nomeia uma ação no App e nada sobre o conteúdo: por exemplo, que um passo da primeira abertura foi concluído, que uma mensagem foi dada à galinha, que um marco foi alcançado, que o bloqueio foi ligado, que a tela de assinatura ou uma oferta foi mostrada, que um plano foi escolhido, ou que uma assinatura começou, foi renovada, restaurada, encerrada ou reembolsada, que o App pediu uma avaliação ou, como um código curto de erro, que algo não funcionou, como a App Store não responder. Ele leva a hora arredondada e detalhes técnicos gerais: as versões do App e do iOS, o modelo do aparelho, o idioma, a região e o fuso horário, e ajustes de tela e acessibilidade, como o modo escuro ou o tamanho do texto. Quando uma assinatura começa ou é renovada, o sinal leva também o plano, o preço convertido em dólares americanos, a moeda e o país da sua App Store, para vermos quais planos são escolhidos.

Um sinal nunca contém o texto ou o tamanho de uma mensagem, uma data, o seu número de dias, o tipo de contato que você anotou, as suas respostas à galinha, o seu plano, as suas palavras para si, o fato de que ajuda foi oferecida a você, o seu nome, e-mail, Conta Apple ou localização. A sua instalação é identificada só por um identificador aleatório que o App embaralha com sal e hash antes de enviar, de modo que os sinais não levam até você nem podem ser seguidos entre apps. A TelemetryDeck não guarda endereços IP nem usa cookies. Olhamos esses sinais só como estatísticas para melhorar o App; não os vendemos, não os compartilhamos com anunciantes nem os usamos para rastrear você. O App não contém código de publicidade ou rastreamento e não segue você em outros apps ou sites.

À parte disso, se você escolher compartilhar análises com desenvolvedores em Ajustes do iOS > Privacidade e Segurança > Análise e Melhorias, a Apple pode nos dar estatísticas de uso e relatórios de falhas agregados e anônimos. Eles não identificam você.

## 8. Game Center

O App conta conquistas por dias sem contato e por dias com o App. Elas ficam no App até você ativar “Mostrar no Game Center”. A partir daí, se você estiver com sessão iniciada no Game Center, as conquistas alcançadas são informadas ao Game Center da Apple na sua conta do Game Center e tratadas conforme a política de privacidade da Apple (https://www.apple.com/legal/privacy/). Uma conquista diz apenas que um marco foi alcançado. Amigos com quem você compartilha o Game Center podem ver que você usa o App e o que alcançou; você controla isso em Ajustes do iOS > Game Center. Se você desativar a opção ou escolher “Apagar tudo”, o App pede ao Game Center que as remova. Não recebemos a sua identidade do Game Center.

## 9. Face ID, contatos e arquivos que você envia

- **Face ID ou Touch ID.** Se você bloquear as suas anotações, o próprio iOS confere quem você é e diz ao App apenas sim ou não. O App nunca recebe dados do seu rosto ou da sua digital.
- **Contatos.** O App não tem acesso à sua agenda. Quando você escolhe para quem ligar, o iOS mostra a lista dele e dá ao App só o contato em que você toca. A ligação só é feita quando você toca.
- **Exportação.** O arquivo de texto com as suas mensagens é criado no seu aparelho e vai só para onde você o envia pelo menu de compartilhamento. Ele contém o que você escreveu, então compartilhe só com quem você confia.
- **Escrever para nós.** “Escreva para nós” abre o seu app de e-mail com uma mensagem que informa o modelo do aparelho e as versões do iOS e do App. Você vê tudo antes de enviar. Usamos o seu e-mail só para responder.

## 10. Não é terapia nem ajuda em emergência

O App é uma ferramenta para não enviar uma mensagem. Ele não é um dispositivo médico, nem uma terapia, nem um serviço de crise. Se você está em perigo ou pensa em acabar com a sua vida, ligue para o número de emergência ou encontre uma linha de ajuda em https://findahelpline.com. Esse site é mantido por outras pessoas e tem a própria política de privacidade; o App só o abre no seu navegador quando você toca.

## 11. O que o App não faz

O App não lê as suas mensagens, ligações, fotos, localização, contatos ou dados de saúde, não sabe quem é o seu ex nem consegue falar com ele, e não tem conta, login, publicidade, chat ou feed público.

## 12. Crianças

O App é feito para pessoas a partir de 13 anos. Ele não se destina a menores de 13 anos e não coleta conscientemente informações pessoais de ninguém, inclusive de menores de 13 anos (ou da idade equivalente no seu país). Tudo o que a pessoa escreve fica no aparelho dela e no próprio iCloud.

## 13. Retenção e exclusão de dados

Os dados ficam enquanto você os mantiver. Você pode apagar o texto de uma mensagem ou excluir um contato a qualquer momento, deixar os textos se apagarem sozinhos (“Bicar de vez”) e excluir tudo com “Apagar tudo” nos ajustes, o que remove as anotações deste iPhone e do seu iCloud. Apagar o App remove os dados dele do iPhone; a cópia no iCloud pode ser excluída em Ajustes do iOS > [seu nome] > iCloud > Armazenamento. Como não temos nenhuma cópia, não resta nada para excluirmos. Os sinais de uso são anônimos e não podem ser ligados a você, e o nosso servidor não guarda nenhum token de Atividade ao Vivo depois que ela termina, então também não há ali registro pessoal para procurar ou excluir.

Para que uma anotação excluída não volte do seu outro iPhone, fica no lugar dela uma marca vazia no App e no seu iCloud: um número aleatório e o momento da exclusão, nada do conteúdo.

Nem excluir as suas anotações nem apagar o App cancela uma assinatura. Você a cancela em Ajustes do iOS > [seu nome] > Assinaturas.

## 14. Seus direitos

Dependendo de onde você mora (por exemplo, com o GDPR na UE, o UK GDPR, a CCPA/CPRA na Califórnia, a APPI no Japão, a PIPA na Coreia ou a LGPD no Brasil), você pode ter o direito de acessar, corrigir, excluir ou transferir os seus dados pessoais, e de se opor ao tratamento deles ou restringi-lo. Como não temos os seus dados, você exerce esses direitos diretamente no seu aparelho e no iCloud, como descrito acima; a exportação entrega as suas mensagens em um arquivo de texto. Você também pode nos escrever com qualquer pedido ou dúvida e reclamar à autoridade de proteção de dados do seu país.

Não vendemos nem compartilhamos informações pessoais no sentido da CCPA/CPRA.

## 15. Alterações

Se esta política mudar, atualizaremos a data acima e, em caso de mudanças importantes, avisaremos você no App.

## 16. Contato

Stanislau Malchanau, Belarus
E-mail: 7tam.official@gmail.com
