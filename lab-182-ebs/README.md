# Lab 182 — Trabalhando com Amazon EBS

*Atividade do programa AWS re/Start · dezembro de 2026*

## Objetivo

Criar um disco extra (volume EBS) para uma instância EC2, usá-lo no Linux, fazer um backup com snapshot e provar que o backup funciona restaurando os dados num volume novo.

## O que foi feito

1. Criei o volume **My Volume** (1 GiB, gp2, zona us-west-2a).
2. Anexei o volume à instância como `/dev/sdb`.
3. Formatei com ext3, montei em `/mnt/data-store` e registrei no `/etc/fstab` para montar sozinho ao reiniciar.
4. Gravei um arquivo de teste, `file.txt`.
5. Tirei o snapshot **My Snapshot** e depois apaguei o `file.txt`.
6. Criei o **Restored Volume** a partir do snapshot, anexei como `/dev/sdc` e montei em `/mnt/data-store2` (sem formatar). O `file.txt` voltou: o backup funcionou.

## Comandos Linux usados

| Comando | O que faz |
|---------|-----------|
| `df -h` | Mostra os discos montados e o espaço livre |
| `sudo mkfs -t ext3 /dev/sdb` | Formata o disco (nunca num disco restaurado: apaga tudo) |
| `sudo mkdir /mnt/data-store` | Cria a pasta onde o disco vai aparecer |
| `sudo mount /dev/sdb /mnt/data-store` | Liga o disco à pasta |
| `/etc/fstab` | Lista de discos que o Linux monta sozinho ao ligar |
| `cat`, `ls`, `rm` | Mostrar, listar e apagar arquivos |

## Conceitos

- **EBS** é o disco virtual da EC2. O disco do sistema da instância já é um EBS; um novo serve como disco extra.
- **EBS x Instance Store:** o EBS mantém os dados quando a instância para; o instance store perde tudo.
- **Zona de disponibilidade:** o volume só pode ser anexado a instâncias da mesma zona.
- **Snapshot:** backup guardado no S3, incremental (depois do primeiro, copia só o que mudou) e que pode ser copiado para outra região.
- **Restaurar um snapshot** cria um volume novo, e dá para mudar tipo, tamanho (só para maior) e zona. É assim que se "muda um disco de zona".

## O que aprendi

- Na AWS, um disco precisa ser criado, anexado, formatado e montado, como num servidor físico.
- Snapshot é a forma de fazer backup e de levar um disco para outra zona ou região.
- Sem a linha no `/etc/fstab`, o disco fica desmontado depois de reiniciar.
