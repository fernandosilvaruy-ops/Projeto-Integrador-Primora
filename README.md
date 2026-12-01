# Trabalho-de-Conclus-o-de-Curso

Projeto Integrador (Bolsa Futuro Digital) · Desafio Técnico 1 · **ETL, limpeza e enriquecimento de dados** da base de clientes da *Distribuidora Vetor* (empresa fictícia).

O projeto recebe um CSV de clientes com dados sujos (bairros escritos de vários jeitos, CNPJ, telefone e data em formatos diferentes, CEPs ausentes ou inválidos), limpa os dados, enriquece o bairro e o CEP pela consulta ao ViaCEP (com cache local), guarda **os dados brutos, os tratados e o registro de cada alteração** no PostgreSQL e mostra tudo em páginas web feitas em Django.

> Documentação completa: [Documentação técnica](DOCUMENTACAO_TECNICA.md) · [Regras de negócio](REGRAS_DE_NEGOCIO.md) · [Estrutura dos documentos](ESTRUTURA_DOCUMENTOS.md)

*Última atualização: 01/12/2026.*

---

## 1. Status do projeto

| Funcionalidade | Situação |
|---|---|
| Diagnóstico dos dados (CNPJ, telefone, data, bairros) | Pronto |
| Funções de limpeza (CNPJ, telefone, data, bairro, CEP) | Pronto |
| Conexão Python ↔ PostgreSQL (SQLAlchemy + `.env`) | Pronto |
| Serviço de consulta de CEP com cache local (ViaCEP) | Pronto |
| Modelos Django: dados brutos, dados tratados e auditoria | Pronto |
| Páginas web: dados brutos, dados tratados, auditoria e JSON dos tratados | Pronto |
| Upload de CSV pela página web | Pronto |
| Botão "tratar pendentes" na web (consulta o banco antes do ViaCEP) | Pronto (veja a seção 5.2) |
| Exclusão de um cliente tratado pela web | Pronto |
| Auditoria das alterações | Parcial (a web audita todos os campos alterados; a carga por script audita só o bairro) |
| Regra de prioridade: bairro digitado × bairro da API | Implementada e testada (ainda não ligada aos dois fluxos de tratamento) |
| Testes automatizados | Parcial (regra de prioridade, enriquecimento com mock e modelos; faltam os da limpeza e os da consulta HTTP) |
| Carga no PostgreSQL pelo script (`loader.py`) | Parcial (veja a seção 5.1) |
| Pipeline unificado (`main.py`) | Em desenvolvimento (o arquivo ainda não existe) |
| Pesquisa e atualização (refresh) nas páginas | Em desenvolvimento (não existem nas telas atuais) |
| Teste de escalabilidade (5.000 a 50.000 clientes) | Planejado |

Este README descreve o que **existe hoje**. Os itens "em desenvolvimento" serão atualizados quando forem concluídos.

---

## 2. Requisitos

- **Python 3.12 ou superior** (exigência do Django 6.x; confira com `python --version`)
- **PostgreSQL** instalado localmente, na porta padrão `5432`
- **Git**
- Internet (somente para consultar CEPs novos no ViaCEP; CEPs já guardados no cache não precisam de internet). As telas também carregam o Bootstrap e as fontes por CDN.

As bibliotecas estão no `requirements.txt` **da raiz do projeto** (Django, SQLAlchemy, psycopg2, pandas, python-dotenv, requests, pytest e pytest-django, entre outras).

> Existe outro `requirements.txt` dentro da pasta `web/` com apenas 5 bibliotecas (Django, asgiref, pillow, sqlparse, tzdata). **Ele não serve para rodar o ETL.** Instale sempre o da raiz.

---

## 3. Instalação

### 3.1 Baixar o projeto

```bash
git clone https://github.com/fernandosilvaruy-ops/Projeto-Integrador-Primora.git
cd Projeto-Integrador-Primora
```

