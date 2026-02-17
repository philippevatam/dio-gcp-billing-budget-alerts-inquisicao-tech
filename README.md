# Desafio DIO — Definição de Orçamento e Alertas de Billing na Google Cloud Platform (GCP)

Este repositório documenta um cenário **fictício** de configuração de **Orçamento (Budget)** e **Alertas** no Billing da GCP, com foco em evitar custos inesperados causados por recursos que costumam “morder forte”: **Compute Engine (VMs)** e **GKE (clusters/node pools)**.

> Projeto/empresa fictícia: **inquisicao_tech**

---

## 🎯 Objetivo do desafio
Criar alertas e controle de orçamento no painel de faturamento da GCP e registrar no GitHub:
- prints (screenshots) das configurações
- principais pontos considerados e rotina de acompanhamento

---

## 🧠 Por que isso importa (pontos de atenção)
Custos na GCP geralmente “explodem” por:
- **VMs ligadas sem uso** (principalmente máquinas maiores, discos e IPs)
- **clusters GKE esquecidos** (nós + autoscaling + workloads rodando 24/7)
- **escalonamento automático** aumentando recursos sem alguém perceber
- **ambientes temporários** (POC, UAT, testes) que ficam para trás

A estratégia aqui é simples:
1. Definir um orçamento mensal
2. Configurar alertas por **percentual** e por **previsão (forecast)**
3. Criar uma rotina com **datas/horários** para revisão e limpeza
4. Evitar “alerta infinito” (spam) com thresholds bem pensados

---

## 💰 Orçamento fictício definido
- Orçamento mensal: **USD 200 / mês**
- Período: **Mensal**
- Objetivo: manter custo previsível e identificar gastos anormais cedo

---

## 🚨 Regras de alerta (thresholds)
Configuração recomendada para evitar “spam” e ainda reagir cedo:

- **50% (USD 100)** → alerta de atenção  
  Ação: revisar VMs e clusters (o que está ligado e por quê)

- **80% (USD 160)** → alerta de risco  
  Ação: congelar criação de recursos não essenciais e reduzir escalas

- **90% (USD 180)** → alerta crítico  
  Ação: desligar ambientes de teste/temporários e reduzir node pools

- **100% (USD 200)** → estouro  
  Ação: modo “incidente”: cortar o que não é crítico e revisar a causa raiz

### Forecast (previsão)
- **90% forecasted** → se a previsão do mês indica estouro, agir antes do fim do mês  
  Ação: revisar rapidamente GKE + VMs e identificar “vilões” no Billing Reports

---

## ⏰ Rotina de acompanhamento (datas e horários)
Rotina fictícia sugerida (o que importa aqui é ter cadência):

- **Diário — 09:00**  
  Billing → Reports: verificar consumo do dia anterior e variações

- **Segunda e Quinta — 09:30**  
  Revisão de recursos caros:
  - Compute Engine: VMs ligadas, discos grandes, IPs externos
  - GKE: clusters ativos, node pools, autoscaling e workloads

- **Sexta — 16:30 (fechamento semanal)**  
  “Limpeza”:
  - deletar ambientes temporários (dev/uat/poc)
  - validar se clusters de teste foram removidos
  - confirmar tendência (forecast) do mês

---

## 🔍 Checklist de revisão rápida (VMs e GKE)
### Compute Engine (VMs)
- VMs “grandes” ligadas sem justificativa
- discos persistentes enormes (mesmo com VM desligada)
- IP externo reservado sem necessidade

### GKE (clusters)
- clusters de teste esquecidos
- node pools com escala alta sem demanda
- autoscaling agressivo sem limite
- workloads rodando 24/7 em ambiente que deveria ser temporário

---

## ✅ Conclusão
O objetivo não é “só criar um budget”, e sim criar um **sistema de alerta + disciplina operacional** para evitar custos inesperados — especialmente com instâncias e clusters que podem ficar ligados e gerar cobrança contínua.


