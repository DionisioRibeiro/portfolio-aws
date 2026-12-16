# Lab 190 — Primeiros passos com AWS CloudFormation

*Atividade do programa AWS re/Start · dezembro de 2026*

## Objetivo

Conhecer o ciclo de vida completo de uma **stack** do CloudFormation: criar a infraestrutura a partir de um template, atualizá-la em etapas e apagar tudo de uma vez.

## Conceitos

- **Infraestrutura como código:** você descreve num arquivo (o **template**) o que quer, e a AWS cria tudo para você.
- **Stack (pilha):** o conjunto de recursos criados por um template. Eles nascem, mudam e são apagados juntos.

## O que foi feito

| Etapa | O que aconteceu |
|-------|-----------------|
| **Task 1 — Criar** | Envio do `task1.yaml` e criação da stack **Lab**: VPC (10.0.0.0/16), subnet pública (10.0.0.0/24), route table, Internet Gateway e Security Group. O CloudFormation guardou o template num bucket S3 automaticamente. |
| **Task 2 — Atualizar** | Inclusão de um bucket S3 (duas linhas). A prévia da atualização mostrou só o bucket como **Add**; o resto ficou intacto. |
| **Task 3 — Atualizar de novo** | Inclusão de um parâmetro que busca a AMI mais recente do Amazon Linux 2 e de uma instância EC2 t3.micro ligada à AMI, ao Security Group e à subnet. |
| **Task 4 — Apagar** | Exclusão da stack: todos os recursos foram removidos juntos (`DELETE_COMPLETE`). |

## Código adicionado ao template

Bucket S3 (em `Resources`):

```yaml
MyBucket:
  Type: AWS::S3::Bucket
```

Parâmetro da AMI (em `Parameters`):

```yaml
AmazonLinuxAMIID:
  Type: AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>
  Default: /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2
```

Instância EC2 (em `Resources`):

```yaml
AppInstance:
  Type: AWS::EC2::Instance
  Properties:
    ImageId: !Ref AmazonLinuxAMIID
    InstanceType: t3.micro
    SecurityGroupIds:
      - !Ref AppSecurityGroup
    SubnetId: !Ref PublicSubnet
    Tags:
      - Key: Name
        Value: App Server
```

## Seções de um template

- **Parameters:** valores de entrada (os CIDRs e a AMI), com valores padrão.
- **Resources:** o que será criado. Cada recurso tem um nome lógico (ex.: `LabVPC`), um `Type` e suas `Properties`.
- **Outputs:** informações que a stack devolve no final.

## YAML x JSON

- No JSON, a estrutura vem de chaves `{ }` e colchetes `[ ]`. No YAML, vem do **recuo**: 2 espaços por nível, nunca Tab.
- Pares `chave: valor` usam dois pontos, e uma chave pode conter outras dentro dela.
- Listas usam **tracinho** no começo da linha.
- O YAML aceita comentários com `#`; o JSON não.
- O formato YAML é genérico; o vocabulário (`Resources`, `AWS::S3::Bucket`, `!Ref`) é que é próprio do CloudFormation.

## O que aprendi

- `!Ref` é como um recurso aponta para outro recurso ou para um parâmetro.
- Numa atualização, o CloudFormation compara o template novo com o atual e mexe só no que mudou.
- Na aba **Events**, as linhas antigas ficam como histórico; o que vale é o status mais recente.
- Apagar a stack apaga todos os recursos dela, evitando sobras que geram custo.
- Comentar o template por seções deixa mais fácil de ler e manter.