### 3.2 Criar e ativar o ambiente virtual

Windows (PowerShell):

```powershell
python -m venv venv
venv\Scripts\activate
```

Linux ou macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3.3 Instalar as bibliotecas

```bash
pip install -r requirements.txt
```

### 3.4 Configurar as variáveis de ambiente (`.env`)

As senhas **não** ficam no código. Cada pessoa cria o seu próprio `.env` na **raiz do projeto**, a partir do modelo:

```bash
copy .env.example .env        # Windows
cp .env.example .env          # Linux ou macOS
```

| Variável | O que é | Exemplo |
|---|---|---|
| `DB_NAME` | Nome do banco | `distribuidora_vetor` |
| `DB_USER` | Usuário do PostgreSQL | `postgres` |
| `DB_PASSWORD` | Senha do PostgreSQL (definida na instalação) | *(a sua)* |
| `DB_HOST` | Endereço do banco | `localhost` |
| `DB_PORT` | Porta | `5432` |
| `DJANGO_SECRET_KEY` | Chave secreta do Django | *(gere uma, veja abaixo)* |

Para gerar a `DJANGO_SECRET_KEY`:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

> Se a `DJANGO_SECRET_KEY` ficar vazia, o Django usa uma chave de desenvolvimento embutida no código. Isso funciona para testar localmente, mas **não deve ser usado fora do seu computador**.
>
> O `.env` está no `.gitignore`: **nunca** suba esse arquivo para o GitHub.

---

## 4. Banco de dados

### 4.1 Criar o banco

No PostgreSQL (pgAdmin ou `psql`), crie o banco com o mesmo nome de `DB_NAME`:

```sql
CREATE DATABASE distribuidora_vetor;
```

### 4.2 Criar as tabelas do Django

```bash
cd web
python manage.py migrate
```

Isso cria três tabelas do projeto, além das internas do Django:

| Tabela | Guarda |
|---|---|
| `cliente_clientebruto` | Os clientes **como chegaram** no CSV original |
| `cliente_clientetratado` | Os clientes **depois da limpeza** |
| `cliente_auditoriaalteracao` | O registro de **cada alteração**: campo, valor original, valor tratado, critério e data |

### 4.3 Testar a conexão (SQLAlchemy)

Na raiz do projeto:

```bash
python src/database/connection.py
```

O script mostra a versão do PostgreSQL e faz um teste de escrita e leitura numa tabela temporária.

> **Atenção:** o passo que conta clientes ainda consulta a tabela antiga `cliente_cliente`, que não existe mais. Esse passo mostra uma mensagem de erro, **mas a conexão em si está funcionando** se a versão do PostgreSQL aparecer.

### 4.4 O `init.sql` e o `importar_clientes`

- O arquivo `Database/init.sql` define as tabelas `clientes_tratados` e `auditoria_etl`, que **não são usadas** pelo Django atual. Ele também usa `##` como comentário, e o PostgreSQL provavelmente rejeita isso. Não é necessário para rodar o projeto.
- O comando `python manage.py importar_clientes` é **legado**: depende do modelo `Cliente`, que foi substituído pelos modelos novos, e por isso não funciona mais. Use um dos fluxos da seção 5.

---

## 5. Executar o fluxo de dados

Existem **dois caminhos** para levar os dados até o banco. Eles ainda não foram unificados (o `main.py` é a etapa que vai juntá-los):

| | Caminho 1: scripts | Caminho 2: interface web |
|---|---|---|
| Como começa | `padronizar_Clientes.py` gera o CSV tratado | Upload do CSV bruto na página principal |
| Limpeza | Funções completas: CNPJ, telefone, data, CEP e bairro | Ajustes mais simples (veja a seção 5.2) |
| Carga | `loader.py` (apaga e recarrega tudo) | Botão "tratar pendentes" (só processa clientes novos) |
| Auditoria | Só o campo bairro | Todos os campos que mudaram |

