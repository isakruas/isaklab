---
title: Política de Privacidade — iSDR
summary: Como o aplicativo iSDR trata os seus dados.
---

**Aplicativo:** iSDR
**Pacote:** `com.isaklab.isdr`
**Responsável:** Isak Ruas — isakruas@gmail.com
**Última atualização:** 26 de julho de 2026

## Resumo

O iSDR é um receptor e transmissor de rádio definido por software. Ele funciona
no seu aparelho, com o seu rádio. **Não coletamos, não armazenamos e não
compartilhamos dados pessoais.** Não há contas de usuário, não há rastreamento,
não há publicidade e não há bibliotecas de análise de comportamento.

## Dados que o aplicativo processa

Tudo abaixo permanece **no seu aparelho**, salvo o único caso de envio descrito
na seção "Verificação de licença".

**Áudio do microfone.** Usado exclusivamente para modular a sua transmissão e,
quando você aciona a gravação, para gravar o áudio em arquivo local. O áudio não
é enviado a nenhum servidor nosso.

**Sinal de rádio recebido.** Processado em tempo real para demodulação, exibição
de espectro e decodificação de modos digitais. Gravações de áudio ou de IQ que
você criar ficam no armazenamento do próprio aparelho.

**Localização aproximada e precisa.** Solicitada apenas para calcular o seu
grid locator (localizador Maidenhead), usado nos modos digitais de rádio
amador, e para o registro de contatos. A localização não é transmitida a
servidores nossos. Se você não conceder a permissão, o aplicativo continua
funcionando e você pode informar o grid manualmente.

**Configurações e perfis.** Frequências, modos, cadeias de filtros, perfis de
estação e preferências ficam gravados localmente no aparelho.

**Indicativo (callsign) e dados de contato.** Se você preencher, ficam no
aparelho e são transmitidos **por rádio** quando você opera modos digitais —
que é o funcionamento normal e público do rádio amador, não um envio a
terceiros por nossa parte.

## Verificação de licença

Este é o **único** momento em que o aplicativo se comunica com um servidor
nosso. Para validar recursos licenciados, o aplicativo consulta
`https://id.qsl.br/api/isdr/license/` enviando um **identificador de hardware
derivado**, e nada além disso.

Esse identificador é gerado localmente aplicando uma função de resumo SHA-256
sobre o identificador do Android (SSAID) somado ao modelo da placa e do
dispositivo, do qual são usados apenas os 16 primeiros caracteres. **Não é
possível reverter esse valor para obter o identificador original do aparelho**,
e ele não contém nome, e-mail, telefone, localização ou qualquer dado pessoal.
Essa validação ocorre sob a base legal de cumprimento de contrato e legítimo interesse (proteção contra pirataria).

Não enviamos nesse pedido: sua localização, seu indicativo, suas frequências,
seus contatos, seus áudios ou qualquer conteúdo de operação.

## Relatórios de Erro (Crash Reports)

Os relatórios de falha do aplicativo são **opcionais e desligados por padrão**.
Se você optar por enviá-los após uma falha, eles são transmitidos diretamente
para a nossa API em `id.qsl.br`. **Não utilizamos serviços de terceiros** (como
Google Crashlytics ou Sentry). O relatório contém apenas dados técnicos
(versão do Android, modelo do aparelho e a linha de código do erro) para
fins de diagnóstico.

## Permissões e por que existem

| Permissão | Para quê |
|---|---|
| Internet | conectar rádios de rede (Hermes-Lite 2, ANAN, rtl_tcp) e verificar a licença |
| Microfone | modular a sua voz na transmissão e gravar áudio quando você pedir |
| Localização (precisa e aproximada) | calcular o grid locator dos modos digitais |
| Sobreposição de tela | manter a tecla de transmissão acessível enquanto você usa outro aplicativo |
| Bluetooth | usar fone/headset Bluetooth para operar sem olhar a tela |
| Gerenciar chamadas próprias | rotear o áudio do headset e usar o botão dele como PTT |
| Modificar configurações de áudio | silenciar o alto-falante durante a transmissão, para o microfone não captá-lo |
| Serviço em primeiro plano | manter a recepção e a decodificação ativas com a tela desligada |
| Notificações | mostrar o estado da recepção, da gravação e da transmissão |
| Manter aparelho ligado | evitar que a tela apague no meio de um contato |

## Compartilhamento com terceiros

**Nenhum.** O aplicativo não integra serviços de publicidade, de análise de uso
ou de redes sociais. Não vendemos nem cedemos dados a ninguém.

## Crianças e Menores de Idade

O aplicativo é uma ferramenta técnica de radioamadorismo e não é direcionado
a menores de idade. Não temos como objetivo e não coletamos intencionalmente
dados de crianças. Caso um menor opere a estação, a responsabilidade pelo
consentimento, supervisão e pelo envio público do indicativo via rádio é
exclusiva dos pais ou responsáveis legais, conforme o Estatuto da Criança e
do Adolescente (ECA).

## Seus direitos

Como não coletamos dados pessoais de forma contínua, não há perfis sob nossa
guarda para solicitar, corrigir ou excluir. Todos os dados gerados pelo uso ficam no seu
aparelho e são removidos ao desinstalar o aplicativo. Gravações que você tenha
exportado para o armazenamento compartilhado permanecem lá até que você as
apague.

## Responsabilidade sobre a Transmissão

O aplicativo controla o hardware de rádio do usuário. A transmissão de
radiofrequência exige licença válida perante a autoridade reguladora local
(no Brasil, a Anatel). A operação dentro ou fora das faixas permitidas é
de **culpa exclusiva do usuário**. O iSDR atua como software passivo e
exime-se de qualquer responsabilidade civil, perdas, danos, sanções ou
interferências causadas pelo uso irregular da estação.

## Alterações nesta política

Mudanças serão publicadas nesta mesma página, com a data de atualização
revisada. Alterações relevantes serão comunicadas nas notas da versão.

## Contato e Foro

Dúvidas e requisições ao Encarregado de Dados (DPO): **isakruas@gmail.com**

Para dirimir quaisquer controvérsias, fica eleito o foro da Comarca do
domicílio do desenvolvedor no Brasil (ou, caso aplicável pelo Código de
Defesa do Consumidor, o foro do domicílio do usuário), renunciando-se
a qualquer outro por mais privilegiado que seja.
