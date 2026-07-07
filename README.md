# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 07/07/2026  
**Empresa:** Abstergo Industries – Setor Farmacêutico  
**Responsável:** Talyta Vinente

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa **Abstergo Industries**, voltado para o setor farmacêutico. O objetivo do projeto foi selecionar 3 serviços AWS que proporcionem **redução imediata de custos**, especialmente em áreas críticas como armazenamento de dados, gestão de sistemas e automação de processos.

## Descrição do Projeto
O projeto foi dividido em 3 etapas, cada uma com foco em necessidades específicas das farmácias:

### Etapa 1
- **[Amazon S3](ca://s?q=Amazon_S3)**  
- **Foco:** Armazenamento seguro e econômico de dados.  
- **Caso de uso:** Centralização de históricos de vendas, prescrições e relatórios em buckets S3. Com políticas de ciclo de vida, dados antigos podem ser movidos para classes de armazenamento mais baratas (Glacier), reduzindo custos de backup físico e manutenção de servidores locais.  

### Etapa 2
- **[Amazon RDS](ca://s?q=Amazon_RDS)**  
- **Foco:** Banco de dados gerenciado e escalável.  
- **Caso de uso:** Substituição de bancos de dados locais por RDS para gerenciar estoque, cadastro de clientes e integração com sistemas de vendas. Isso elimina custos com licenciamento de software e manutenção de servidores, além de garantir alta disponibilidade.  

### Etapa 3
- **[AWS Lambda](ca://s?q=AWS_Lambda)**  
- **Foco:** Automação de processos sem necessidade de servidores dedicados.  
- **Caso de uso:** Criação de funções automáticas para envio de alertas de reposição de estoque, geração de relatórios financeiros e integração com sistemas de fornecedores. O modelo serverless reduz custos de infraestrutura contínua, cobrando apenas pelo tempo de execução.  

## Estimativa Financeira
Abaixo, uma estimativa de custos comparativos para farmácias de médio porte (com até 5 unidades):

| Serviço AWS | Custo Mensal Estimado | Economia em relação ao modelo tradicional |
|-------------|------------------------|-------------------------------------------|
| **Amazon S3** | ~US$ 50 (armazenamento de 1 TB) | Redução de ~70% em relação a servidores locais e manutenção de HDs externos |
| **Amazon RDS** | ~US$ 120 (instância db.t3.medium) | Redução de ~60% em relação a licenciamento de banco de dados e manutenção de servidores físicos |
| **AWS Lambda** | ~US$ 30 (execuções mensais médias) | Redução de ~80% em relação a servidores dedicados para automação de processos |

**Economia total estimada:**  
- Modelo tradicional: ~US$ 800/mês  
- Com AWS: ~US$ 200/mês  
- **Redução aproximada:** ~75% nos custos mensais de TI  

## Planilha Detalhada – Projeção de 12 Meses

| Mês | Custos Tradicionais (US$) | Custos AWS (US$) | Economia (US$) | Economia (%) |
|-----|----------------------------|------------------|----------------|--------------|
| Janeiro   | 800 | 200 | 600 | 75% |
| Fevereiro | 800 | 200 | 600 | 75% |
| Março     | 800 | 200 | 600 | 75% |
| Abril     | 800 | 200 | 600 | 75% |
| Maio      | 800 | 200 | 600 | 75% |
| Junho     | 800 | 200 | 600 | 75% |
| Julho     | 800 | 200 | 600 | 75% |
| Agosto    | 800 | 200 | 600 | 75% |
| Setembro  | 800 | 200 | 600 | 75% |
| Outubro   | 800 | 200 | 600 | 75% |
| Novembro  | 800 | 200 | 600 | 75% |
| Dezembro  | 800 | 200 | 600 | 75% |

**Total anual tradicional:** ~US$ 9.600  
**Total anual com AWS:** ~US$ 2.400  
**Economia anual estimada:** ~US$ 7.200 (redução de 75%)  

## Gráficos Comparativos

![Gráficos comparativos de custos](https://copilot.microsoft.com/th/id/BCO.216f6939-6f08-475a-a706-b2cc771b412c.png)

- **Gráfico de barras:** Comparativo mensal de custos (Tradicional vs AWS).  
- **Gráfico de linha:** Economia acumulada em 12 meses (~US$ 7.200).  
- **Gráfico de pizza:** Distribuição anual de custos (Tradicional 80% vs AWS 20%).  

## Conclusão
A implementação de ferramentas na empresa **Abstergo Industries – Farmácias** tem como esperado **redução de custos operacionais, maior eficiência na gestão de estoque e dados, além de automação de processos internos**. Isso aumentará a produtividade e competitividade da empresa no setor farmacêutico. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam otimizar ainda mais os processos.

## Anexos
- Manual de configuração do Amazon S3 para farmácias  
- Planilha comparativa de custos (infraestrutura local vs. AWS)  
- Documentação de integração do RDS com sistemas de vendas  
- Scripts de funções Lambda para automação de estoque  

---

**Assinatura do Responsável pelo Projeto:**  
Talyta Vinente