### 5.1 Caminho 1: scripts

**a) Gerar o CSV tratado.** Na **raiz do projeto** (onde está `clientes_distribuidora_vetor.csv`):

```bash
python src/etl/padronizar_Clientes.py
```

Para usar outro arquivo, passe o nome como argumento: `python src/etl/padronizar_Clientes.py meu_arquivo.csv`.

O que ele faz:

- limpa o CNPJ (fica só com os 14 números), o telefone (`(DD) 9XXXX-XXXX`), a data de cadastro (`AAAA-MM-DD`) e o CEP (`XXXXX-XXX`), e padroniza o bairro;
- se o bairro vier **vazio**, tenta descobrir o bairro pelo CEP, consultando o ViaCEP (com cache);
- grava `clientes_tratados.csv` na pasta atual e imprime um resumo (CNPJs com 14 dígitos, telefones, datas e CEPs não reconhecidos, e a contagem de bairros).

> A coluna `cnpj_valido` confere **só a estrutura** (14 dígitos e não repetidos). Os dígitos verificadores não são calculados, porque os CNPJs da base são fictícios.

**b) Carregar no banco, com auditoria.** Também na raiz, com o `.env` preenchido e as migrations aplicadas:

```bash
python src/database/loader.py
```

O que ele faz, nesta ordem:

1. procura os CSVs na raiz (o bruto e o tratado);
2. **apaga** os registros antigos das três tabelas;
3. carrega os clientes brutos em `cliente_clientebruto`;
4. carrega os clientes tratados em `cliente_clientetratado`;
5. compara o bairro original com o tratado e grava uma linha em `cliente_auditoriaalteracao` para cada diferença.

> **Atenção 1:** o comando `python manage.py rodar_etl` **ainda não carrega nada**. Ele chama uma função que só imprime "ETL rodando..." e depois mostra "sucesso". Use o script acima.
>
> **Atenção 2:** o `loader.py` escolhe os arquivos pelo **início do nome** (`clientes_bruto`, `clientes_distribuidora` ou `clientes` para o bruto; `clientes_tratados` ou `clientes_padronizado` para o tratado) e usa o primeiro que encontrar na pasta. Como o prefixo `clientes` serve para qualquer arquivo da raiz, o bruto escolhido pode não ser o que você espera. Deixe na raiz somente os CSVs que quer carregar.
>
> **Atenção 3:** a coluna `cep` não é gravada pelo `loader.py` (nem no bruto, nem no tratado).

### 5.2 Caminho 2: interface web

Com o servidor ligado (seção 5.3), na página principal (`/clientes/`):

1. **Enviar e Processar:** escolha um arquivo `.csv` (separador `;` ou `,`, detectado sozinho). O sistema grava os registros em `cliente_clientebruto` e também salva uma cópia como `clientes_brutos.csv` na raiz. O envio **sincroniza** a tabela com o arquivo: clientes que não estão no CSV enviado são **removidos** dos dados brutos. O CSV precisa ter a coluna `id_cliente`; linhas sem ela são ignoradas.
2. **Tratar pendentes:** processa só os clientes brutos que ainda não estão em `cliente_clientetratado`. Para cada um:
   - se o CEP não veio, procura primeiro **no próprio banco** um cliente do mesmo bairro, cidade e UF que já tenha CEP e, só depois, consulta o ViaCEP por bairro;
   - confere o CEP no ViaCEP (cidade e UF precisam bater) e, se ele for inválido, tenta achar outro pelo bairro;
   - ajusta maiúsculas e minúsculas (razão social, bairro, cidade, vendedor), coloca o e-mail em minúsculas, a UF em maiúsculas e converte a data de cadastro;
   - grava uma linha de auditoria para cada campo que mudou, com o critério usado.
3. Na página de dados tratados, o botão de lixeira exclui um cliente tratado (com confirmação).

