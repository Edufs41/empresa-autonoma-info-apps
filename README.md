# Empresa Autônoma de Info Apps na VPS

Projeto de uma **empresa autônoma operada por agentes de IA** em uma VPS gratuita, vendendo
**info apps** (produtos digitais: cursos, apps, materiais, comunidades).

- **Motor de IA**: assinatura Gemini (adapter `gemini_local` no Paperclip) + modelos locais para tarefas simples
- **Stack inicial**: Paperclip (direção) + DeskcommCRM (funil, WhatsApp, prospecção)
- **VPS alvo**: Oracle Cloud Always Free (2 OCPU ARM / 12 GB RAM / 200 GB) — custo R$ 0 na fase inicial
- **Escritório profissional**: 10 departamentos mapeados; começar com 4 cargos (Diretor, Planejador, Operador do CRM, Atendente)

## Status

| Fase | Descrição | Status |
|---|---|---|
| 0 | Conta Oracle + acesso SSH + diagnóstico da VPS | 🔄 conta Oracle provisionada (`edufs41`, Brasil Leste/São Paulo) + budget `alerta-1-dolar` (US$ 1/mês, alerta 90%) + VCN `vcn-jeafshop` criada (subnet pública, Internet Gateway, security list SSH); bloqueio atual: `Out of host capacity` para VM.Standard.A1.Flex (2 OCPU/12 GB) em São Paulo — tentando retry/instância menor |
| 1 | Paperclip + empresa + 4 cargos + meta + orçamento | ⏳ aguarda Fase 0 |
| 2 | DeskcommCRM + WhatsApp + funil + rastreio de anúncios | ⏳ |
| 3 | Modelo local + rotinas de autonomia + prova final | ⏳ |
| 4 | Crescimento (Nod, DeskVoice, migração para VPS paga) | ⏳ |

## Documentos

| Arquivo | O que é |
|---|---|
| [`plano-empresa-autonoma-info-apps.md`](plano-empresa-autonoma-info-apps.md) | Plano completo: VPS, stack, 10 departamentos, 4 fases de implementação, custos, riscos e fatos verificados em 24/12/2026 |
| [`checklist-fase-0-oracle.md`](checklist-fase-0-oracle.md) | Execução da Fase 0: chave SSH, criação da instância Oracle, rede, budget de $1, diagnóstico e 5 perguntas do dono |

## Como usar com uma IA de terminal

Entenda o plano primeiro:

```
Leia plano-empresa-autonoma-info-apps.md e siga as regras da seção 1.
```

Depois, execute por fases — uma prova por ferramenta antes de marcar "pronto":

```
Execute a Fase 0 do plano usando o checklist-fase-0-oracle.md.
```

## Regras de ouro (herdadas do guia principal)

1. Um "sim" do dono antes de instalar qualquer coisa; depois, seguir sem confirmar cada comando
2. Segredos nunca passam pelo chat — ficam em arquivos na VPS com permissão 600
3. O README atual de cada repositório manda sobre os comandos de instalação
4. Nunca afirmar que algo funciona antes de ver funcionando
5. Backups fora da VPS principal (a Oracle pode reclamar instâncias free ociosas)

## Licença

Uso pessoal. As ferramentas do stack têm suas próprias licenças:
Paperclip (MIT), DeskcommCRM (MIT), OpenBot (**PolyForm Noncommercial** — por isso está fora do projeto).