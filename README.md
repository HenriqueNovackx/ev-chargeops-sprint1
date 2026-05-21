1. Descrição do Problema e ContextoA GoodWe, em parceria com o FIAP Energy Innovation Lab, opera um carregador de veículos elétricos (modelo HCA G2) instalado no estacionamento L1. O desafio é que infraestruturas de recarga compartilhadas — em condomínios residenciais, edifícios corporativos e campus universitários — não dispõem de mecanismos integrados para estruturar sessões por usuário, calcular consumo individual, aplicar rateio justo e oferecer experiência digital clara.A pergunta-chave: como transformar dados de recarga (duração, energia entregue, horário, frequência) em inteligência operacional que viabilize rateio transparente e personalização por perfil?2. Frente 1 — Contexto e Problema2.1 O que são infraestruturas compartilhadas e seus desafiosInfraestruturas compartilhadas são pontos de recarga instalados em áreas comuns (condomínios, edifícios corporativos, campus) onde múltiplos usuários utilizam o mesmo conjunto de carregadores. Diferente do uso residencial privado, aqui existe necessidade crítica de :
Identificar quem carregou
Medir quanto consumiu
Ratear energia de forma justa
Desafios operacionais identificados:
Falta de transparência: sem histórico estruturado, rateio é estimado ou "dividir igualmente"
Rateio ineficiente: divisão igualitária ignora diferenças reais de consumo
Sem base de dados: dados de sessão ficam no carregador ou perdidos
Experiência do usuário: sem feedback digital em tempo real sobre gasto
2.2 Fluxo técnico de uma sessão de recargaTimeline: Conexão → Autenticação (RFID, app) → Negociação de potência → Entrega de energia → Desconexão → Cálculo.Dados gerados automaticamente:
Identificação: qual usuário, timestamp início/fim
Energia: kWh entregue (medidor integrado)
Tempo: duração em minutos, horário de início/fim
Contexto: potência média (kW), pico de potência, períodos de ociosidade
Captura: via protocolo RS-485 (Modbus), WiFi ou comunicação com cloud (GoodWe SEMS).2.3 Análise de Mercado (Opção A Escolhida)Wallbox Pulsar Plus
Problema: recarga inteligente em residência privada com otimização solar
Funcionalidades: integração WiFi, app, agendamento, HEMS
Modelo de negócio: venda hardware (~€700) + serviços cloud opcionais
Limitações: não foi projetada para compartilhamento, sem mecanismo multi-usuário nativo, foco smart home
Veredito: inadequada para cenário compartilhado
ChargePoint
Problema: infraestrutura pública/compartilhada com gestão centralizada
Funcionalidades: roaming networks, analytics, demand response, integração múltiplos EVs
Modelo de negócio: SaaS + receita de recarga (pay-per-use)
Limitações: foco em transações monetárias públicas, não rateio condominial, complexo para cenários privados pequenos
Veredito: prova de conceito de cloud + analytics, mas inadequada para rateio interno
Neocharge
Problema: agregação de múltiplos carregadores com telemetria e histórico
Funcionalidades: compatibilidade 90%+ EVs norte-americanos, monitoramento solar, economia estimada
Modelo de negócio: SaaS, integração de hardware existente
Limitações: foco em economia pessoal, sem suporte multi-usuário em mesmo ponto, comunidade EUA
Veredito: agregador inteligente, não resolve rateio em infraestrutura
Análise própria: nenhuma é end-to-end para recarga compartilhada com rateio. EV ChargeOps preenche esse vácuo: plataforma multiusuário + rateio transparente + IA estrutural.2.4 Dados Públicos Brasileiros (Opção C Escolhida)Crescimento da frota elétrica:
2025: 223.912 emplacamentos (crescimento 26% YoY)
Eletrificados leves: 15% de participação em jan/2026
Crescimento elétricos puros: 272% (abr 2025 → abr 2026)
Frota total estimada: ~500k+ EVs circulando em 2026
Infraestrutura:
Pontos cadastrados no Brasil: ANEEL mantém registry centralizado
Open Charge Map: ~2k pontos mapeados comunidade
Distribuição: concentrada em SP, MG, RJ, DF
Implicação: mercado em explosão. Demanda por rateio e gestão compartilhada cresce com penetração em condomínios. Janela de oportunidade: 2026-2027.3. Frente 2 — Base Regulatória e Técnica3.1 Regulação ANEEL RN 1.000/2021Art. 73-A:
Exploração comercial: preços negociados livremente
Comunicação prévia à distribuidora obrigatória
Equipamento deve suportar protocolo aberto se não-exclusivo de uso privado
Implicação para EV ChargeOps: plataforma pode operar como SaaS e cobrar pela gestão. Carregador deve aceitar padrões abertos. GoodWe HCA G2 suporta Modbus (padrão aberto) e Wi-Fi/LAN — está em conformidade.3.2 API GoodWe SEMS (Opção B Escolhida)Endpoints principais:
/api/v1/station/list: lista carregadores
/api/v1/station/data: dados em tempo real (status, potência, energia acumulada)
/api/v1/history: histórico de sessões (parcialmente documentado)
Autenticação: API key + JWT token
Formato: JSON
Limitações: documentação escassa, rate limits não públicos, sessões não consolidadasEstratégia: polling a cada 15 min, armazenamento em DB local, algoritmos de detecção de sessão (mudança de potência).3.3 APIs Complementares (Opção C Escolhida)Open Charge Map
Dados: estações públicas com avaliações
Caso de uso: densidade de concorrentes, decisões de expansão
Google Places evChargeOptions
Dados: disponibilidade de vagas com carregador
Caso de uso: informar usuários sobre vagas livres
ANEEL Open Data
Dados: tarifas, bandeiras tarifárias
Caso de uso: rateio dinâmico (custo variável por horário)
4. Frente 3 — Arquitetura e IA4.1 Camadas da Plataforma
Física: carregador HCA G2
Conectividade: rede Wi-Fi/LAN, RFID, Modbus (RS-485)
Aplicação: Backend (FastAPI), DB (PostgreSQL), Módulo IA (scikit-learn)
Apresentação: Dashboard gestor (React Web), App morador (React Native)
4.2 Fluxo de Dados da Sessão à FaturamarkdownCarregador HCA G2
    ↓ (RS-485, WiFi)