> **Atenção:** esse caminho **não aplica** a máscara de CNPJ nem a padronização de telefone do Caminho 1: esses dois campos só têm os espaços das pontas removidos. Ele também não usa a regra de prioridade do bairro nem a tabela de variações de bairro (Vicente Pires, Guará etc.).

### 5.3 Ver os resultados no navegador

```bash
cd web
python manage.py runserver
```

Abra `http://127.0.0.1:8000/` (a raiz redireciona para `/clientes/`).

| Endereço | O que mostra |
|---|---|
| `/clientes/` | **Dados brutos**: os registros originais, antes de qualquer tratamento. Tem o upload de CSV e o botão de tratar pendentes |
| `/clientes/tratados/` | **Dados tratados**: os registros depois da limpeza e do enriquecimento, com o botão de excluir |
| `/clientes/auditoria/` | **Auditoria**: cada alteração (cliente, campo, valor original, valor tratado, critério e data), da mais recente para a mais antiga |
| `/clientes/clientes-tratados.json` | Os clientes tratados em formato **JSON** |

Cada página tem um contador de registros e botões para navegar entre as telas.

### 5.4 Scripts de diagnóstico

Na raiz do projeto:

```bash
python scripts_auxiliares/analise_clientes.py        # conta os formatos de CNPJ, telefone e data
python scripts_auxiliares/mapeamento_Bairros.py      # lista as grafias de bairro e gera mapeamento_bairros.csv
```

### 5.5 Consulta de CEP e cache

O módulo `src1/servico/cep_servico.py` consulta o ViaCEP e guarda cada resposta em `cache_cep.json`. Na segunda consulta ao mesmo CEP, a resposta vem do cache, sem internet. Ele também tem a busca **de CEP a partir de cidade, UF e bairro** (`buscar_cep_por_bairro`), usada pela interface web. Para ver o cache funcionando, na raiz:

```bash
python scripts_auxiliares/teste_cep.py
```

### 5.6 Regra de prioridade do bairro

O arquivo `src1/etl/regra_prioridade.py` decide qual bairro prevalece entre o digitado e o da API e **devolve também o motivo**, para a auditoria:

| Situação | Bairro que fica | Motivo registrado |
|---|---|---|
| A consulta ao CEP falhou | O original | `FALHA_CONSULTA` |
| A API não informou bairro | O original | `MANTIDO_ORIGINAL` |
| O bairro original estava vazio | O da API | `PREENCHIDO_API` |
| Os dois são iguais (sem diferenciar maiúsculas) | O original | `SEM_ALTERACAO` |
| Os dois são diferentes | **O da API** | `PRIORIDADE_API` |

