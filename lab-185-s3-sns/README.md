# Lab 185 — Amazon S3 com permissões IAM e notificações SNS

*Atividade do programa AWS re/Start · dezembro de 2026*

## Cenário

Um café contratou uma empresa de mídia para fotografar os produtos. O fotógrafo (usuário IAM `mediacouser`, do grupo `mediaco`) pode subir, trocar e apagar fotos no bucket, e só isso. Sempre que o conteúdo muda, o administrador recebe um **e-mail** pelo **Amazon SNS**.

```
mediacouser ──► bucket S3 (prefixo images/) ──► tópico SNS ──► e-mail do administrador
```

## O que foi feito

1. Criei o bucket e enviei as fotos iniciais pela CLI.
2. Analisei a política do grupo `mediaco`, que libera ações só no prefixo `images/`.
3. Testei como `mediacouser`, numa janela anônima: ver, enviar e apagar fotos funcionou; mexer nas permissões do bucket foi negado.
4. Criei o tópico SNS `s3NotificationTopic`, ajustei a access policy para aceitar só o meu bucket e inscrevi meu e-mail.
5. Liguei a notificação no bucket com um arquivo JSON e o `s3api`.
6. Cada upload e exclusão em `images/` passou a gerar um e-mail.

```bash
aws s3 mb s3://<nome-do-bucket> --region us-west-2
aws s3 sync ~/initial-images/ s3://<nome-do-bucket>/images
aws s3api put-bucket-notification-configuration \
  --bucket <nome-do-bucket> \
  --notification-configuration file://s3EventNotification.json
```

## A política do grupo

| Regra (Sid) | O que permite | Onde |
|---|---|---|
| AllowGroupToSeeBucketListInTheConsole | Ver a lista de buckets | Todos os buckets |
| AllowRootLevelListingOfTheBucket | Ver o conteúdo, sem ler nem gravar | Buckets que começam com `cafe-` |
| AllowUserSpecificActionsOnlyInTheSpecificPrefix | Gravar, ler e apagar objetos | Só `cafe-*/images/*` |

A política não tem nenhum `Deny` e mesmo assim bloqueia o resto: o que não é explicitamente permitido é negado (**negação implícita**).

## Dois tipos de política

| | Baseada em identidade | Baseada em recurso |
|---|---|---|
| **Fica colada em** | Usuário, grupo ou role | Recurso (tópico SNS, bucket S3…) |
| **Tem Principal?** | Não | Sim: diz quem pode usar o recurso |
| **Neste lab** | Política do grupo `mediaco` | Access policy do tópico SNS |

## O que aprendi

- Dar permissões ao grupo, não usuário por usuário, e só o mínimo necessário.
- Testar também o que **não** deve funcionar confirma que a segurança está fechada.
- "Avisar quando um arquivo chega no S3" = S3 Event Notification + SNS.
- A condição `aws:SourceArn` impede que outros buckets publiquem no meu tópico.
