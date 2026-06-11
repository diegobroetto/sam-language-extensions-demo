# AWS SAM Language Extensions - Demo

Repositório de demonstração criado como base para o artigo publicado no [dev.to](https://dev.to), comparando duas abordagens de definição de funções Lambda com AWS SAM: a forma tradicional (repetitiva) e a forma moderna usando **AWS CloudFormation Language Extensions** com `Fn::ForEach`.

---

## O que este projeto demonstra

Quando você precisa provisionar a mesma função Lambda em múltiplos ambientes (dev, hml, prod), a abordagem clássica exige copiar e colar o mesmo bloco de código três vezes no template. Qualquer alteração precisa ser replicada manualmente — o que é frágil e difícil de manter.

Com **Language Extensions**, você define a função uma única vez dentro de um loop `Fn::ForEach`, e o CloudFormation gera os recursos dinamicamente.

---

## Estrutura

```
.
├── modo-antigo/          # Abordagem tradicional: 3 funções definidas manualmente
│   └── template-old.yaml
├── modo-novo/            # Abordagem moderna: loop Fn::ForEach
│   └── template.yaml
└── src/                  # Código-fonte das funções Lambda (Python 3.13)
    ├── dev/handler.py
    ├── hml/handler.py
    └── prod/handler.py
```

---

## Comparação rápida

| | `modo-antigo` | `modo-novo` |
|---|---|---|
| Definição de funções | 3 blocos separados | 1 bloco em loop |
| Adicionar ambiente | Copiar e colar | Adicionar item à lista |
| Manutenção | Mudança em 3 lugares | Mudança em 1 lugar |
| Requer `--language-extensions` | Não | Sim |

---

## Pré-requisitos

- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- Python 3.13
- Credenciais AWS configuradas

---

## Como usar

### Abordagem moderna (modo-novo)

```bash
# Build
sam build --template modo-novo/template.yaml --language-extensions

# Deploy
sam deploy --guided --language-extensions
```

### Abordagem tradicional (modo-antigo)

```bash
# Build
sam build --template modo-antigo/template-old.yaml

# Deploy
sam deploy --guided
```

---

## Ambientes e variáveis

Cada função Lambda recebe as variáveis de ambiente:

| Variável | Descrição | Exemplo |
|---|---|---|
| `ENV` | Nome do ambiente | `dev`, `hml`, `prod` |
| `TIER` | Tier do serviço | `free`, `standard`, `premium` |

---

## Licença

[GPL-3.0](LICENSE)