O `src1/etl/enrich.py` junta o serviço de CEP com essa regra para um cliente. Os dois estão implementados e testados, mas **ainda não estão ligados aos fluxos das seções 5.1 e 5.2**. Veja o impacto na [documentação técnica](DOCUMENTACAO_TECNICA.md#85-regra-de-prioridade-do-bairro).

### 5.7 Pipeline completo

> **Em desenvolvimento.** O objetivo é rodar todas as etapas com um único comando (`python main.py`). Esta seção será atualizada quando o `main.py` estiver pronto.

---

## 6. Testes

Os testes ficam na pasta `test/`. Com o ambiente virtual ativo, na raiz do projeto, rode:

```bash
python -m pytest -v
```

> Use `python -m pytest`, e não só `pytest`: assim a raiz do projeto entra no caminho do Python e o import de `src1` funciona.

O `pytest.ini` já configura o Django (`DJANGO_SETTINGS_MODULE = core.settings`) e as pastas `web` e `src`.

| Teste | O que cobre | Precisa de banco? |
|---|---|---|
| `test_regra_prioridade.py` | As 5 situações da regra de prioridade | Não |
| `test_enrich.py` | O enriquecimento, com a **resposta do ViaCEP simulada** (sem internet) | Não |
| `test_auditoria.py` | Criação de registros brutos, tratados e de auditoria | **Sim**: PostgreSQL ligado e usuário com permissão para criar o banco de testes |
| `test_smoke.py` | Verifica que o pytest roda | Não |

> **Ainda não existem** testes automatizados das funções de limpeza (CNPJ, telefone, data, bairro e CEP). O motivo é que o `padronizar_Clientes.py` executa todo o tratamento assim que é importado, então as funções não podem ser importadas isoladamente. Separar as funções do código que roda o script é o passo necessário para testá-las. Também faltam testes da consulta HTTP do `cep_servico.py` e das telas web.
>
> O arquivo `auditoria_teste.py`, na raiz, não é um teste do pytest: é um script que mostra o resultado de `compararDados` com dados de exemplo (`python auditoria_teste.py`).

---

## 7. Estrutura do projeto

```
Projeto-Integrador-Primora/
├── .env.example                      modelo das variáveis de ambiente
├── .gitignore
├── pytest.ini                        configuração do pytest e do Django
├── requirements.txt                  bibliotecas do projeto
├── Database/
│   └── init.sql                      tabelas SQL antigas (não usadas pelo Django)
├── clientes_distribuidora_vetor.csv  base original (47 clientes fictícios)
├── clientes_brutos.csv               cópia do último CSV enviado pela web
├── clientes_tratados.csv             resultado da limpeza (gerado pelo script)
├── mapeamento_bairros.csv            grafias de bairro encontradas (gerado pelo diagnóstico)
├── auditoria_teste.py                exemplo de uso do comparador de auditoria
├── web/                              projeto Django
│   ├── manage.py
│   ├── core/                         settings, urls, wsgi, asgi
│   └── cliente/                      app de clientes
│       ├── models.py                 ClienteBruto, ClienteTratado, AuditoriaAlteracao
│       ├── views.py                  páginas, upload, tratamento de pendentes, exclusão e JSON
│       ├── forms.py                  formulário de upload do CSV
│       ├── urls.py                   endereços do app
│       ├── migrations/               histórico das mudanças no banco
│       ├── templates/cliente/        lista.html, clientes_tratados.html, auditoria.html
│       └── management/commands/      importar_clientes.py (legado) e rodar_etl.py
├── src/
│   ├── database/
│   │   ├── connection.py             conexão SQLAlchemy
│   │   └── loader.py                 carga no PostgreSQL e auditoria
│   └── etl/
│       └── padronizar_Clientes.py    limpeza e geração do CSV tratado
├── src1/
│   ├── etl/                          regra_prioridade.py, enrich.py, integra_auditoria.py
│   └── servico/                      cep_servico.py, cache_cep.json, auditoria_servico.py
├── scripts_auxiliares/               analise_clientes.py, mapeamento_Bairros.py, teste_cep.py
└── test/                             testes automatizados (pytest)
```

> A pasta `src1/` tem esse nome por motivo histórico e convive com a `src/`. O `integra_auditoria.py` é uma cópia do `enrich.py` (mesma função `enriquecer_cliente`).

---

## 8. Documentação do projeto

Os documentos ficam na raiz do repositório.

| Documento | Conteúdo |
|---|---|
| [`DOCUMENTACAO_TECNICA.md`](DOCUMENTACAO_TECNICA.md) | Arquitetura, modelo de dados, fluxo do ETL, interface web, testes, limites e pendências |
| [`REGRAS_DE_NEGOCIO.md`](REGRAS_DE_NEGOCIO.md) | Todas as regras numeradas (RN-xx) e o histórico de mudanças |
| [`ESTRUTURA_DOCUMENTOS.md`](ESTRUTURA_DOCUMENTOS.md) | Índice dos documentos da entrega e lista de conferência |

---

## 9. Licença

Veja o arquivo [`LICENSE`](LICENSE).
