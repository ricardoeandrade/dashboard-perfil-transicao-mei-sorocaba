# Painel de Perfil, Evolução e Transição dos MEIs — Município de Sorocaba

Projeto completo de **Business Intelligence e Engenharia de Dados** analisando uma base real de **100.000 empresas MEI** no município de Sorocaba/SP (série histórica de 2009 a 2026), com foco em auditoria de dados públicos (Receita Federal), demografia empreendedora, concentração setorial (CNAE) e taxa de desenquadramento/transição para ME/EPP (LC nº 128/2008).

## 1. Metodologia, Higienização e Arquitetura ETL
Documentação completa do ciclo de engenharia de dados aplicado: origem na base pública da Receita Federal, isolamento de inconsistências cadastrais (**6.253 registros pré-2009**, gêneros não informados e CNAEs nulos) e regras legais de transição de porte.

![Metodologia e Engenharia de Dados](metodologia.png)

## 2. Modelagem Dimensional (Star Schema)
Os dados foram estruturados em banco relacional seguindo boas práticas de **Esquema Estrela**:
* **Tabela Fato:** `painel_empresas_amostra_MEI_perfil` (100.000 registros)
* **Tabelas Dimensão:** `dim_calendario_mei`, `dim_cnae_top10` e `dim_sexo`

![Modelagem Star Schema](modelagem_star_schema.png)

## 3. Análise Estrutural e Demográfica
* **Base Total:** 100 Mil MEIs mapeados, com **43,70%** de taxa de transição de regime (crescimento para ME/EPP).
* **Recorte por Gênero e Atividade:** Identificação dos 10 principais CNAEs (liderados por *Serviços de escritório*, *Cabeleireiros/Estética* e *Vestuário*) e distribuição proporcional entre perfis masculino, feminino e não informado.

![Análise Estrutural](analise_estrutural.png)

## 4. Evolução Temporal e Ciclo de Vida (2009–2026)
* **Série Histórica:** Acompanhamento anual do volume de aberturas, destacando a aceleração expressiva entre 2020 e 2025.
* **Destino Societário:** Comparativo entre empresas que permanecem ativas no MEI (**56,3%**) e empresas que migraram de porte (**43,7%** / 44 Mil empresas).

![Evolução Temporal](evolucao_temporal.png)

## Tecnologias e Competências Aplicadas
* **Banco de Dados & ETL:** SQL / Modelagem Relacional, tratamento de dados públicos (CNPJ/CNAE) e auditoria de qualidade.
* **Business Intelligence:** Power BI Desktop, Power Query, Modelagem Star Schema (`1:*`), DAX e Storytelling com Dados.
