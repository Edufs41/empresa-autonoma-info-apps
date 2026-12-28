# Plano: Empresa Autônoma de Info Apps — JeafShop

> **Título original (24/12/2026): “Plano: Empresa Autônoma de Info Apps na VPS — começando grátis”.** O título foi ajustado em 27/12/2026 para não sugerir que a hospedagem é gratuita ou que o desenho inicial está confirmado. O corpo original foi preservado com notas datadas; onde elas apontarem mudança, prevalecem o [README](README.md) e a [estratégia de negócio](estrategia-mineracao-ofertas.md).

> **Como usar:** entregue este arquivo a uma IA de terminal (Claude Code, Codex, Gemini CLI, OpenCode)
> e escreva: *"Leia este plano e execute as fases na ordem, seguindo as regras de conduta da seção 1."*
>
> Elaborado em 24/12/2026 com base no guia `material-empresa-autonoma-7-ias.md` e em fatos
> reconfirmados na web na mesma data (ver seção 8, "Fatos verificados").

## Revisão de status — 27/12/2026

> **O [README](README.md) é a fonte oficial de status e prevalece sobre este plano em caso de divergência.** O texto original de 24/12/2026 foi preservado abaixo como referência do desenho geral (stack, departamentos, fases e riscos). A escolha de servidor e o andamento da Fase 0 mudaram desde a elaboração.

- **Servidor oficial ainda não definido.** A Oracle Cloud Always Free foi a escolha original, mas **não há instância iniciada**. A trilha está em pausa: a conta, o budget e a VCN existem; faltam instância, IP público, SSH e diagnóstico. Não houve novas tentativas depois dos limites de capacidade e do HTTP 429. A recomendação de adotar a Hostinger e pausar a Oracle ainda **não foi aceita formalmente** pelo dono.
- **VPS Hostinger já contratada está em avaliação como candidata**, não aprovada. Ela já é usada por outros projetos. **O dono informou em 27/12/2026** renovação automática de **R$ 1.067,88 por 1 ano**, com cobrança prevista em **27/05/2027** — equivalente gerencial de R$ 88,99/mês (÷ 12), embora o pagamento seja anual. É custo existente real e recorrente; usar capacidade já paga pode dar custo incremental zero ao JeafShop, mas não torna a máquina gratuita. Plano, tributos e specs atuais ainda não foram conferidos em auditoria. Specs relatados antes (KVM 2, 2 vCPU, 8 GB RAM, ~100 GB NVMe, Ubuntu 26.04) são evidência histórica a reconfirmar, não medição atual.
- **Estratégia de negócio definida pelo dono em 27/12/2026:** minerar ofertas com sinais de venda, criar info apps low ticket originais e operar site, hospedagem e vendas com marca sem rosto. O nicho não é fixo: emerge das buscas e da análise. As rotas Brasil → Europa (EUR/GBP) e mercados em dólar, Europa → EUA (USD) e EUA → Europa (EUR/GBP) são hipóteses comerciais. Oferta validada na origem é evidência a investigar, não garantia de venda no destino. Autonomia comercial total e lucro não estão comprovados. Detalhes e critérios na [`estrategia-mineracao-ofertas.md`](estrategia-mineracao-ofertas.md).
- **Orçamento adiado conscientemente** para quando houver necessidade concreta; não há teto mensal de IA definido. A prioridade é usar os recursos já contratados. Nenhum anúncio pago, API paga, crédito, domínio novo ou upgrade será contratado antes de apresentar finalidade, custo atual e recorrente, benefício esperado e limite de gasto ao dono.
- **Motor de IA em avaliação, não escolhido.** A assinatura Gemini existente é a candidata principal, mas não há prova de que inclua API/automação de agentes nem cota suficiente. O modelo local será comparado em tarefas adequadas antes de qualquer dependência; o desenho antigo de Gemini como motor principal via `gemini_local` e local apenas para tarefas simples não está fechado.
- **A migração do DSH (DeepSeek Harness) da VPS para o desktop foi concluída conforme o dono**, corroborada localmente pela presença de 96 sessões importadas no desktop. Isso não é auditoria independente de todos os arquivos, workspaces, presets ou bundles, nem autorização para limpar ou reutilizar a VPS.
- **Nada foi instalado, removido, desligado ou reconfigurado na Hostinger para o JeafShop.** O site Orbital Automação (`/consultoria/`), a página DSH Drive Connector, o DSH e os indícios de containers antigos pertencem a outros contextos. O destino deles ainda depende do dono; qualquer remoção exige decisão explícita e backup externo verificável do que importa.
- **Fase 0 em andamento; Fase 1 não iniciada.** Enquanto o dono não responder às decisões de infraestrutura da Parte D do checklist e não autorizar expressamente, não instalar nem limpar nada. As seções abaixo são o plano de referência, não uma autorização de execução.

