# Plano: Empresa Autônoma de Info Apps na VPS — começando grátis

> **Como usar:** entregue este arquivo a uma IA de terminal (Claude Code, Codex, Gemini CLI, OpenCode)
> e escreva: *"Leia este plano e execute as fases na ordem, seguindo as regras de conduta da seção 1."*
>
> Elaborado em 24/12/2026 com base no guia `material-empresa-autonoma-7-ias.md` e em fatos
> reconfirmados na web na mesma data (ver seção 8, "Fatos verificados").

---

## 0. Missão e contexto

Montar uma **empresa autônoma de info apps** (produtos digitais: cursos, apps, materiais,
comunidades) dentro de uma VPS gratuita, com agentes de IA operando 24h. Recursos já disponíveis:

- **Assinatura Gemini** → motor principal dos agentes (adapter `gemini_local` no Paperclip)
- **GPT descontinuado em 25/12/2026** → não usar Codex como motor
- **Máquina local com Ollama + LM Studio** (11 modelos) → reforço para tarefas simples (não roda 24h)
- **Tavily** (free tier) → busca web da IA instaladora
- VPS alvo: **Oracle Cloud Always Free** (ver seção 2)

## 1. Regras de conduta (herdadas do guia principal)

- Uma pergunta por vez, em português simples, explicando por que pergunta.
- Mostrar o plano e esperar o "sim" antes de instalar. Depois do sim, seguir sem confirmar cada
  comando; parar só para: apagar dados, gastar dinheiro, ou mudar algo que já existia na máquina.
- Não tocar em serviços que não foram instalados por nós. Listar e perguntar.
- Segredos nunca passam pelo chat: senha, token e chave ficam em arquivo na VPS com permissão 600.
- Comandos de instalação vêm do README atual de cada repositório, lido na hora. Este plano traz o
  caminho e as armadilhas com data; se o README contradisser este plano, vale o README — e avisar.
- Erro se diagnostica: ler log, achar causa, corrigir. Não repetir o mesmo comando 3 vezes.
- Dizer o que não foi testado. Nunca afirmar que algo funciona antes de ver funcionando.

## 2. A VPS: opções e recomendação

### Opções verificadas (24/12/2026)

| Opção | Recursos | Grátis sempre? | Catch |
|---|---|---|---|
| **Oracle Cloud Always Free** ⭐ | 2 OCPU ARM / **12 GB RAM** / 200 GB disco / 10 TB saída + 2 VMs AMD de 1 GB | ✅ nunca expira | ⚠️ Cortado de 4/24 GB para 2/12 GB em jun/2026 sem anúncio; cartão necessário (não cobra); instâncias ociosas podem ser reclamadas; capacidade ARM nem sempre disponível |
| Google Cloud Free | 1 e2-micro (1 GB) | ✅ limitado | 1 GB não roda o stack |
| AWS Free | t3.micro (1 GB) | ❌ 12 meses | Pouco RAM, temporário |
| Fly.io / Render / Railway | Containers | ⚠️ trials | Não ideal para agentes 24h com estado |
| Máquina local (Ollama/LM Studio) | 11 modelos | ✅ R$0 | Só roda quando o notebook está ligado — quebra o 24h |
| HostGator VPS (link do guia) | 4 GB | ❌ pago | Mais estável; plano B |

### Decisão

**Oracle Cloud Always Free**, shape `VM.Standard.A1.Flex`, 2 OCPU / 12 GB, Ubuntu 24.04 (aarch64).

Mitigações obrigatórias:
1. **Alerta de orçamento em $1** no Console da Oracle (rede de segurança contra cobrança acidental).
2. **Backups fora da Oracle**: o guia da Free4Dev é explícito — "do not put anything irreplaceable
   on it". Backup semanal do banco e dos segredos para outro lugar (ex.: outra VM AMD free da
   Oracle, ou download local).
3. Se a capacidade ARM não estiver disponível na criação, tentar em outra região ou usar as VMs
   AMD de 1 GB apenas como backup, não como host.
4. **Plano B**: quando o free tier der sinal de instabilidade (ou o negócio validar), migrar para
   VPS paga (HostGator 4 GB ou similar). Migração = mesmo stack, só muda a máquina.

### Capacidade do alvo (12 GB)

| Ferramenta | Memória | Cabe? |
|---|---|---|
| Paperclip | ~1,5 GB com poucos agentes | ✅ |
| DeskcommCRM (tudo na VPS) | 4 GB recomendados | ✅ (fica ≈ 5,5-6 GB em uso) |
| Modelo local pequeno | 1-3 GB | ✅ se sobrar (parar se restar < 1,5 GB livre) |
| Nod | 8 GB sozinho | ❌ **não entra junto** — adiar para fase 4 em máquina separada |

