Currently is only in Portuguese, sorry!

# Configurando o ambiente

A seguir, encontra-se um tutorial de como instalar todas as depedências e configurações necessárias para o desenvolvimento local e o acesso remoto do projeto, assume-se que o SO utilizado é um Linux Ubuntu. 

## Banco de dados

Antes de tudo 

### Dbeaver

## Backend

Para o backend usamos o [Poetry](https://python-poetry.org/docs/) como gerenciador de dependências, para isso precisamos primerio instalar o [pipx](https://github.com/pypa/pipx):

```bash
sudo apt update
sudo apt install pipx
pipx ensurepath
sudo pipx ensurepath --global # optional to allow pipx actions with --global argument
```

Instale o poetry:

```bash
pipx install poetry
```

Instale o poetry shell (para ativar rapidamente os venvs):

```bash
poetry self add poetry-plugin-shell
```

Ative essa configuração para ele criar o venv no diretório do projeto, caso contrário ele cria em {cache-dir}/virtualenvs ou usa {diretorio-projeto}/.venv se esse existir:

```bash
poetry config virtualenvs.in-project true
```
Ative o venv:

```bash
poetry shell
```

Instale as dependências:

```bash
poetry install
```

Tenha certeza de que os .envs estão corretamente configurados e presentes na pasta principal do projeto, o principal para rodar localmente é alterar as configurações do banco de dados (veja a etapa do Banco de Dados primeiro). Para iniciar o backend faça:

```bash
python wsgi.py
```

## Frontend

Para o frontend usamos [Yarn 4 (Berry)](https://yarnpkg.com/) como gerenciador de pacotes — não use `npm` nem `pnpm`. Instale as dependências:

```bash
yarn install
```

Copie o `env.example` para `.env`/`.env.development` e preencha as variáveis (`VITE_APP_NAME`, `VITE_USPOLIS_API_ENDPOINT` apontando para o backend local, `VITE_REDIRECT_URI`, `VITE_GOOGLE_AUTH_CLIENT_ID`, `VITE_ENVIROMENT=development`). Defina `VITE_OVERRIDE_AUTH=true` se quiser pular a autenticação real durante o desenvolvimento local.

Para iniciar o frontend em modo de desenvolvimento (Vite, porta 3000, HTTPS local via os certificados em `certs/`):

```bash
yarn dev
```

Outros comandos úteis:

```bash
yarn build     # build de produção -> ./build
yarn lint      # eslint em src/
yarn format    # prettier --write em src/
yarn docs      # site de documentação (Vitepress) em modo dev, porta 3001
```

Veja [Frontend](Frontend) para a arquitetura do código e convenções do projeto.