---

## 0. Missão e contexto

Montar uma **empresa autônoma de info apps** (produtos digitais: cursos, apps, materiais,
comunidades) dentro de uma VPS gratuita, com agentes de IA operando 24h. Recursos já disponíveis:

- **Assinatura Gemini** → motor principal dos agentes (adapter `gemini_local` no Paperclip)
- **GPT descontinuado em 25/12/2026** → não usar Codex como motor
- **Máquina local com Ollama + LM Studio** (11 modelos) → reforço para tarefas simples (não roda 24h)
- **Tavily** (free tier) → busca web da IA instaladora
- VPS alvo: **Oracle Cloud Always Free** (ver seção 2)

> **Revisão 27/12/2026:** a Oracle era o alvo original. Hoje o servidor oficial ainda **não está definido**; o status vale o do [README](README.md).
>
> **Revisão 28/12/2026:** a missão de montar a JeafShop com agentes de IA continua, mas “VPS gratuita”, “24h” e “Gemini como motor principal” eram premissas do desenho original, não fatos comprovados. A Hostinger já contratada tem custo real informado pelo dono; a Oracle está em pausa, sem instância. A assinatura Gemini é candidata, sem prova de que inclua API/automação de agentes ou cota suficiente. Ollama e LM Studio na máquina local são recursos para testes comparativos em tarefas adequadas, não um motor 24h aprovado. O Google Colab (“COLLAB”) é opção em avaliação apenas como laboratório remoto: a GPU fica na infraestrutura do Google, não na VPS, e isso não reduz o custo da Hostinger. O nicho não é fixo: emerge da mineração de ofertas descrita na [`estratégia de negócio`](estrategia-mineracao-ofertas.md).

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

> **Revisão 27/12/2026 — decisão original sob revisão.** A Oracle foi a escolha de 24/12, mas **não há instância iniciada** e a trilha está em pausa. O servidor oficial ainda não foi definido. A recomendação atual é adotar a VPS **Hostinger** já contratada pelo dono — provedor diferente do HostGator citado na tabela — e pausar as tentativas Oracle; isso ainda **não foi aceito formalmente**. A Hostinger está em avaliação, já hospeda outros projetos e tem custo incremental a confirmar em fatura/hPanel; specs e orçamento abaixo foram estimados para o alvo Oracle de 12 GB e precisam ser revalidados antes de qualquer instalação.

Mitigações obrigatórias (texto original de 24/12/2026):
1. **Alerta de orçamento em $1** no Console da Oracle (rede de segurança contra cobrança acidental).
2. **Backups fora da Oracle**: o guia da Free4Dev é explícito — "do not put anything irreplaceable
   on it". Backup semanal do banco e dos segredos para outro lugar (ex.: outra VM AMD free da
   Oracle, ou download local).
3. Se a capacidade ARM não estiver disponível na criação, tentar em outra região ou usar as VMs
   AMD de 1 GB apenas como backup, não como host.
4. **Plano B**: quando o free tier der sinal de instabilidade (ou o negócio validar), migrar para
   VPS paga (HostGator 4 GB ou similar). Migração = mesmo stack, só muda a máquina.