## 3. O motor de IA

| Motor | Papel | Adapter no Paperclip |
|---|---|---|
| **Gemini (assinatura)** | Todos os agentes da empresa | `gemini_local` |
| llama.cpp na VPS | Tarefas simples (classificar, resumir, etiquetar) | via endpoint OpenAI-compatível |
| Ollama/LM Studio local | Só desenvolvimento/teste na sua máquina — não rodar 24h | — |

Ação na instalação: confirmar no `paperclipai --help` e no README atual qual adapter Gemini está
disponível e como autentica pela assinatura (o guia cita que login de assinatura abre um endereço
para autorizar no navegador). **Não confirmado pelo guia original** (ele tratava Claude/Codex) —
testar em pequena antes de dependência.

## 4. O stack de ferramentas (decisão por ferramenta)

| Ferramenta | Veredicto | Por quê |
|---|---|---|
| **Paperclip** | ✅ instalar (sempre) | Direção: meta, cargos, time, orçamento |
| **DeskcommCRM** | ✅ instalar (fase 2) | Core da operação de info apps: WhatsApp, funil, anúncios rastreados, prospecção nativa |
| **Modelo local (llama.cpp)** | ✅ instalar se sobrar ≥ 3 GB | Tarefas simples com custo zero |
| DeskVoice | ❌ adiar | Exige linha telefônica paga; reavaliar se a venda migrar para telefone |
| Nod | ❌ adiar (fase 4) | Precisa 8 GB sozinho; rotinas iniciais cabem no Paperclip (cron nativo) |
| OpenBot | ❌ não instalar | Licença **PolyForm Noncommercial** exige licença paga para uso comercial; prospecção nativa do CRM já resolve |
| OpenWA | ❌ não instalar | Caso raro; o CRM já traz o motor de WhatsApp (WAHA) |

### Armadilhas conhecidas do CRM (do guia, 01/12/2026 — reconfirmar no README)

- Sete contêineres, usa portas 80/443 (Caddy).
- Banco: Supabase (conta gratuita, usar string **Session pooler**, não "Direct connection") ou
  tudo na VPS via `install-single-server.sh` (piso 3,5 GB, recomendado 8 GB — com 12 GB cabe).
- **Não copying `REVERSE_PROXY`** do exemplo se houver outro proxy na máquina.
- Tráfego pago: link `wa.me` com UTM **não** rastreia; usar o endereço de captura do CRM
  (Configurações › Conversões).
- Token `dsk_…` por sistema externo, escopos `mcp:read` + `mcp:write`, gravado direto em arquivo
  de segredos (aparece uma vez só).
- Prospecção: usar a **nativa do CRM** (busca de empresas, auditoria de site, abordagem com limite
  diário e horário). Não usar OpenBot.

### Armadilhas do Paperclip (do guia)

