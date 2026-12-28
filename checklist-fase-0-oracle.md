# Checklist Fase 0 — trilha Oracle Cloud + acesso à VPS
# Empresa autônoma de Info Apps · elaborado em 24/12/2026 · status revisado em 28/12/2026

> **Status em 27/12/2026 — trilha Oracle em pausa.** O [README](README.md) é o status oficial. A decisão original de 24/12/2026 (Oracle como única trilha) está em revisão: a VPS Hostinger já contratada é candidata a servidor oficial, **mas ainda não foi aprovada pelo dono**. Nada foi instalado, limpo, desligado ou reconfigurado na Hostinger para o JeafShop, e não houve novas tentativas na Oracle.
>
> Este documento continua sendo a **trilha Oracle da Fase 0**, mantida para eventual retomada. As caixas abaixo distinguem o que já existe do que foi apenas planejado.

> **Atualização de status em 28/12/2026.** O [README](README.md) continua sendo a fonte oficial. O dono informou renovação automática da Hostinger de R$ 1.067,88/ano, com cobrança prevista em 27/05/2027; fatura e hPanel ainda não foram auditados. O nicho não é fixo: a estratégia é descobri-lo pelos sinais de mercado descritos na [estratégia de mineração de ofertas](estrategia-mineracao-ofertas.md). O motor de IA está em avaliação comparativa (Gemini, modelo local e outras opções em tarefas adequadas), não em escolha binária decidida. O Google Colab (“COLLAB”) é apenas opção experimental, somente com conta própria do dono, dentro dos termos e com autorização; não é servidor oficial nem motor aprovado. A trilha Oracle segue em pausa, sem instância e sem novas tentativas.

## Estado atual da trilha Oracle

### Já feito — somente provisionamento

- [x] Conta Oracle provisionada (`edufs41`), região home São Paulo `sa-saopaulo-1`, AD `KvCE:SA-SAOPAULO-1-AD-1`.
- [x] Budget `alerta-1-dolar` ativo: limite de US$ 1/mês, alerta em 90%.
- [x] VCN `vcn-jeafshop` criada, com subnet pública, Internet Gateway, rotas e security list liberando entrada TCP 22 (SSH).

### Ainda não feito

- [ ] Instância `VM.Standard.A1.Flex` de 2 OCPU ARM / 12 GB RAM, Ubuntu 24.04 aarch64. **Nenhuma instância foi iniciada.**
- [ ] IP público, acesso SSH e diagnóstico somente leitura (Parte C).
- [ ] Confirmar o endereço destinatário dos alertas do budget.
- [ ] Backup opcional da Parte B4.
- [ ] Escolher o servidor oficial e responder às perguntas da Parte D.

### O que está bloqueado e por quê

- As últimas tentativas de instância retornaram `Out of host capacity` e depois HTTP 429 `Too many requests for the tenant`. **Não repetir tentativas por conta própria enquanto a trilha estiver em pausa.**
- Não recriar a conta nem trocar a região: a região home é imutável. A recomendação atual é **manter** conta, budget e VCN como alternativa futura, sem apagar nada.
- Sem instância não há IP público, SSH nem máquina para rodar a Parte C.
- A Hostinger tem outro caminho de acesso (hPanel e console web; SSH direto do PC em timeout) e já contém serviços de outros projetos. Ela **não** é tratada por este checklist e não pode ser limpa nem reutilizada sem o "sim" explícito do dono e sem backup externo verificável do que importa.

---

## PARTE A — Na sua máquina local (preparação do acesso)

### A1. Gerar chave SSH (se ainda não tem)

```powershell
# Verificar se já existe uma chave:
Get-ChildItem "$env:USERPROFILE\.ssh" -ErrorAction SilentlyContinue

# Se não existir (id_ed25519 ou id_rsa), gerar SEM passphrase interativo problemático:
ssh-keygen -t ed25519 -C "vps-info-apps"
# Aceitar o padrão de caminho. Passphrase: pode deixar vazia ou usar uma (anote onde guardou).
```

Mostrar a chave pública para colar na VPS depois:
```powershell
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"
```

### A2. Anotar os dados que você vai precisar (num arquivo local, não no chat)

- [ ] IP público da instância
- [ ] Porta SSH (Oracle usa **22** por padrão; o "22022" do guia era de outro provedor, não da Hostinger)
- [ ] Usuário (no Ubuntu da Oracle costuma ser `ubuntu`)
- [ ] A chave pública de A1 (vai para a VPS, não é segredo)

---

## PARTE B — No site da Oracle Cloud (só você pode fazer)