> **Revisão 27/12/2026 — mitigação 3 superada.** **Não** tentar outra região nem recriar a conta: a região home é imutável, e as tentativas já feitas esbarraram em `Out of host capacity` e depois HTTP 429 `Too many requests for the tenant`. Enquanto a trilha Oracle estiver em pausa, não fazer novas tentativas. O item 1 (budget de $1) já está ativo; o item 2 (backups externos e verificáveis) continua valendo para qualquer servidor. O item 4 segue apenas como ideia geral de plano B; a candidata concreta agora é a Hostinger já contratada, ainda em avaliação.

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

> **Revisão 28/12/2026 — motor em avaliação.** A tabela acima é o desenho original de 24/12/2026, não arquitetura decidida nem autorização de instalação. A assinatura Gemini é candidata, mas não há prova de que inclua API/automação de agentes, cota suficiente ou custo marginal zero; o adapter `gemini_local` precisa ser validado em teste pequeno. O modelo local será comparado em tarefas reais e adequadas — qualidade, formato, latência, memória e uso de GPU — antes de qualquer dependência. Ollama/LM Studio na máquina local e llama.cpp na VPS são hipóteses de teste, não serviços aprovados. Nada foi instalado na VPS nem no Colab. O Google Colab pode ser explorado como laboratório interativo remoto, com conta própria do dono e dentro dos termos, mas um notebook com GPU L4 ociosa e `Install complete` não é endpoint permanente: o print de 27/12 mostra falha de conexão ao servidor Ollama. Um eventual endpoint autenticado e estável para os agentes via Colab não foi validado nem aprovado; a avaliação de uso comercial/automação é documental, não parecer jurídico.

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

> **Revisão 28/12/2026 — nenhum veredicto desta tabela é autorização de instalação.** As recomendações e armadilhas abaixo são históricas do guia de 24/12/2026. Nada foi instalado na Hostinger nem no Colab. Paperclip e DeskcommCRM só entram após a Fase 0, auditoria de folga de memória/disco, portas e proxy reverso, e autorização específica. Modelo local na VPS é hipótese condicionada a testes comparativos e à memória realmente livre — não se instala automaticamente “se sobrar ≥ 3 GB”. O Colab não é ferramenta aprovada do stack; é apenas laboratório remoto em avaliação. DeskVoice, Nod, OpenBot e OpenWA seguem adiados ou fora como no desenho, sujeitos a reconferência de licença e custo antes de qualquer adoção.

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

> **Revisão 27/12/2026:** roteiro original para uma VPS nova na Oracle. O andamento real está no README e no checklist. Na Oracle, os itens 1 e 3 já foram cumpridos (conta e budget `alerta-1-dolar`) e a VCN também já existe; **não recriar a conta**. Os itens 2 e 4–6 seguem pendentes e a trilha está em pausa. A Hostinger não é máquina zerada: já tem outros serviços e só pode ser reutilizada com decisão explícita do dono e backup externo verificável. As fases seguintes são desenho de referência e não começaram.

1. Criar conta Oracle Cloud (cartão; nunca cobra no free tier).
2. Criar instância ARM: `VM.Standard.A1.Flex`, 2 OCPU / 12 GB, Ubuntu 24.04.
3. Definir alerta de budget em $1.
4. Acesso por chave SSH (sem senha no chat). Testar com comando inofensivo (`hostname`).
5. Diagnóstico só-leitura: `/etc/os-release`, `nproc`, `free -h`, `df -h /`, `docker ps`,
   `ss -ltnp`, firewall, versão do Node.
6. Mostrar o que foi achado em linguagem simples e reconfirmar o plano.

### Fase 1 — Base da empresa (dias 1-3)

> **Revisão 28/12/2026 — Fase 1 não iniciada.** Os passos 7–14 são o roteiro original e só começam após a Fase 0 concluída e autorização específica para instalar. Os prazos são ilustrativos. A conexão da assinatura Gemini no passo 9 está em avaliação: o adapter precisa ser testado em pequena, sem prova de API, cota ou custo marginal zero. A meta de 6 meses e o teto de orçamento do passo 11 ainda não foram definidos pelo dono; a empresa não deve ser ativada para gastar. A descrição do negócio segue a estratégia de minerar ofertas e criar info apps low ticket originais, não um nicho fixo. O nome JeafShop está decidido.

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

