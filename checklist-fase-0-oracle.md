# Checklist Fase 0 — Oracle Cloud + acesso à VPS
# Empresa autônoma de Info Apps · elaborados em 24/12/2026
# Marque com [x] conforme executar. Nada aqui cobra dinheiro desde que você fique
# dentro dos limites do Always Free (ver alerta da seção 4).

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
- [ ] Porta SSH (Oracle usa **22** por padrão; o "22022" do guia era da HostGator)
- [ ] Usuário (no Ubuntu da Oracle costuma ser `ubuntu`)
- [ ] A chave pública de A1 (vai para a VPS, não é segredo)

---

## PARTE B — No site da Oracle Cloud (só você pode fazer)

### B1. Criar a conta
- [ ] Acessar https://cloud.oracle.com e criar conta (região: escolher a mais próxima, ex. `sa-saopaulo-1`)
- [ ] Inserir cartão de crédito (verificação de identidade — **não cobra nada no Always Free**)
- [ ] **IMPORTANTE**: ativar o alerta de budget (seção B5)

### B2. Criar a instância ARM
- [ ] Menu: **Compute → Instances → Create Instance**
- [ ] Name: `empresa-infoapps`
- [ ] Image: **Ubuntu 24.04** (aarch64/ARM)
- [ ] Shape: **VM.Standard.A1.Flex**
  - [ ] OCPUs: **2**
  - [ ] Memory: **12 GB**
  - ⚠️ Se der "insufficient capacity": tentar em **outra região** ou aguardar dias
    (a Oracle é conhecida por esconder capacidade ARM do free tier)
- [ ] Boot volume: até 200 GB (usar ~47 GB é suficiente; não precisa de tudo)
- [ ] SSH keys: colar a chave pública de A1

### B3. Configurar a rede (crítico para o stack)
- [ ] A instância precisa de **subpod público com IP público**:
  - VCN criada automaticamente pelo assistente, ou manualmente
  - **Security List/NSG**: liberar **entrada TCP 22** (SSH) e depois, na Fase 2,
    TCP 80/443 (CRM via Caddy)
  - ⚠️ Lembrete do guia: portas de voz (DeskVoice, fase 4) exigem liberação no
    **painel/provedor**, não só no `ufw` da VM
- [ ] Reservar **IP público estático** (Reserved Public IP) — se a instância for
    reclamada por inatividade e recriada, o IP muda; com Reserved IP ele se mantém

### B4. (Opcional, recomendado) segunda VM de backup
- [ ] Criar uma VM pequena sempre-ligada nas **2 VMs AMD free de 1 GB** — serve só
    para guardar backups (dump do banco + arquivos de segredos) fora da instância principal.
    A Oracle pode reclamar a instância ARM ociosa; a de backup é sua rede de segurança.
    (Ou fazer backup por download manual para o notebook — mais simples para começar.)

### B5. Alerta de orçamento (rede de segurança contra cobrança acidental)
- [ ] Billing → Budgets: criar budget com limite **$1/mês** e alerta em 90%
- [ ] Entender: você só paga se criar recursos **fora** do Always Free (ex.: IP público
    extra em OCI, block storage além de 200 GB, ou converter a conta para PAYG e criar
    VMs caras). Dentro do free tier, a fatura fica $0.

### B6. Prova de vida da instância
- [ ] Instância em estado **RUNNING**
- [ ] Anotar o IP público (ele é o "IP" do checklist A2)

---

## PARTE C — Primeiro acesso e diagnóstico (na VPS, via SSH)

> Rodar do terminal local. Substituir `<IP>` e `<porta>` pelos valores de A2.
> O usuário no Ubuntu da Oracle normalmente é `ubuntu`.

### C1. Testar o acesso com comando inofensivo
```powershell
ssh -p <porta> ubuntu@<IP> hostname
# Deve responder com o nome da máquina. Se pedir senha em vez de usar a chave:
#   a chave não entrou (B2) ou está no usuário errado.
```

### C2. Criar atalho local (para não digitar IP/porta toda hora)
```powershell
# Adicionar ao arquivo ~/.ssh/config (criar se não existe):
#   Host hg-vps
#     Hostname <IP>
#     User ubuntu
#     Port <porta>
#     IdentityFile ~/.ssh/id_ed25519
# Testar:
ssh hg-vps hostname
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

1. **Domínio**: você tem um domínio onde consegue criar subdomínios (`crm.seudominio.com`)?
   → Sem ele, operamos pelo IP + túnel SSH (funciona, mas menos profissional para anúncios).
2. **Meta da empresa**: em 6 meses, que número define sucesso? (clientes, faturamento,
   apps lançados) → vira a meta do Paperclip na Fase 1.
3. **O que vende e para quem?** → vira a descrição da empresa e o tom dos agentes.
4. **Qual IA você quer como motor dos agentes**: Gemini (assinatura que você tem) ou
   modelo local? → Fase 1 valida o adapter `gemini_local` em pequena antes de depender.
5. **Teto de orçamento de IA por mês**: quanto você aceita que os agentes gastem
   (ou, com assinatura Gemini, qual é o limite de uso que você quer respeitar)?

---

## Fim da Fase 0 — critérios de conclusão

- [ ] Conta Oracle criada com budget de $1 configurado
- [ ] Instância ARM 2 OCPU / 12 GB RUNNING com IP público
- [ ] Acesso SSH por chave funcionando (com atalho local)
- [ ] Diagnóstico só-leitura executado e anotado (C4)
- [ ] 5 perguntas de D respondidas pelo dono

**Quando tudo isso estiver marcado, a Fase 1 (Paperclip + empresa no Paperclip) pode começar.**
O plano completo está em `plano-empresa-autonoma-info-apps.md`.