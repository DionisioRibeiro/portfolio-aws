# Lab 192 — Infraestrutura como código com AWS CloudFormation

*Atividade do programa AWS re/Start · dezembro de 2026*

## Objetivo

Criar uma pequena rede na AWS e uma máquina virtual usando **um único arquivo de template** do CloudFormation, em vez de clicar no console recurso por recurso.

## O que o template cria

```
VPC 10.0.0.0/16  (Lab192-VPC)
 ├── Internet Gateway  (Lab192-IGW), ligado à VPC
 └── Subnet privada 10.0.1.0/24  (Lab192-PrivateSubnet)
      └── EC2 t3.micro, Amazon Linux 2023  (Lab192-EC2)
           └── Security Group: entrada SSH porta 22  (Lab192-SG-SSH)
```

| Recurso | Tipo | Para que serve |
|---------|------|----------------|
| `LabVPC` | `AWS::EC2::VPC` | Rede isolada com cerca de 65 mil IPs, com DNS ativado |
| `LabInternetGateway` | `AWS::EC2::InternetGateway` | A "porta" da VPC para a internet |
| `LabGatewayAttachment` | `AWS::EC2::VPCGatewayAttachment` | Liga o gateway à VPC |
| `LabPrivateSubnet` | `AWS::EC2::Subnet` | Subnet privada na primeira zona de disponibilidade da região, sem IP público |
| `LabSecurityGroup` | `AWS::EC2::SecurityGroup` | Firewall da instância, libera SSH (porta 22) |
| `LabEC2Instance` | `AWS::EC2::Instance` | Máquina t3.micro com Amazon Linux 2023 |

## Destaques técnicos

- **AMI sempre atual:** o parâmetro `LatestAmiId` busca no SSM Parameter Store a imagem mais recente do Amazon Linux 2023, então o template funciona em qualquer região sem ID fixo.
- **Referências entre recursos:** `!Ref` liga os recursos entre si (subnet na VPC, instância na subnet, etc.).
- **Zona automática:** `!Select [0, !GetAZs '']` escolhe a primeira zona de disponibilidade da região.
- **Subnet privada:** `MapPublicIpOnLaunch: false` e nenhuma rota para o Internet Gateway.

## Como executar

1. No console da AWS, abra **CloudFormation → Create stack → With new resources**.
2. Envie o arquivo [`lab192.yaml`](lab192.yaml).
3. Dê um nome à stack (ex.: `lab192`) e avance até **Submit**.
4. Aguarde o status `CREATE_COMPLETE` e confira os recursos na aba **Resources**.
5. Para apagar tudo de uma vez: **Delete stack**.

Pela linha de comando:

```bash
aws cloudformation deploy --template-file lab192.yaml --stack-name lab192
```

## O que aprendi

- Montar uma infraestrutura inteira de forma repetível e versionável com um arquivo YAML.
- Como VPC, subnet, Internet Gateway e Security Group se encaixam.
- A diferença entre subnet pública e privada.

> **Observação:** a regra SSH aberta para `0.0.0.0/0` foi pedida pelo lab. Em produção, o ideal é restringir ao IP de quem administra ou usar o AWS Systems Manager Session Manager.