### B1. Criar a conta — feito
- [x] Conta provisionada (`edufs41`), região home `sa-saopaulo-1` (AD `KvCE:SA-SAOPAULO-1-AD-1`). A região home é imutável.
- [x] Verificação de identidade exigida pela Oracle na abertura da conta (etapa já cumprida para a conta existir; não repetir). A Oracle pode exigir cartão na criação de recursos; **nunca registrar dados de cartão neste repositório**.
- [x] **IMPORTANTE**: alerta de budget ativado — ver B5.

### B2. Criar a instância ARM — não iniciada
- [ ] Menu: **Compute → Instances → Create Instance**
- [ ] Name: `empresa-infoapps`
- [ ] Image: **Ubuntu 24.04** (aarch64/ARM)
- [ ] Shape: **VM.Standard.A1.Flex**
  - [ ] OCPUs: **2**
  - [ ] Memory: **12 GB**
  - ⚠️ Se der "insufficient capacity": **não** trocar de região nem recriar a conta. A região home é imutável; o registro de 27/12/2026 é aguardar e manter a trilha em pausa. Um fallback de 1 OCPU / 6 GB seria inferior e não foi adotado.
- [ ] Boot volume: até 200 GB (usar ~47 GB é suficiente; não precisa de tudo)
- [ ] SSH keys: colar a chave pública de A1

### B3. Configurar a rede — VCN pronta; falta a instância
- [x] VCN `vcn-jeafshop` criada com subnet pública, Internet Gateway, rotas e security list liberando **entrada TCP 22** (SSH).
- [ ] Quando a instância existir: confirmar que ela recebeu **IP público** e, na Fase 2, liberar TCP 80/443 para o CRM via Caddy.
  - ⚠️ Lembrete do guia: portas de voz (DeskVoice, fase 4) exigem liberação no **painel/provedor**, não só no `ufw` da VM.
- [ ] Reservar **IP público estático** (Reserved Public IP) para a instância — se ela for reclamada por inatividade e recriada, o IP efêmero muda; com Reserved IP ele se mantém. Só faz sentido depois que houver instância.

### B4. (Opcional, recomendado) segunda VM de backup — só se a trilha Oracle for retomada
- [ ] Criar uma VM pequena sempre-ligada nas **2 VMs AMD free de 1 GB** — serve só
    para guardar backups (dump do banco + arquivos de segredos) fora da instância principal.
    A Oracle pode reclamar a instância ARM ociosa; a de backup é sua rede de segurança.
    (Ou fazer backup por download manual para o notebook — mais simples para começar.)
- [ ] Nada disso deve ser criado por conta própria: a trilha está em pausa e a Oracle permanece apenas como alternativa futura.

### B5. Alerta de orçamento (rede de segurança contra cobrança acidental) — feito
- [x] Budget `alerta-1-dolar` criado e ativo: limite **$1/mês** com alerta em 90%.
- [ ] Conferir se o endereço destinatário dos alertas é o e-mail certo (pendência menor, não bloqueia).
- [ ] Entender: você só paga se criar recursos **fora** do Always Free (ex.: IP público
    extra em OCI, block storage além de 200 GB, ou converter a conta para PAYG e criar
    VMs caras). Dentro do free tier, a fatura fica $0. O budget é uma rede de segurança, não uma cota gratuita.

### B6. Prova de vida da instância
- [ ] Instância em estado **RUNNING**
- [ ] Anotar o IP público (ele é o "IP" do checklist A2)

---

## PARTE C — Primeiro acesso e diagnóstico (na VPS, via SSH)

> Rodar do terminal local. Substituir `<IP>` e `<porta>` pelos valores de A2.
> O usuário no Ubuntu da Oracle normalmente é `ubuntu`.
> **Só se aplica à instância Oracle**, que ainda não existe. Na Hostinger o acesso prático tem sido pelo console web do hPanel, e este bloco precisaria ser adaptado à via aprovada.

### C1. Testar o acesso com comando inofensivo
```powershell
ssh -p <porta> ubuntu@<IP> hostname
# Deve responder com o nome da máquina. Se pedir senha em vez de usar a chave:
#   a chave não entrou (B2) ou está no usuário errado.
```

### C2. Criar atalho local (para não digitar IP/porta toda hora)
```powershell
# Adicionar ao arquivo ~/.ssh/config (criar se não existe):
#   Host oracle-jeafshop
#     Hostname <IP>
#     User ubuntu
#     Port <porta>
#     IdentityFile ~/.ssh/id_ed25519
# Testar:
ssh oracle-jeafshop hostname
```

