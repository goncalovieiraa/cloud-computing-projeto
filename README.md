# Projeto Cloud Computing - Parte 1

## Identificação

- Aluno: Gonçalo Vieira
- Número: 22505855
- Curso: Desenvolvimento Web e Dispositivos Móveis
- Ano letivo: 2026/2027
- Versão: v1.0

## Infraestrutura

- Fornecedor: Microsoft Azure
- Região: Spain Central
- Máquina virtual: proj-goncalo
- Sistema operativo: Ubuntu Server 24.04 LTS
- Tamanho: Standard B2ats_v2
- IP público: 158.158.112.55

## Arquitetura

Browser → DNS → Firewall Azure → UFW → Nginx (HTTPS) → Contentor Docker.

## Segurança

- Autenticação SSH exclusivamente por chave.
- Acesso root por SSH desativado.
- Firewall NSG e UFW.
- Fail2ban.
- Contentor publicado em 127.0.0.1:8080.
- Certificado Let's Encrypt.
- Redirecionamento HTTP para HTTPS.

## Executar a aplicação

`docker compose up -d --build`

## Verificar o contentor

`docker compose ps`

## Acesso à aplicação

https://proj-goncalo.duckdns.org

Foi utilizado um subdomínio gratuito DuckDNS como alternativa ao domínio .me, cuja aceitação deve ser confirmada com o docente.
