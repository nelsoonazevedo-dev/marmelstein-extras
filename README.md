# marmelstein-extras

Marketplace de plugins jurídicos para o Claude Code.

## Instalar

```
/plugin marketplace add nelsoonazevedo-dev/marmelstein-extras
```

Depois, instale os plugins que quiser:

```
/plugin install bnp-precedentes@marmelstein-extras
/plugin install lex-processos@marmelstein-extras
/plugin install lex-prazos-dje@marmelstein-extras
/plugin install lex-legislacao@marmelstein-extras
/plugin install lex-escrita@marmelstein-extras
/plugin install lex-raciocinio-escrita@marmelstein-extras
```

Os servidores MCP precisam do [uv](https://docs.astral.sh/uv/) instalado.

## Plugins

| Plugin | O que faz | Origem |
|---|---|---|
| bnp-precedentes | Busca no Banco Nacional de Precedentes do CNJ | [georgemarmelstein/bnp-api](https://github.com/georgemarmelstein/bnp-api) (MIT), instalado direto da origem |
| lex-processos | Processos no DataJud do CNJ: dados, movimentações, monitoramento | [ehrodan/lexmcp](https://github.com/ehrodan/lexmcp) (MIT) |
| lex-prazos-dje | Prazos do CPC em dias úteis e intimações do Domicílio Judicial Eletrônico | ehrodan/lexmcp (MIT) |
| lex-legislacao | LexML e base local de leis, incluindo as NRs | ehrodan/lexmcp (MIT) |
| lex-escrita | Minutas, argumentos, auditoria de citações, Visual Law e Word | ehrodan/lexmcp (MIT) |
| lex-raciocinio-escrita | Skill de raciocínio e escrita jurídica | ehrodan/lexmcp (MIT) |

Os plugins `lex-*` rodam o servidor do lexmcp mostrando só as ferramentas de cada área. A base local fica em `~/.lexmcp`.
