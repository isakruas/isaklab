---
title: Política de Privacidade — iSDR Drivers
summary: Como o aplicativo iSDR Drivers trata os seus dados.
---

**Aplicativo:** iSDR Drivers
**Pacote:** `com.isaklab.isdrdrivers`
**Responsável:** Isak Ruas — isakruas@gmail.com
**Última atualização:** 26 de julho de 2026

## Resumo

O iSDR Drivers é um **componente de suporte** do aplicativo iSDR: ele conversa
com o hardware de rádio (por USB ou pela rede local) e entrega os dados ao
iSDR. Não tem uso próprio além disso — a única tela que possui serve para
diagnóstico.

**Não coletamos, não armazenamos e não compartilhamos dados pessoais.** Não há
contas, rastreamento, publicidade ou bibliotecas de análise.

## Por que é um aplicativo separado

Os drivers de hardware são distribuídos sob a licença **GPL**, que exige que o
código correspondente seja disponibilizado. Mantê-los em um aplicativo próprio
preserva essa obrigação sem impô-la ao aplicativo principal. É uma decisão de
licenciamento, não de coleta de dados.

## Dados que o aplicativo processa

**Amostras de rádio (IQ) e espectro.** Lidas do hardware e entregues ao
aplicativo iSDR **no próprio aparelho**, por conexão local (socket de loopback
e memória compartilhada). Nada trafega para fora do aparelho.

**Endereços de rede local.** Para localizar e conectar rádios na sua rede
(Hermes-Lite 2, ANAN, rtl_tcp), o aplicativo envia pacotes de descoberta na rede
local e se conecta ao endereço do rádio. Esses endereços são usados apenas para
a conexão e não são enviados a nenhum servidor.

**Nenhum dado é enviado para servidores nossos.** Este aplicativo não possui
verificação de licença nem qualquer outra comunicação com a internet além do
tráfego com o seu próprio rádio na rede local.

## Permissões e por que existem

| Permissão | Para quê |
|---|---|
| Internet | falar com rádios de rede na sua rede local |
| Alterar estado da rede | manter a rota correta até o rádio quando há mais de uma interface |
| Serviço em primeiro plano | manter o fluxo de dados do rádio ativo com a tela desligada |
| Serviço de dispositivo conectado | categoria exigida pelo Android para serviços que falam com hardware |
| Ignorar otimização de bateria | impedir que o sistema interrompa a recepção em uso prolongado |
| Notificações | mostrar que o serviço de rádio está ativo |

O acesso a dispositivos USB é concedido por você, por aparelho, na caixa de
diálogo do próprio Android.

## Compartilhamento com terceiros

**Nenhum.**

## Crianças e Menores de Idade

O aplicativo é um componente técnico de radioamadorismo e não é direcionado
a menores de idade. Não temos como objetivo e não coletamos intencionalmente
dados de crianças. Caso um menor utilize, a responsabilidade pelo
consentimento e supervisão é exclusiva dos pais ou responsáveis legais,
conforme o Estatuto da Criança e do Adolescente (ECA).

## Seus direitos

Não há dados pessoais sob nossa guarda. As preferências do aplicativo ficam no
aparelho e somem ao desinstalar.

## Responsabilidade sobre o Hardware

Este aplicativo interage com hardwares de rádio de terceiros. A operação
desses equipamentos (recepção ou transmissão) dentro ou fora das normas é de
**culpa exclusiva do usuário**. O aplicativo atua como software passivo e o
desenvolvedor exime-se de qualquer responsabilidade civil, perdas, danos,
sanções regulatórias ou interferências causadas pelo uso dos equipamentos.

## Alterações nesta política

Mudanças serão publicadas nesta mesma página, com a data revisada.

## Contato e Foro

Dúvidas e requisições ao Encarregado de Dados (DPO): **isakruas@gmail.com**

Para dirimir quaisquer controvérsias, fica eleito o foro da Comarca do
domicílio do desenvolvedor no Brasil (ou, caso aplicável pelo Código de
Defesa do Consumidor, o foro do domicílio do usuário), renunciando-se
a qualquer outro por mais privilegiado que seja.
