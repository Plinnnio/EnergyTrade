# Arquitetura da Aplicação - Trading de Energia Elétrica

## Conceito Visual

### Inspiração iFood
- **Cores**: Verde como cor principal (sustentabilidade/energia renovável)
- **Layout**: Cards para diferentes seções, navegação intuitiva
- **Dashboard**: Estilo financeiro com métricas claras
- **Interface**: Moderna, responsiva, com micro-interações

### Inspiração Trading Platforms
- **Gráficos**: Visualizações em tempo real de preços e volumes
- **Tabelas**: Listas de ofertas/propostas organizadas
- **Formulários**: Criação rápida de ordens de compra/venda
- **Dashboard**: Múltiplas visualizações simultâneas

## Estrutura da Aplicação

### 1. Dashboard Principal
- **Resumo do Portfólio**
  - Total de energia contratada por tipo
  - Distribuição por submercado
  - Gráfico de pizza: Convencional vs Incentivada
  - Métricas financeiras (economia com descontos)

- **Indicadores em Tempo Real**
  - PLD por submercado
  - Preços médios por tipo de energia
  - Volume de negociações

### 2. Módulo de Trading
- **Propostas de Compra**
  - Formulário com: Tipo de energia, Volume (MWh), Preço, Submercado, Período
  - Lista de propostas ativas
  - Histórico de propostas

- **Ofertas de Venda**
  - Formulário similar às propostas
  - Gestão de ofertas próprias
  - Matching automático com propostas

### 3. Gestão de Contratos
- **Minutas de Contratos**
  - Templates pré-definidos
  - Editor de cláusulas
  - Aprovação digital

- **Contratos Ativos**
  - Lista de contratos vigentes
  - Status de cumprimento
  - Alertas de vencimento

### 4. Gestão de Perfis
- **Perfis de Clientes**
  - Cadastro: Tipo (Livre/Especial), Demanda, Submercado
  - Histórico de consumo
  - Preferências de energia

- **Perfis de Vendedores/Compradores**
  - Informações da empresa
  - Capacidade de geração/consumo
  - Rating de confiabilidade

### 5. Relatórios e Analytics
- **Análise de Portfólio**
  - Performance por tipo de energia
  - Economia gerada por descontos
  - Projeções de demanda

- **Market Intelligence**
  - Tendências de preços
  - Análise de submercados
  - Oportunidades de arbitragem

## Componentes Técnicos

### Frontend (React)
- **Bibliotecas**:
  - Chart.js/Recharts para gráficos
  - Material-UI ou Ant Design para componentes
  - React Router para navegação
  - Styled-components para estilização

### Estrutura de Pastas
```
src/
├── components/
│   ├── Dashboard/
│   ├── Trading/
│   ├── Contracts/
│   ├── Profiles/
│   └── Common/
├── pages/
├── hooks/
├── utils/
├── styles/
└── data/
```

### Dados Mock
- Simulação de dados de mercado
- Perfis de usuários fictícios
- Contratos de exemplo
- Histórico de transações

## Fluxo de Navegação

1. **Login** → Dashboard Principal
2. **Dashboard** → Visão geral + acesso rápido a funcionalidades
3. **Trading** → Criar/gerenciar propostas e ofertas
4. **Contratos** → Visualizar/criar minutas e contratos
5. **Perfis** → Gerenciar clientes e parceiros
6. **Relatórios** → Analytics e insights

## Design System

### Cores
- **Primária**: Verde (#00B894) - Sustentabilidade
- **Secundária**: Azul (#0984E3) - Confiança
- **Accent**: Laranja (#FDCB6E) - Energia
- **Neutros**: Cinzas para backgrounds e textos

### Tipografia
- **Títulos**: Inter/Roboto Bold
- **Corpo**: Inter/Roboto Regular
- **Monospace**: Para valores numéricos

### Componentes
- Cards com sombras suaves
- Botões com estados hover/active
- Formulários com validação visual
- Tabelas responsivas com filtros
- Gráficos interativos

