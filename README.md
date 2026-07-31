# 📊 Dashboard de Vendas — Materiais de Construção (2025)

Análise e dashboard interativo desenvolvido 100% em **Excel**, a partir de uma base de vendas de uma loja de materiais de construção ao longo de 2025. O projeto cobre todo o fluxo de trabalho: organização e tratamento dos dados, criação de tabelas dinâmicas e construção de um painel gerencial para acompanhar faturamento, lucro, canais de venda e desempenho de equipe.

Fiz esse projeto como parte da minha transição de carreira para a área de dados/tecnologia, aplicando na prática o Excel que uso no dia a dia (venho da área de vendas, então relatórios e planilhas sempre fizeram parte da minha rotina) em um case mais estruturado, com um pipeline claro de dados brutos → dados tratados → dashboard.

## 🖼️ Preview do Dashboard

![Dashboard de Vendas](imagens/dashboard.png)

## 🎯 Objetivo

Simular a rotina de um analista dentro de uma empresa do setor de construção civil: consolidar milhares de lançamentos de vendas, transformar isso em indicadores confiáveis e entregar um painel que qualquer gestor consiga interpretar em poucos segundos — sem precisar mexer em fórmula nenhuma.

## 🗂️ Estrutura da base de dados

A planilha `Vendas_Materiais_Construcao_2025.xlsx` está organizada em 5 abas:

| Aba | Conteúdo |
|---|---|
| `Vendas_2025` | Base bruta de transações (7.493 vendas, 19 colunas) |
| `Produtos` | Cadastro de produtos, categorias, fornecedores e preços/custos médios |
| `Metas` | Metas mensais de faturamento, lucro e quantidade vendida |
| `Tabelas_Dinamicas` | Tabelas dinâmicas de apoio (por vendedor, produto, cidade, canal, categoria) |
| `DashBoard` | Painel final, com KPIs, gráficos e segmentações de dados (slicers) |

Colunas da base bruta: data da venda, mês/ano, código e nome do produto, categoria e subcategoria, fornecedor, cidade e estado, vendedor, canal de venda, quantidade vendida, preço e custo unitário, lucro unitário e total, e forma de pagamento.

## 🧹 Tratamento dos dados

Antes de ir para as tabelas dinâmicas, os dados brutos passaram por uma etapa de limpeza e padronização, já que vêm de lançamentos manuais e apresentam inconsistências comuns nesse tipo de base:

- Padronização de texto (capitalização de cidades, categorias e formas de pagamento, remoção de espaços extras)
- Unificação do formato de datas
- Conversão de campos numéricos e monetários para os tipos corretos
- Padronização dos nomes de produtos e categorias, alinhando com o cadastro da aba `Produtos`
- Verificação de duplicidades e valores ausentes

**Antes:**
![Antes do tratamento](imagens/limpeza1.png)

**Depois:**
![Depois do tratamento](imagens/limpeza2.png)

## 📈 O que o dashboard mostra

O painel foi montado com tabelas dinâmicas e gráficos dinâmicos conectados por segmentações de dados (Mês, Estado, Vendedor e Canal de Venda), permitindo filtrar tudo ao mesmo tempo:

- **Lucro Bruto** (indicador principal, com margem sobre o faturamento)
- **Lucro Líquido por Mês (2025)** — evolução mensal
- **Lucro Líquido por Estado** — comparação entre os 6 estados atendidos
- **Lucro Líquido por Canal de Venda** — Loja Física, Site e WhatsApp
- **Top 10 Produtos Mais Vendidos** (por quantidade)
- **Top 5 Cidades por Lucro Líquido**
- **Top 10 Vendedores por Lucro Líquido**

## 🔎 Principais insights (ano de 2025)

- **Faturamento total:** R$ 10.999.926,55
- **Lucro total:** R$ 4.401.130,15 (margem média de ~40%)
- **Quantidade total vendida:** 1.072.089 unidades, em 7.493 vendas
- **Categoria mais lucrativa:** Telhas, seguida por Blocos e Cimento
- **Estado com maior lucro:** São Paulo, seguido por Paraná e Minas Gerais
- **Canal mais lucrativo:** Loja Física, à frente de WhatsApp e Site
- **Melhor vendedor do ano:** Carlos Mendes

## 🛠️ Técnicas e recursos utilizados

- Tabelas Dinâmicas (Pivot Tables)
- Gráficos Dinâmicos (linha, barras, pizza)
- Segmentação de Dados (Slicers) conectada a múltiplas tabelas dinâmicas
- Fórmulas de consolidação e apoio (SOMASE/SOMASES, PROCV/ÍNDICE+CORRESP)
- Formatação condicional e formatação de números monetários
- Organização em abas separadas (dados brutos, cadastro, metas, cálculos e apresentação)

## 🎥 Demonstração

Assista à demonstração do dashboard:

https://youtu.be/k3qAwfXA6uQ

![Demonstração do Dashboard](imagens/dashboard.gif)

## 📁 Estrutura do repositório

```
├── README.md
├── Vendas_Materiais_Construcao_2025.xlsx
└── imagens/
    ├── dashboard.png
    ├── dashboard.gif
    ├── limpeza1.png
    └── limpeza2.png
```

## 🚀 Como usar

1. Baixe o arquivo `Vendas_Materiais_Construcao_2025.xlsx`
2. Abra no Excel (recomendado Excel 2016 ou superior, para suporte completo a segmentações de dados)
3. Vá até a aba `DashBoard` e use os filtros (Mês, Estado, Vendedor, Canal de Venda) para explorar os dados

## 👤 Sobre mim

Estou migrando de carreira, saindo da área de vendas para tecnologia, com foco em desenvolvimento. Esse projeto faz parte do meu portfólio de estudos, aplicando ferramentas que já domino (Excel) em análises mais estruturadas.

- LinkedIn: [linkedin.com/in/gabriel-almeida-258453364](https://www.linkedin.com/in/gabriel-almeida-258453364)
- GitHub: [github.com/GabrielJalmeida](https://github.com/GabrielJalmeida)

