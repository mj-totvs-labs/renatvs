# Hermes Agent com Ollama e Laya

Este projeto executa o Hermes Agent em Docker, com um painel web local e uma ferramenta de classificação multilíngue. O provedor de chat gera as respostas do Hermes. Quando uma tarefa exige escolher entre opções, o agente pode consultar o modelo `laya:322m-multilingual-bf16`, executado pelo Ollama na rede interna do Docker.

## Início rápido

Com o GNU Make instalado, execute `make` ou `make help` na raiz do repositório para listar os comandos. Use `make start` para iniciar os serviços e `make status` para consultar o estado dos contêineres.

Com os arquivos de credenciais e as permissões já configurados, execute na raiz do repositório:

```sh
./start.sh
```

O script compila a imagem do Hermes e aguarda os serviços ficarem saudáveis. Na primeira execução, o serviço `laya-init` baixa o modelo de aproximadamente 658 MB. Abra o [painel do Hermes](http://127.0.0.1:9119) e entre com o usuário e a senha definidos no arquivo `.env` da raiz.

## Preparar uma instalação nova

Os comandos abaixo pressupõem Linux com Docker, o plugin Docker Compose, OpenSSL e `setfacl`. O primeiro início requer acesso à internet para baixar as imagens e o modelo.

**1. Crie as credenciais locais.** O bloco cria os diretórios de trabalho, gera uma senha e uma chave de assinatura para o painel e preserva as credenciais de instalações existentes.

```sh
mkdir -p workspace config/custom_skills
(
  set -eu
  umask 077
  if [ ! -e .env ]; then
    senha=$(openssl rand -hex 24)
    segredo=$(openssl rand -hex 32)
    printf 'DASHBOARD_USER=admin\nDASHBOARD_PASS=%s\nDASHBOARD_SECRET=%s\n' \
      "$senha" "$segredo" > .env
  fi
  touch config/.env
)
```

**2. Configure o chat.** Edite `config/.env` e informe a chave do provedor escolhido, por exemplo, `OPENROUTER_API_KEY` para o OpenRouter. Nesse arquivo também ficam as credenciais dos canais de mensagens que você habilitar. O Compose monta o arquivo em `/opt/data/.env` para leitura pelo Hermes.

**3. Conceda acesso ao usuário do contêiner.** Em um host Linux com Docker sem remapeamento de usuários, a UID `10001` precisa ler as credenciais do agente e escrever em `workspace/`.

```sh
chmod 600 .env config/.env
setfacl -m u:10001:r-- config/.env
setfacl -m u:10001:rwx workspace
docker compose config --quiet
./start.sh
```

## Verificar a instalação

```sh
docker compose ps -a
docker compose exec hermes-agent hermes mcp test laya
```

O estado esperado é `healthy` para `hermes-agent` e `ollama`, e `Exited (0)` para `laya-init`, que termina assim que o modelo fica disponível. O teste MCP deve listar a ferramenta `classify`. Para testar a classificação pelo chat, envie:

> Use o Laya para classificar “Fui cobrado duas vezes pela mesma compra”. Escolha entre financeiro (cobranças e reembolsos), suporte técnico (falhas no aplicativo) e outros. Informe a opção escolhida e sua probabilidade.

## Parar, reiniciar e remover

| Comando | Efeito |
| --- | --- |
| `./stop.sh` | Para os contêineres e preserva as sessões e os modelos. |
| `./start.sh` | Inicia os serviços e reutiliza os dados e o modelo já baixado. |
| `./destroy.sh` | Solicita a confirmação `destroy` e remove os contêineres, a rede e os volumes do projeto. **Apaga as sessões do Hermes e os modelos do Ollama.** |

Os arquivos em `workspace/`, os dois arquivos `.env` e as configurações em `config/` ficam no host e sobrevivem à remoção dos volumes. Para ajustar o painel ou a integração MCP, edite a [configuração do Hermes](config/config.yaml). Para investigar falhas de inicialização, consulte `docker compose logs --tail=50 hermes-agent ollama laya-init`.