- Node 24.11+ exigido; **não instalar como root** (Postgres embutido falha, issue #5095) → criar
  usuário `paperclip` + linger.
- Porta 3100 presa em `127.0.0.1` → painel por túnel SSH
  (`ssh -p <porta> -L 3100:127.0.0.1:3100 <usuario>@<ip>` → `http://localhost:3100`).
- Instalador com conferência de `sha256` em `doc/INSTALLING.md`; modo
  `onboard --yes --install-service`.
- `unpricedUsagePolicy: block` pode travar a empresa quando o provedor é por assinatura → conferir
  com `budget overview` e ajustar.
- Regra de repasse: um agente nunca troca o responsável da tarefa em que ele mesmo está rodando
  (cancela execução e pode pausar a empresa) → repasse via subtarefa.

## 5. O escritório profissional — 10 departamentos

| # | Departamento | Cargos | Ferramenta | Fase de ativação |
|---|---|---|---|---|
| 1 | **Direção** | Diretor (CEO de IA) | Paperclip | 1 |
| 2 | **Planejamento** | Planejador / Estrategista | Paperclip | 1 |
| 3 | **Vendas/Funil** | Operador do CRM | DeskcommCRM | 1-2 |
| 4 | **Suporte** | Atendente 24h (agente do CRM) | DeskcommCRM | 1-2 |
| 5 | **Pesquisa/Mercado** | Pesquisador (concorrentes, pauta, tendências) | Paperclip rotinas (+ Nod na fase 4) | 2 |
| 6 | **Elaboração/Produção** | Produtor de info apps (conteúdo, código) | Agentes Gemini | 2 |
| 7 | **Implementação/Lançamento** | Publicador / DevOps de produto | Agentes + rotinas Paperclip | 2 |
| 8 | **Divulgação/Tráfego** | Marketer (anúncios, posts, e-mail, SEO) | DeskcommCRM + rotinas | 2 |
| 9 | **Financeiro/Métricas** | Controlador (orçamento IA, faturamento, relatório semanal) | Paperclip `budget overview` + rotina | 1 |
| 10 | **Infra/DevOps** | Operador da VPS (saúde, backups, updates) | Paperclip rotina + você | 2 |

**Início enxuto (recomendado)**: 4 cargos — **Diretor, Planejador, Operador do CRM, Atendente**.
Expandir para os 10 conforme o negócio validar. Cada instrução de agente escrita com as palavras
do dono (o que a empresa vende, para quem, tom, o que nunca prometer, quando chamar humano),
mostrada e aprovada antes de publicar.

## 6. Plano de implementação em fases

### Fase 0 — Contratação e acesso (dia 1)
1. Criar conta Oracle Cloud (cartão; nunca cobra no free tier).
2. Criar instância ARM: `VM.Standard.A1.Flex`, 2 OCPU / 12 GB, Ubuntu 24.04.
3. Definir alerta de budget em $1.
4. Acesso por chave SSH (sem senha no chat). Testar com comando inofensivo (`hostname`).
5. Diagnóstico só-leitura: `/etc/os-release`, `nproc`, `free -h`, `df -h /`, `docker ps`,
   `ss -ltnp`, firewall, versão do Node.
6. Mostrar o que foi achado em linguagem simples e reconfirmar o plano.

### Fase 1 — Base da empresa (dias 1-3)
7. Preparar a base: updates, Docker + Compose v2 + buildx, firewall preservando o SSH
   (lembrete: `ufw` não filtra portas publicadas pelo Docker).
8. Instalar Paperclip: usuário `paperclip` (não-root) + linger; Node 24 do sistema;
   sha256 do instalador; `onboard --yes --install-service`; serviço aponta para o Node correto.
9. Conectar a assinatura Gemini (adapter). **Testar em pequena antes de dependência** (não
   confirmado pelo guia original).
10. Criar a empresa no Paperclip com o nome **JeafShop** (decidido em 26/12/2026 — mesma marca usada na conta Oracle e futura marca aos clientes) + descrição do que vende e para quem; meta com número e prazo ("daqui a 6 meses:
    X clientes / R$ Y"); 2-4 metas menores por função.
11. Orçamento: teto mensal discutido com o dono; conferir `budget overview` e ajustar
    `unpricedUsagePolicy`.
12. Criar os 4 cargos iniciais com instruções aprovadas pelo dono.
13. Primeira tarefa ao Diretor: plano de 7 dias para a meta. Acompanhar a primeira execução até o fim.
14. **Prova**: painel abre pelo túnel; Diretor concluiu a primeira tarefa.

### Fase 2 — Motor de clientes (dias 3-7)
15. Instalar DeskcommCRM em modo sem perguntas, `.env` preenchido. Banco na própria VPS
    (`install-single-server.sh`) ou Supabase free (Session pooler).
16. DNS (se houver domínio): registros A para `crm.dominio.com`; conferir com `dig` antes
    (certificado não sai sem DNS). Sem domínio: operar pelo IP/localhost + túnel.
17. Painel do CRM: QR Code do WhatsApp, cadastrar credencial Gemini em IA › Credenciais,
    número com status conectado.
18. Funil + rastreio de anúncios: endereço de captura nas páginas; ligar as conversões Meta/Google
    que fizerem sentido.
19. Prospecção nativa ativa (perfil de cliente definido pelo dono).
20. Agente de atendimento: rascunho via `POST /api/v1/ai/agents` ou tela; publicar só com
    credencial validada e número conectado.
21. **Prova**: `healthcheck.sh` sai 0; mensagem de teste no WhatsApp vira conversa e o agente
    responde; um clique no link de captura aparece com origem no contato.

### Fase 3 — Autonomia e prova final (dias 7-14)
22. Modelo local (llama.cpp) se sobrar ≥ 3 GB: `llama-server` em `127.0.0.1`, `--api-key`,
    `--threads` = núcleos, modelo pequeno GGUF. Medir e reportar velocidade em palavras.
    Consumidores: tarefas internas (classificar/resumir). **Não** publicar no CRM
    (recusa localhost/https interno) sem teste real.
23. Rotinas do Paperclip (sem Nod por enquanto): relatório semanal ao dono; conferência de
    concorrentes (pesquisa via agente); cobrança de tarefas atrasadas; backup semanal fora da VPS.
24. Tabela de prova final (uma prova por ferramenta, só marcar o que foi visto funcionar):

    | Ferramenta | Prova |
    |---|---|
    | Paperclip | Painel abre pelo túnel; Diretor concluiu a primeira tarefa |
    | DeskcommCRM | `healthcheck.sh` sai 0; teste no WhatsApp vira conversa e o agente responde |
    | Rastreio | Clique no link de captura aparece com origem no contato |
    | Modelo local | Pergunta por `curl` respondida; tempo medido |
    | Rotinas | Uma rotina agendada executou e postou resultado |

25. Reinicialização da VPS (com autorização do dono): conferir que tudo voltou sozinho.
26. **Relatório final** em arquivo na VPS: o que foi instalado e por quê, o que ficou de fora e
    por quê, endereços de acesso, caminho dos segredos (nunca os valores), como atualizar cada
    ferramenta, memória usada, e o que o dono precisa fazer com as próprias mãos.

### Fase 4 — Crescimento (contínuo)
27. Ativar departamentos conforme validação: Pesquisa/Mercado, Divulgação, Produção, Lançamento.
28. Nod em máquina separada (ou VPS de 8 GB) quando houver rotinas com navegador/e-mail/agenda.
    Desenho Paperclip→Nod (ida pelo `POST /api/schedules` com o token; volta por rotina de leitura
    de `lastRun`) — **desenho sem prova** no guia original: testar em pequeno antes de depender.
29. DeskVoice se a venda migrar para telefone (exige linha contratada + portas UDP no painel do
    provedor; voice custa por minuto).
30. Migração para VPS paga estável quando a Oracle reclamar instâncias ou o negócio escalar.

## 7. Custos

| Item | Fase inicial | Quando paga |
|---|---|---|
| VPS (Oracle free) | R$ 0 | nunca no free tier |
| IA dos agentes | R$ 0 extra (Gemini já pago) | — |
| Tavily | R$ 0 (free tier ~1.000/mês) | se exceder |
| Domínio | R$ 0 (sem domínio inicial) | fase 2+ se quiser |
| Tráfego pago | Verba de marketing, separada | decisão do dono |
| Linha telefônica | R$ 0 | só com DeskVoice (fase 4) |

## 8. Fatos verificados em 24/12/2026 (reconfirmar na fonte na hora)

- **Oracle Always Free**: 2 OCPU ARM / 12 GB RAM / 200 GB / 10 TB saída — corte de jun/2026
  confirmado em 3 fontes independentes. Instâncias ociosas podem ser reclamadas. Cartão
  obrigatório, sem cobrança no free tier.
- **Paperclip** (`github.com/paperclipai/paperclip`, MIT): Node 24.11+, Postgres embutido,
  porta 3100 em localhost, adapters por agente. Adapter Gemini existe mas **não foi testado**
  neste plano — validar antes de dependência.
- **DeskcommCRM** (`github.com/melgarafael/DeskcommCRM`, MIT): 4 GB, WAHA + API Meta oficial,
  prospecção nativa, Supabase ou tudo-na-VPS.
- **Nod/n8n**: 8 GB recomendado, um servidor serve uma pessoa só, sem multiusuário.
- **OpenBot**: PolyForm Noncommercial 1.0.0 — não usar em negócio sem licença paga.
- GPT/Codex: descontinuado em 25/12/2026 segundo o dono — não usar como motor.

### O que já foi provado e o que é desenho (do guia, 01/12/2026)

- **Provado em servidor real**: Paperclip + CRM + DeskVoice juntos em 8 GB (3,0 GB em uso);
  criar/listar/apagar rotina no Nod pela API (ida).
- **Lido na documentação, não executado**: conector voz→CRM; agente do CRM por API; rastreio de
  anúncio; MCP do CRM dentro do OpenBot.
- **Desenho sem prova**: volta do Nod ao Paperclip; modelo local servindo Paperclip; modelo local
  servindo CRM por endereço público. **Ao chegar nessas peças, avisar o dono, testar em pequeno
  e só então depender.**

## 9. Riscos e mitigação

| Risco | Mitigação |
|---|---|
| Oracle reclamar a instância free | Backups semanais fora da VPS (seção 2); alerta de budget; plano B = VPS paga |
| Capacidade ARM indisponível na criação | Tentar outra região; aguardar; ou começar em VPS paga mínima |
| Bloqueio do número WhatsApp (WAHA é não-oficial) | Nunca disparo em massa para desconhecidos; CRM controla limite diário e horário |
| Assinatura Gemini com limites de uso | Teto de orçamento no Paperclip; modelo local absorve tarefas simples |
| Segredos vazados | Arquivos 600 na VPS; nunca no chat; caminho dos segredos no relatório, nunca o valor |
| Agentes gastarem demais | `budget overview` semanal pelo Controlador; `unpricedUsagePolicy` configurado |
| Guia desatualizado (projetos mudam semanalmente) | Regra 1: README atual da fonte manda; avisar o dono da diferença |