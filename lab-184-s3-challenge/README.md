# Lab 184 — Challenge Lab: Amazon S3

*Atividade do programa AWS re/Start · dezembro de 2026*

## Objetivo

Configurar a AWS CLI, criar um bucket S3 e tornar **um único objeto** público, mostrando na prática que no S3 tudo nasce privado.

## O que foi feito

1. Acessei o CLI Host pelo EC2 Instance Connect e configurei a AWS CLI com `aws configure` (região us-west-2, saída json).
2. Testei com `aws s3 ls`: sem erro e sem buckets, ou seja, credenciais OK.
3. Criei um bucket pelo console com **ACLs enabled** e **Block all public access** desmarcado.
4. Fiz upload de um arquivo e abri a URL do objeto: **Access Denied**.
5. No objeto, usei **Actions → Make public using ACL**.
6. Atualizei a URL: o arquivo foi baixado. Acesso público funcionando.
7. Listei o bucket pela CLI.

```bash
aws s3 ls s3://<nome-do-bucket>
```

## As duas camadas para tornar um objeto público

| | Camada 1: o bucket | Camada 2: o objeto |
|---|---|---|
| **Onde** | Configurações do bucket | No próprio arquivo |
| **O que fiz** | ACLs enabled e Block Public Access desligado | ACL de leitura pública só nesse arquivo |
| **Efeito** | Nada fica público ainda, só tira a trava | O arquivo fica acessível pela URL |
| **Resultado** | Access Denied | Download liberado |
| **Analogia** | Tirar o cadeado geral do prédio | Abrir a porta de um apartamento só |

## Por que abrir só o objeto

- **Princípio do menor privilégio:** liberar só o necessário.
- Com o bucket inteiro público, qualquer arquivo que caísse lá depois ficaria exposto. Muitos vazamentos de dados famosos aconteceram assim.
- Hoje a AWS recomenda evitar ACLs e preferir bucket policies; o lab usou ACL para mostrar o controle por objeto.

## O que aprendi

- No S3, o padrão é privado e o Block Public Access vem ligado.
- Tirar a trava do bucket não torna nada público: é preciso dar a permissão de propósito.
- Chaves de acesso servem para a CLI; numa instância EC2, o recomendado é usar uma IAM role.
