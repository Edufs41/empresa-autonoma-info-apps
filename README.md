# Empresa Autônoma de Info Apps — JeafShop

Projeto de uma **empresa autônoma operada por agentes de IA** vendendo
**info apps** (produtos digitais: cursos, apps, materiais, comunidades).

- **Negócio**: minerar ofertas com sinais de venda validados, criar info apps low ticket originais, publicar o site, hospedar e vender, com marca sem rosto e atuação internacional. O nicho não é fixado de antemão: os agentes o descobrem por buscas e análise. Ver [`estrategia-mineracao-ofertas.md`](estrategia-mineracao-ofertas.md)
- **Motor de IA**: **em avaliação**. A assinatura Gemini existente é a candidata principal, mas o dono determinou testar as opções disponíveis, inclusive modelos locais para tarefas adequadas, antes de criar dependência. Nenhum teste de automação foi concluído
- **Stack inicial**: Paperclip (direção) + DeskcommCRM (funil, WhatsApp, prospecção); DeskVoice, Nod e OpenBot adiados
- **Servidor oficial**: ainda **não definido**. A Oracle Always Free não tem instância iniciada; a VPS Hostinger já contratada é a candidata recomendada, mas depende de um "sim" explícito do dono
- **Orçamento**: sem receita, prioridade para os recursos já contratados; nenhum gasto novo será assumido sem necessidade concreta, valor apresentado e teto aprovado
- **Escritório profissional**: 10 departamentos mapeados; começar com 4 cargos (Diretor, Planejador, Operador do CRM, Atendente)

## Status — atualizado em 28/12/2026

A **Fase 0 ainda não terminou** e a **Fase 1 não começou**. Nada foi instalado, removido, desligado ou reconfigurado na Hostinger para o JeafShop.

### Estratégia de negócio — definida pelo dono em 27/12/2026

- O nicho será descoberto pelos próprios agentes por meio de buscas e análise de ofertas que já dão sinais de venda, não limitado ao Brasil. O agente deve **minerar, criar, subir o site, hospedar e vender** info apps low ticket.
- **Rotas de mercado**: Brasil → Europa (EUR/GBP) e mercados em dólar; Europa → EUA (USD); EUA → Europa (EUR/GBP).
- O produto é um **low ticket original baseado na oportunidade validada**, com site próprio, operação remota e **marca sem rosto**. Oferta validada na origem é evidência a investigar, não garantia de venda no destino; a adaptação exige checagem de demanda, direitos, custos e regras locais.
- **Orçamento adiado conscientemente** para quando houver necessidade concreta. Nada de anúncios pagos, APIs pagas, domínio novo ou upgrade será contratado antes de apresentar custo, benefício esperado e limite de gasto.
- Os detalhes, critérios de evidência e perguntas ainda abertas estão em [`estrategia-mineracao-ofertas.md`](estrategia-mineracao-ofertas.md).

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

### Google Colab (“COLLAB”) — opção em avaliação para experimentos

- O dono perguntou se seria possível rodar o Colab dentro da VPS para suprir o motor de IA e apresentou um print do uso. **O print mostra um notebook no Google Colab com uma GPU NVIDIA L4 visível e ociosa (23.034 MiB). Essa GPU pertence ao ambiente remoto do Google, não à VPS Hostinger.** Abrir um notebook pelo navegador, inclusive a partir de um terminal da VPS, não instala GPU nem modelo de IA na VPS.
- No mesmo print, o instalador do Ollama anunciou `Install complete` e a API em `127.0.0.1:11434`, mas avisou `systemd is not running`; em seguida, os comandos `ollama` não conseguiram conectar ao servidor. Isso documenta uma **tentativa de preparação**, não uma inferência funcionando. A causa exata da falha de conexão não foi diagnosticada; o ambiente é de notebook e não tem o systemd de um servidor Linux tradicional.
- O Colab pode ser explorado como **laboratório remoto** para testar modelos abertos, inclusive com a GPU L4, desde que a conta seja do dono e o uso pretendido esteja de acordo com os termos. A disponibilidade, a cota e o prazo não são garantidos; a própria FAQ informa que notebooks podem expirar e restringe serviços web não ligados à computação interativa. Os termos também vedam compartilhar acesso à conta ou fornecer acesso ao Colab a terceiros. Usar um runtime interativo como backend permanente dos agentes é uma hipótese **não validada**.
- Portanto, hoje o Colab é apenas **possibilidade em avaliação**: não é o servidor oficial, não é o motor escolhido, não é API de produção aprovada e não reduz o custo da Hostinger. Um teste pequeno e específico, sem dados de clientes e sem instalar nada na VPS, precisa de autorização do dono. Qualquer contratação ou upgrade também precisa de necessidade demonstrada e aprovação.

### Hostinger (VPS existente) — candidata, aguardando "sim" explícito

