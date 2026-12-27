# Empresa Autônoma de Info Apps — JeafShop

Projeto de uma **empresa autônoma operada por agentes de IA** vendendo
**info apps** (produtos digitais: cursos, apps, materiais, comunidades).

- **Motor de IA**: assinatura Gemini (adapter `gemini_local` no Paperclip) + modelos locais só para tarefas simples
- **Stack inicial**: Paperclip (direção) + DeskcommCRM (funil, WhatsApp, prospecção); DeskVoice, Nod e OpenBot adiados
- **Servidor oficial**: ainda **não definido**. A Oracle Always Free não tem instância iniciada; a VPS Hostinger já contratada está em avaliação como candidata e depende de aprovação explícita do dono
- **Escritório profissional**: 10 departamentos mapeados; começar com 4 cargos (Diretor, Planejador, Operador do CRM, Atendente)

## Status — atualizado em 27/12/2026

A **Fase 0 ainda não terminou** e a **Fase 1 não começou**. Nada foi instalado, removido, desligado ou reconfigurado na Hostinger para o JeafShop.

### Migração do DeepSeek Harness (DSH) — concluída conforme o dono

- O dono informou em 27/12/2026 que a migração do DSH da VPS para o DSH desktop foi **concluída**.
- Evidência local que corrobora: na verificação de 27/12/2026, `~/.dsh/sessions` tinha **96 sessões**, sendo 59 no workspace de sessões históricas importadas. A sessão original da VPS `session-a618fe7a-bec0-4d14-b48b-04e435983b73` ("list todas as skills criadas") e dezenas de outras já existem no desktop, junto com workspaces novos.
- Isso comprova a **presença das sessões importadas**, não uma auditoria independente de todos os workspaces, arquivos, presets ou bundles. A conclusão da migração é declaração do dono.
- **Migração concluída não é autorização para limpar ou reutilizar a VPS.** O DSH da VPS não foi desinstalado nem desligado por nós.

### Oracle Cloud Always Free — provisionada só até rede e budget, sem instância

- Conta provisionada (`edufs41`, São Paulo `sa-saopaulo-1`), budget `alerta-1-dolar` ativo (US$ 1/mês, alerta em 90%) e VCN `vcn-jeafshop` criada (subnet pública, Internet Gateway, rotas e security list liberando SSH).
- **Nenhuma instância iniciada**: sem IP público e sem SSH. O alvo original era `VM.Standard.A1.Flex`, 2 OCPU ARM / 12 GB RAM, Ubuntu 24.04 aarch64.
- As últimas tentativas registraram `Out of host capacity` e depois HTTP 429 `Too many requests for the tenant`. **Não houve nova tentativa Oracle** depois disso.
- Não recriar a conta nem trocar a região: a região home é imutável. Manter conta, budget e VCN sem apagar nada, apenas como alternativa futura enquanto a decisão não vier.

### Hostinger (VPS existente) — em avaliação, não aprovada

- Já é contratada pelo dono e está em uso por outros projetos. **Não é gratuita como a Oracle**: o custo incremental do JeafShop pode ser zero se a máquina já estiver paga, mas o valor em reais, o plano e o ciclo de cobrança desta conta precisam ser confirmados em fatura/hPanel.
- Diagnóstico anterior: a VPS responde em HTTP/HTTPS, mas o SSH direto do PC ficou em timeout; o acesso prático tem sido pelo hPanel e pelo console web. Specs relatados antes (KVM 2, 2 vCPU, 8 GB RAM, ~100 GB NVMe, Ubuntu 26.04) são **evidência histórica a reconfirmar**, não medição atual. Em tese, 8 GB comportam o stack inicial sem modelo local, conforme as estimativas do plano; isso ainda não foi verificado na máquina.
- A máquina tem serviços que **não são do JeafShop**: site Orbital Automação em `/consultoria/`, página DSH Drive Connector, o DSH e indícios de containers antigos de projetos anteriores, com backup pré-DeepSeek. A situação atual desses containers não foi reconferida.
- **Nada será apagado, desligado, migrado ou alterado nessa VPS** antes de o dono decidir o destino do que já existe e de haver backup externo verificável do que importa.

### Decisões que bloqueiam a infraestrutura

1. **Adotamos a Hostinger como servidor oficial do JeafShop e pausamos as tentativas na Oracle?** (Recomendação anterior, ainda não aceita formalmente.)
2. **O site Orbital Automação (`/consultoria/`) e os containers antigos podem sair da VPS, ou precisam permanecer/migrar?** Se precisarem ficar, onde e como?

Enquanto não houver um "sim" explícito para cada ponto, a Hostinger não será limpa nem reutilizada para instalar nada, e a Oracle permanece sem novas tentativas.

## Fases

| Fase | Descrição | Status |
|---|---|---|
| 0 | Infraestrutura + acesso à VPS + diagnóstico | 🔄 Em andamento. DSH migrado para o desktop conforme o dono e corroborado pela importação das sessões. Hostinger em avaliação. Oracle provisionada apenas até budget e VCN, **sem instância iniciada**. Aguardando decisões do dono |
| 1 | Paperclip + empresa + 4 cargos + meta + orçamento | ⏳ Aguarda a definição do servidor oficial e as decisões pendentes |
| 2 | DeskcommCRM + WhatsApp + funil + rastreio de anúncios | ⏳ |
| 3 | Modelo local + rotinas de autonomia + prova final | ⏳ |
| 4 | Crescimento (Nod, DeskVoice, migração para VPS paga) | ⏳ |

## Documentos

| Arquivo | O que é |
|---|---|
| [`plano-empresa-autonoma-info-apps.md`](plano-empresa-autonoma-info-apps.md) | Plano completo elaborado em 24/12/2026: stacks, 10 departamentos, fases, custos, riscos e fatos verificados. O desenho geral continua válido; a escolha da Oracle como servidor está em revisão — ver o status acima |
| [`checklist-fase-0-oracle.md`](checklist-fase-0-oracle.md) | Trilha Oracle da Fase 0: o que já foi feito, o que falta, perguntas ao dono e registro da pausa. Mantido para eventual retomada; não é mais o único caminho possível |

## Como usar com uma IA de terminal

Leia primeiro o status oficial acima e o plano:

```
Leia o README.md (status atual), depois o plano-empresa-autonoma-info-apps.md e siga as regras de conduta da seção 1.
```

Depois, execute por fases — uma prova por ferramenta antes de marcar "pronto". A Fase 0 está **bloqueada por decisões do dono**; não tente instalar, limpar nem reutilizar a Hostinger sem o "sim" explícito:

```
Execute a Fase 0 somente pela trilha que o dono aprovou, seguindo o README e o checklist correspondente.
```

## Regras de ouro (herdadas do guia principal)

1. Um "sim" do dono antes de instalar qualquer coisa ou mexer em algo que já existe; depois, seguir sem confirmar cada comando
2. Segredos nunca passam pelo chat — ficam em arquivos na VPS com permissão 600; nunca vão para o repositório
3. O README atual de cada repositório manda sobre os comandos de instalação
4. Nunca afirmar que algo funciona antes de ver funcionando
5. Backups fora da VPS principal e verificáveis antes de qualquer remoção
6. Migração concluída do DSH não equivale a autorização para limpar a VPS; a Oracle provisionada até rede/budget não equivale a servidor pronto

## Licença

Uso pessoal. As ferramentas do stack têm suas próprias licenças:
Paperclip (MIT), DeskcommCRM (MIT), OpenBot (**PolyForm Noncommercial** — por isso está fora do projeto).