### C3. Diagnóstico — SÓ LEITURA (não muda nada na máquina)
Rodar na VPS e mostrar o resultado em linguagem simples:
```bash
cat /etc/os-release          # sistema (esperado: Ubuntu 24.04)
nproc                        # núcleos (esperado: 2)
free -h                      # memória (esperado: ~12 GB total)
df -h /                      # disco (esperado: ~47 GB)
docker ps 2>/dev/null || echo "sem Docker ainda"
ss -ltnp 2>/dev/null | head  # portas em uso
node --version 2>/dev/null || echo "sem Node ainda"
command -v nvm && nvm --version || echo "sem nvm"
ufw status 2>/dev/null       # firewall ativo?
```

**Esperado numa VPS nova**: Ubuntu 24.04, 2 núcleos, ~12 GB RAM, sem Docker, sem Node.
Se aparecer outro serviço rodando (docker, nginx, caddy...): **parar e perguntar** —
não é o que este plano espera numa máquina zerada.

### C4. Anotar o resultado do diagnóstico
- [ ] Sistema: ________________
- [ ] Núcleos: ____ · RAM livre: ____ · Disco livre: ____
- [ ] Serviços em execução: ________________
- [ ] Node/nvm: ________________

---

## PARTE D — Decisões pendentes antes da Fase 1 (perguntas para o dono)

### D0. Infraestrutura — bloqueiam a Fase 0 hoje

- [ ] **Servidor oficial:** adotamos a Hostinger como servidor oficial do JeafShop e pausamos as tentativas na Oracle? *(Recomendação ainda não aceita formalmente. A conta, o budget e a VCN Oracle continuam intactos como alternativa futura.)*
- [ ] **Serviços que já existem na Hostinger:** o site Orbital Automação (`/consultoria/`) e os containers antigos podem sair da VPS, ou precisam permanecer/migrar? Se precisarem ficar, onde e como? *(A migração concluída do DSH não responde isso e não autoriza limpar a VPS.)*
- [ ] **Custo real da Hostinger:** confirmar em fatura/hPanel o plano, o valor em reais e o ciclo de cobrança, para saber se o custo incremental do JeafShop é mesmo zero. Specs atuais (vCPU, RAM, disco livre, sistema) também precisam ser reconfirmados antes de instalar. *(Nunca colar dados de pagamento ou credenciais no chat nem no repositório.)*

### D1. Negócio, escopo e orçamento de IA

1. **Domínio**: você tem um domínio onde consegue criar subdomínios (`crm.seudominio.com`)?
   → Sem ele, operamos pelo IP + túnel SSH (funciona, mas menos profissional para anúncios).
2. **Meta da empresa**: em 6 meses, que número define sucesso? (clientes, faturamento,
   apps lançados) → vira a meta do Paperclip na Fase 1.
3. **O que vende e para quem?** → vira a descrição da empresa e o tom dos agentes.
4. **Qual IA você quer como motor dos agentes**: Gemini (assinatura que você tem) ou
   modelo local? → Fase 1 valida o adapter `gemini_local` em pequena antes de depender.
   *(Pergunta do desenho original, mantida como registro. Ver atualização de 28/12/2026 no topo: a escolha não é binária nem foi decidida; o motor está em avaliação comparativa em tarefas reais, incluindo outras opções adequadas.)*
5. **Teto de orçamento de IA por mês**: quanto você aceita que os agentes gastem
   (ou, com assinatura Gemini, qual é o limite de uso que você quer respeitar)?

---

## Fim da Fase 0 — critérios de conclusão

### Critérios atuais — válidos para qualquer trilha aprovada

- [ ] Decisão explícita do dono registrada: Hostinger adotada como servidor oficial **ou** trilha Oracle retomada.
- [ ] Se Hostinger: custo/plano confirmados em fatura/hPanel e destino do site Orbital Automação e dos containers antigos definido pelo dono.
- [ ] Acesso administrativo funcionando pela via aprovada (SSH por chave na Oracle; na Hostinger, SSH ou console web do hPanel).
- [ ] Diagnóstico só-leitura executado e anotado. Na Oracle, usar C3/C4. Na Hostinger, adaptar ao console web: conferir sistema, CPU, memória livre, disco livre, containers e serviços ativos, **sem instalar, parar ou remover nada**.
- [ ] Perguntas de negócio e orçamento de IA (D1) respondidas pelo dono.

### Critérios específicos da trilha Oracle — somente se ela for retomada

- [x] Conta Oracle criada com budget de $1 configurado
- [ ] Instância ARM 2 OCPU / 12 GB RUNNING com IP público
- [ ] Acesso SSH por chave funcionando (com atalho local)
- [ ] Diagnóstico só-leitura executado e anotado (C4)

**Quando os critérios atuais estiverem marcados, a Fase 0 termina e a Fase 1 (Paperclip + empresa no Paperclip) pode começar.** Os critérios Oracle só valem se o dono decidir retomar essa trilha. O plano completo está em `plano-empresa-autonoma-info-apps.md`.