- Já é contratada pelo dono e está em uso por outros projetos. **O dono informou em 27/12/2026:** próxima renovação automática de **R$ 1.067,88 por 1 ano**, com cobrança prevista em **27/05/2027**. O equivalente gerencial é **R$ 88,99/mês** (R$ 1.067,88 ÷ 12), embora o pagamento seja anual. Valor informado pelo dono; plano, impostos e specs atuais ainda não foram conferidos em auditoria.
- Usar capacidade já contratada pode ter custo incremental zero, mas a VPS **não é gratuita**: a renovação é um custo real e recorrente. O valor deve entrar no acompanhamento financeiro da empresa quando houver receita; o caixa só sai na renovação.
- Diagnóstico anterior: a VPS responde em HTTP/HTTPS, mas o SSH direto do PC ficou em timeout; o acesso prático tem sido pelo hPanel e pelo console web. Specs relatados antes (KVM 2, 2 vCPU, 8 GB RAM, ~100 GB NVMe, Ubuntu 26.04) são **evidência histórica a reconfirmar**, não medição atual. Em tese, 8 GB comportam o stack inicial sem modelo local, conforme as estimativas do plano; isso ainda não foi verificado na máquina.
- A máquina tem serviços que **não são do JeafShop**: site Orbital Automação em `/consultoria/`, página DSH Drive Connector, o DSH e indícios de containers antigos de projetos anteriores, com backup pré-DeepSeek. A situação atual desses containers não foi reconferida.
- O dono perguntou se o Orbital Automação pode permanecer na VPS. **Recomendação técnica:** preservar o site e instalar o JeafShop ao lado, sem reinstalar o sistema operacional, se a auditoria confirmar que há folga de memória, disco, portas e proxy. A viabilidade ainda não foi medida; a pergunta não é autorização de reuso.
- **Nada será apagado, desligado, migrado ou alterado nessa VPS** antes de decisão explícita do dono e de haver backup externo verificável do que importa.

### Decisões e informações ainda pendentes

1. **Posso registrar a Hostinger como servidor oficial do JeafShop, manter a Oracle em pausa sem novas tentativas e iniciar apenas um diagnóstico somente leitura?** O diagnóstico não instala, não para e não apaga nada; serve para medir recursos e mapear Orbital, DSH, proxy e containers antes de propor qualquer mudança. (Recomendação, ainda não aceita formalmente.)
2. **Serviços existentes:** o Orbital Automação deve permanecer, se possível. Os containers antigos ainda não têm destino definido: não há autorização para removê-los. Depois do inventário, as opções serão apresentadas ao dono.
3. **Domínio próprio:** o dono perguntou o que é; ainda não informou se já possui um domínio registrado para a JeafShop.
4. **Meta mensurável de 6 meses:** ainda não definida. O motor de IA está em avaliação; o teto de gasto fica para quando houver uma necessidade concreta.
5. **Colab:** confirmar se o ambiente do print é conta do dono e se o interesse é apenas testá-lo como laboratório. O teste não foi executado nesta etapa; nada foi instalado na VPS ou no Colab por esta documentação.

Enquanto não houver um "sim" explícito para a Hostinger, ela não será limpa nem reutilizada para instalar nada, e a Oracle permanece sem novas tentativas.

## Fases

| Fase | Descrição | Status |
|---|---|---|
| 0 | Infraestrutura + acesso à VPS + diagnóstico | 🔄 Em andamento. DSH migrado para o desktop conforme o dono e corroborado pela importação das sessões. Hostinger em avaliação, com custo de renovação informado. Oracle provisionada apenas até budget e VCN, **sem instância iniciada**. Colab é só opção em avaliação para experimentos. Aguardando "sim" explícito para oficializar a Hostinger e autorizar diagnóstico somente leitura |
| 1 | Paperclip + empresa + 4 cargos + meta + orçamento | ⏳ Aguarda a definição do servidor oficial e as decisões pendentes |
| 2 | DeskcommCRM + WhatsApp + funil + rastreio de anúncios | ⏳ |
| 3 | Modelo local + rotinas de autonomia + prova final | ⏳ Testes comparativos de IA são pré-requisito; nenhum modelo será instalado na VPS sem auditoria de recursos e aprovação |
| 4 | Crescimento (Nod, DeskVoice, migração para VPS paga) | ⏳ |

## Documentos

| Arquivo | O que é |
|---|---|
| [`plano-empresa-autonoma-info-apps.md`](plano-empresa-autonoma-info-apps.md) | Plano completo elaborado em 24/12/2026: stacks, 10 departamentos, fases, custos, riscos e fatos verificados. O desenho geral continua válido; servidor, orçamento e motor de IA estão em revisão — ver o status acima |
| [`estrategia-mineracao-ofertas.md`](estrategia-mineracao-ofertas.md) | Tese de negócio registrada em 27/12/2026: nicho descoberto por evidências, arbitragem internacional de ofertas low ticket, critérios de validação, economia e testes de IA |
| [`checklist-fase-0-oracle.md`](checklist-fase-0-oracle.md) | Trilha Oracle da Fase 0: o que já foi feito, o que falta, perguntas ao dono e registro da pausa. Mantido para eventual retomada; não é mais o único caminho possível |

## Como usar com uma IA de terminal

Leia primeiro o status oficial, o plano e a estratégia de negócio:

```
Leia o README.md (status atual), depois o plano-empresa-autonoma-info-apps.md, a estrategia-mineracao-ofertas.md e siga as regras de conduta da seção 1 do plano.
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
7. Nenhum gasto novo sem necessidade demonstrada, valor e teto aprovados; oferta validada na origem não é venda garantida no destino, e produto original não se confunde com cópia de marca, conteúdo ou depoimento alheio

## Licença

Uso pessoal. As ferramentas do stack têm suas próprias licenças:
Paperclip (MIT), DeskcommCRM (MIT), OpenBot (**PolyForm Noncommercial** — por isso está fora do projeto).
