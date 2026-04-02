# SQL Injection Lab

Laboratório didático para demonstrar a diferença entre uma implementação **vulnerável a SQL Injection** e outra **protegida**.

## Estrutura

```text
sqli_lab/
├─ src/
│  ├─ app_secure.py
│  └─ app_sql_injection.py
├─ README.md
└─ requirements.txt
```

## Objetivo

Este projeto foi criado para estudo de:
- vulnerabilidade de **SQL Injection**;
- boas práticas de proteção contra injeção de SQL;
- comparação entre código inseguro e seguro.

## Arquivos

- `app_sql_injection.py`: versão propositalmente vulnerável para demonstração.
- `app_secure.py`: versão corrigida/segura usando boas práticas.

## Requisitos

- Python 3.10+
- Dependências em `requirements.txt`

## Instalação

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scriptsctivate   # Windows
pip install -r requirements.txt
```

## Execução

```bash
python app_sql_injection.py
python app_secure.py
```

## Aviso importante

Este laboratório deve ser utilizado **somente em ambiente controlado** para fins acadêmicos. Não execute exemplos vulneráveis em produção.

## Melhorias futuras

- Renomear a pasta para `sqli_lab` ou `lab_sqli`.
- Incluir um banco de dados de teste.
- Adicionar exemplos de payloads e comparação de resultados.