> **Revisão 28/12/2026 — Fase 2 não iniciada.** Os passos 15–21 pressupõem auditoria da máquina, custos conhecidos e capacidade comprovada de memória, disco e portas, além de decisão sobre domínio e sobre os serviços já existentes na Hostinger. Instalação do CRM, conexão de WhatsApp, prospecção e anúncios só ocorrem com autorização, conta e número do dono, respeitando limites e políticas das plataformas. Sem domínio próprio, operar por IP/localhost + túnel é uma limitação provisória de validação, não solução profissional de longo prazo. Credenciais Gemini no CRM dependem de a assinatura permitir esse uso. O CRM padrão usa portas 80/443 e não deve disputar o proxy com Orbital/DSH; qualquer instalação exige desenho isolado e backup.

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

> **Revisão 28/12/2026 — Fase 3 não iniciada.** Os passos 22–26 são o desenho original. O modelo local na VPS não é presumido: depende de auditoria da folga real e de testes comparativos aprovados de qualidade, latência, memória e uso de GPU. O Colab é apenas laboratório experimental em avaliação, não peça aprovada nem backend garantido. “Absorve tarefas simples” e a tabela de prova são hipóteses: cada item só vale depois de executado e observado. A reinicialização do passo 25 exige autorização específica, backup verificado e janela segura para os serviços existentes.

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

> **Revisão 28/12/2026 — crescimento futuro, não iniciado.** Nod, DeskVoice e novos departamentos dependem de validação do negócio, receita, custos e aprovação. A migração do passo 30 para uma “VPS paga” está superada como premissa: a Hostinger já está contratada, com custo informado de R$ 1.067,88/ano, e é candidata em avaliação; a Oracle segue em pausa. Não há receita comprovada nem decisão de contratar máquina adicional.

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

> **Revisão 27/12/2026:** a linha “VPS (Oracle free)” vale só para a trilha Oracle, que não tem instância e está em pausa. A Hostinger já é paga pelo dono; o custo incremental do JeafShop pode ser zero, mas o valor em reais, o plano e o ciclo de cobrança desta conta precisam ser confirmados em fatura/hPanel. As demais linhas continuam como estimativas do desenho original, não como custos medidos.

> **Revisão 28/12/2026 — estimativas do desenho original, não custos medidos.** A assinatura Gemini já paga pelo dono não comprova uso por API/agentes nem custo marginal zero. Modelo local, Tavily, voz e demais serviços só entram no orçamento com custo e consumo medidos; o free tier Tavily (~1.000 buscas/mês) é estimativa original não reverificada. Domínio próprio é custo anual real se necessário para marca profissional e TLS: não há domínio JeafShop confirmado nem orçamento aprovado para registrá-lo. Tráfego pago fica adiado sem verba aprovada. Linha telefônica só faria sentido com DeskVoice em fase futura. Hostinger: valor informado pelo dono de R$ 1.067,88/ano com cobrança prevista em 27/05/2027 (equivalente gerencial de R$ 88,99/mês); plano, tributos e specs ainda sem auditoria, e quanto do custo já contratado é atribuível ao JeafShop permanece em aberto. Nenhuma receita comprovada.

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

> **Revisão 27/12/2026:** na primeira linha da tabela, “tentar outra região” está **superado** — a região home é imutável e não se deve recriar a conta (ver revisão da seção 2). As demais linhas seguem como riscos gerais do desenho; o risco de mexer em serviços alheios na Hostinger está descrito no README.
>
> **Revisão 28/12/2026:** “modelo local absorve tarefas simples” é hipótese não medida e não substitui automaticamente um motor aprovado. Depender de cota, API ou termos da assinatura Gemini, ou do runtime interativo do Google Colab, é risco não mitigado enquanto não houver teste e avaliação de uso compatível. O Colab não é backend garantido nem reduz o custo da Hostinger. Também são riscos abertos dados de crédito/API e segredos operacionais em tela ou histórico, gastos não aprovados, indisponibilidade e dependência de terceiros. Nada disso se resolve só com configuração de orçamento no Paperclip: exige prova antes de depender, limites explícitos e plano de contingência aprovado.