SEMS Portal API GoodWe
    ↓ (polling 15 min)
EV ChargeOps Backend
    ├─→ Validação & captura sessão
    ├─→ Clustering: identificar perfil usuário
    ├─→ Rateio: aplicar regra ativa
    ├─→ Acúmulo: somar período mensal
    ├─→ Faturação: gerar invoice
    └─→ DB PostgreSQL
        ↓
API REST / Dashboard Web + App MoradorOnde a IA entra: clustering de perfis (K-Means), previsão de consumo (regressão), detecção de anomalias (Isolation Forest).4.3 Esquema de Dados (Opção C Escolhida)Entidades:
User: id, nome, email, apartamento, role (morador/gestor/admin)
ChargingPoint: id, modelo, localização, potência_max_kW, goodwe_id, building_id
ChargingSession: id, charger_id, user_id, start_time, end_time, duration_minutes, energy_delivered_kWh, avg_power_kW, max_power_kW, status
Building: id, nome, cnpj, tarifa_media_kwh, rateio_rule_id
RatioRule: id, nome, variáveis (JSON), versão, ativa_desde
Invoice: id, user_id, building_id, período, kwh_consumido, valor_r$, status
Exemplo simulado:json12345{
  "user": {"id": "u1", "nome": "João", "apartamento": "402"},
  "session": {"id": "s1", "energy_kwh": 12.5, "duration_minutes": 150, "avg_power_kw": 5.0},
  "invoice": {"id": "inv_u1_2026_05", "kwh_consumido": 45.3, "valor_r$": 33.98}
}4.4 Papel da IA (Opção B Escolhida)Clustering para Perfis de Uso (central)
Problema: "Quem são meus usuários?"
Técnica: K-Means agrupa usuários por padrão (horário, energia, duração)
Clusters: "Noite Longa", "Pico Vespertino", "Uso Ocasional", "Madrugada Rápida"
Impacto: personaliza rateio (ex: usuário "Noite Longa" não sofre surcharge de pico)
Dados necessários: histórico mínimo 4 semanas por usuário
Abordagens complementares:
Regressão: previsão de consumo futuro
Anomalias: detecção de fraude ou mau funcionamento
Justificativa: rateio justo exige compreender perfis. Clustering fornece base comportamental para regras personalizadas.5. Modelo de Rateio Proposto5.1 Estrutura: Rateio HíbridoFórmula:markdowncusto_usuario = (energia_base_r$ × peso_energia)
              + (taxa_fixa_r$ × proporcao_dias_ativos)
              + (ajuste_pico_r$ × peso_horario)
              − (desconto_perfil_r$)Variáveis:
