# Atividade Prática: HTTPS com OpenSSL e Nginx

Aponti Academy | Trilha de DevOps

**Aluno(a):** _preencha seu nome_

## Objetivo

Servidor web Nginx com HTTPS usando certificado autoassinado gerado com OpenSSL, no Windows com PowerShell e Docker Desktop. O OpenSSL roda em container temporário e o Nginx via Docker Compose.

## Requisitos

Windows 10 ou 11, Docker Desktop em execução, PowerShell e navegador atualizado.

```powershell
docker --version
docker compose version
docker run --rm hello-world
```

## Estrutura

```
https-lab/
├── docker-compose.yml
├── Dockerfile
├── .gitignore
├── README.md
├── nginx/default.conf
├── certs/          (server.crt e server.key, gerados no passo 2)
├── html/index.html
└── evidencias/
```

## Como executar (PowerShell, na raiz do projeto)

1. Criar a pasta de certificados:

```powershell
New-Item -ItemType Directory -Force -Path .\certs
```

2. Gerar a chave e o certificado (uma única linha):

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs" alpine:3.22 sh -c 'apk add --no-cache openssl && openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /certs/server.key -out /certs/server.crt -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"'
```

3. Subir o servidor:

```powershell
docker compose up -d --build
docker compose ps
docker compose logs nginx
```

4. Testar:

```powershell
curl.exe -I http://localhost:8080
curl.exe -k https://localhost:4433
```

5. Inspecionar o certificado:

```powershell
docker run --rm --mount "type=bind,source=$((Get-Location).Path)\certs,target=/certs,readonly" alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl x509 -in /certs/server.crt -noout -subject -issuer -dates -ext subjectAltName'
```

6. Ver a negociação TLS (Ctrl+C para sair):

```powershell
docker run --rm alpine:3.22 sh -c 'apk add --no-cache openssl >/dev/null && openssl s_client -connect host.docker.internal:4433 -servername localhost'
```

7. Encerrar:

```powershell
docker compose down
```

## Respostas

**1. Qual é a diferença entre HTTP e HTTPS?**
O HTTP transmite os dados sem criptografia (porta padrão 80). O HTTPS é o HTTP protegido por TLS (porta padrão 443), com criptografia, integridade e autenticação do servidor por certificado.

**2. Qual é a função da chave privada e do certificado?**
O certificado é público: identifica o servidor e contém a chave pública. A chave privada fica só no servidor e prova, durante a conexão TLS, que ele é o dono daquele certificado.

**3. O que significa um certificado ser autoassinado?**
Que ele foi assinado com a própria chave privada, e não por uma Autoridade Certificadora. Por isso o emissor (issuer) e o titular (subject) são iguais.

**4. Por que o navegador mostra um alerta, mesmo com HTTPS?**
Porque o certificado não foi emitido por uma CA em que o sistema ou o navegador confia. A conexão é criptografada, mas a identidade do servidor não é reconhecida.

**5. Qual é a diferença entre criptografar e validar a identidade?**
Criptografar impede que terceiros leiam os dados no caminho. Validar a identidade confirma que você está falando com o servidor certo, e não com um impostor.

**6. Qual é o papel de uma CA?**
Verificar quem controla o domínio e assinar o certificado. Navegadores confiam nas CAs raiz e, por meio da cadeia de assinaturas, nos certificados que elas emitem.

**7. Por que não publicar a chave privada?**
Quem a tiver pode se passar pelo servidor. Se ela vazar, é preciso gerar uma nova chave e um novo certificado.

## Segurança e cuidados

- `server.key` não é publicado nem entregue.
- Certificado autoassinado não substitui um certificado confiável em serviço público.
- O aviso do navegador não significa que o HTTPS falhou.
- `curl -k` desativa a validação e serve só para este laboratório.
- Este certificado vale apenas para `localhost` e `127.0.0.1`.

## Solução de problemas

| Sintoma | O que fazer |
|---|---|
| `docker` não reconhecido | Abrir o Docker Desktop e reiniciar o PowerShell |
| Nginx reiniciando | Ver `docker compose logs nginx` e conferir os arquivos em `certs` |
| Porta em uso | Fechar o programa ou mudar a porta esquerda no Compose (se mudar a 4433, ajustar também o `return 301`) |

## Evidências

### 1. Aplicação em https://localhost:4433
![HTTPS](evidencias/01-https.png)

### 2. Redirecionamento HTTP para HTTPS
![Redirecionamento](evidencias/02-redirecionamento.png)

### 3. Inspeção do certificado
![Certificado](evidencias/03-certificado.png)