energia_base_r$: kWh consumido × tarifa média
peso_energia: 0,60 (60% do custo, proporcional ao consumo)
taxa_fixa_r$: rateio de infraestrutura (ex: R$ 15/mês)
proporcao_dias_ativos: % dias do mês em que usuário usou carregador
ajuste_pico: 10% surcharge se >50% sessões em horário pico (6h-21h)
desconto_perfil: −5% se cluster "Uso Ocasional"
5.2 Casos ExcepcionaisSessão interrompida:
Se <50% duração prevista: cobra somente energia entregue
Se >50%: cobra energia + reembolso 50% taxa fixa
Usuário sem sessões no mês:
Isento de taxa fixa naquele período
Dois veículos mesma unidade:
Cria dois usuários distintos, sessões independentes
Possível fatura conjunta (campo billing_group)
5.3 Exemplo PráticoCenário: Condomínio 20 unidades, fatura mensal R$ 450 (30 kWh × R$ 15).Consumo:
João (apto 402): 8 kWh, 10 sessões noturnas → cluster "Noite Longa"
Maria (apto 501): 5 kWh, 3 sessões diurnas → cluster "Pico Vespertino"
Outros: 17 kWh
Cálculo João:markdowncusto_base = 8 × 15 = R$ 120
taxa_fixa_prop = 15 × (10/30) = R$ 5
desconto_horario = 120 × 0,20 = R$ 24 (noturno)
ajuste_pico = 0% (sem sessão diurna)
desconto_perfil = (120 + 5 - 24) × (-0,05) = −R$ 5,05
TOTAL JOÃO ≈ R$ 95,95Cálculo Maria:markdowncusto_base = 5 × 15 = R$ 75
taxa_fixa_prop = 15 × (3/30) = R$ 1,50
ajuste_pico = 75 × 0,10 = R$ 7,50 (surcharge pico)
desconto_perfil = 0% (perfil médio)
TOTAL MARIA ≈ R$ 84,006. Plano para Sprint 26.1 Entregáveis
Backend REST API (FastAPI + PostgreSQL): CRUD sessões, usuários, invoices; endpoints clustering e rateio
Dashboard Gestor (React): visualização consumo por usuário/horário, tabela de faturas, alertas
App Morador (React Native): histórico sessões, previsão de custo, notificações
Integração SEMS (Python scheduler): polling 15 min, validação, sincronismo com DB
6.2 Tecnologias
Backend: FastAPI, SQLAlchemy, PostgreSQL
ML: scikit-learn (K-Means, Isolation Forest, Random Forest)
Frontend Web: React + TypeScript + Chart.js
Mobile: React Native (Expo)
Scheduler: APScheduler
Deploy: Docker, GitHub Actions
6.3 Priorização
Semana 1: Backend core + integração SEMS
Semana 2: Clustering e endpoints rateio
Semana 3: Dashboard gestor
Semana 4: App morador + testes + documentação
7. Diagrama de Arquiteturatext┌─────────────────────────────────────────────────────────┐
│                  INFRAESTRUTURA FÍSICA                  │
│  ┌──────────────────┐                                   │
│  │  HCA G2 Charger  │                                   │
│  │ (RS-485, WiFi)   │                                   │
│  └────────┬─────────┘                                   │
└──────────────────────────────────────────────────────────┘
           │
           ├─→ SEMS Portal API (GoodWe Cloud)
           │   └─→ Polling (cron 15 min)
           │
┌──────────────────────────────────────────────────────────┐
│         EV CHARGEOPS BACKEND (Cloud/On-Prem)            │
│                                                          │
│  ┌────────────────────────────────┐                     │
│  │  FastAPI REST Server           │                     │
│  │  - /api/sessions (CRUD)        │                     │
│  │  - /api/users (auth, profiles) │                     │
│  │  - /api/invoices (faturação)   │                     │
│  │  - /api/cluster (IA perfil)    │                     │
│  │  - /api/rateio (cálculo)       │                     │
│  └────────────────────────────────┘                     │
│           ↓                    ↓                         │
│  ┌──────────────────┐  ┌──────────────────┐             │
│  │  PostgreSQL DB   │  │  IA/ML Module    │             │
│  │  - User          │  │  - K-Means       │             │
│  │  - Session       │  │  - Anomalias     │             │
│  │  - Invoice       │  │  - Previsão      │             │
│  │  - RatioRule     │  └──────────────────┘             │
│  └──────────────────┘           ↓                       │
│           ↓                      │                       │
│  ┌────────────────────────────────┐                     │
│  │  Scheduler (APScheduler)       │                     │
│  │  - SEMS polling                │                     │
│  │  - Monthly invoice generation  │                     │
│  │  - Notification alerts         │                     │
│  └────────────────────────────────┘                     │
└──────────────────────────────────────────────────────────┘
           │                    │
           ├─→ API REST         │
           │
┌──────────────────┐  ┌──────────────────────┐
│ Dashboard Gestor │  │  App Morador (Mobile)│
│  (React Web)     │  │  (React Native)      │
│ - Consumo/usuário│  │ - Histórico pessoal  │
│ - Faturação      │  │ - Previsão custo     │
│ - Alertas        │  │ - Próxima sessão     │
└──────────────────┘  └──────────────────────┘8. Fontes Consultadas

ABVE. Estatísticas de emplacamentos de veículos elétricos (2024-2026)
https://abve.org.br/


Open Charge Map. API Documentation
https://www.openchargemap.org/site/develop


GoodWe SEMS Portal API — Guia de Acesso
https://binodmx.medium.com/accessing-the-goodwe-sems-portal-api-a-comprehensive-guide-296e0431c285


ANEEL. Resolução Normativa nº 1.000/2021
https://www.gov.br/aneel/pt-br/assuntos/campanhas/resolucao-1000-da-aneel-seus-direitos-sobre-energia-eletrica-agora-num-so-lugar-2022


Wallbox. Documentação Pulsar Plus
https://support.wallbox.com/en/knowledge-base/pulsar-plus-product-overview/


ChargePoint. Soluções de recarga
https://www.chargepoint.com/


ANEEL Open Data Portal
https://dadosabertos.aneel.gov.br/
