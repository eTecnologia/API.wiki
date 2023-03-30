Para design, desenvolvimento, Documentação e Distribuição (Deployment) de APIs são necessário definir os principais artefatos.<BR>
<BR>
Artetados são conjuntos de documentos, especificações, modelos e orientações uteis para o desenvolvimento de um produto.<BR>
<BR>
Abaixo apresentamos uma lista contendo os principais Artefatos de Entrada e Saída para Design, Desenvolvimento e Documento
de APIs.<BR>
Atenção: Não temos a intenção de apresentar uma lista com todos artefatos, pois, a lista não exaustiva, isso significa que
pode existir outros artefatos que não estão presentes na lista <BR>
<BR>
A lista de Artefatos para APIs é dividida em Entrada e Saída.<BR>
<BR>
<B>Lista de Artefatos para APIs</B>

Entrada:
<html><body>
<!--StartFragment-->

Declaração de Visão da API obrigatório | Declaração clara e sintética (sem muitos detalhes) da API, ela descreve o objetivo, público alvo (clientes que consomem os dados/recursos da API) e principalmente qual problema de negócio é resolvido pela API.A visão deve ser única, coesa, objetiva e será mais significativa se apresentada e compartilhada por todas as partes interessadas na API. | Dono do Produto, Responsável pelo Produto ou Time de Produto
-- | -- | --
API Backlog  obrigatório | É uma lista ordenada e emergente do que é necessário para desenvolver, evoluir e melhorar a API. É a única fonte de trabalho realizado pela equipe. | Dono do Produto, Responsável pelo Produto ou Time de Produto
Plano de Release de Software (API)obrigatório | Demonstra de forma clara e objetiva quando as entregas de releases devem ser feitas e com quais funcionalidades. | Dono do Produto, Responsável pelo Produto ou Time de Produto
Regras de Negócioobrigatório | Definição e descrição de Regras de Negócio que afetam os comportamentos da API. | Dono do Produto, Responsável pelo Produto ou Time de Produto
Hipótesesopcional | Hipóteses podem representar regras de negócio e/ou até funcionalidades que precisam ser validadas, antes de serem incorporadas no desenvolvimento da API.Observação:Hipóteses podem ser validadas através spike | Dono do Produto, Responsável pelo Produto ou Time de Produto
Documento de Especificação de Requisitos para API
Especificação de Requisitos Não Funcionais (RNF)obrigatório | Descrição dos Requisitos Não Funcionais da API. A recomendação que a API tenha no mínimo os RNFs listados abaixo:- Segurança- Desempenho- Disponibilidade- Tolerância a Falha- Confidencialidade- Integridade- EscalabilidadeReferência: https://github.com/eTecnologia/Analise-de-Requisitos-de-Software/wiki/ISO-25010 | Dono do Produto, Responsável pelo Produto ou Time de Produto
Especificação de Requisitos Funcionais (RF) obrigatório | Descrição dos Requisitos Funcionais da API. Requisitos Funcionais são descritos através de uma especificação detalhada das funcionalidade da API | Dono do Produto, Responsável pelo Produto ou Time de Produto
Especificação de Requisitos de Dados (RD)<BR>obrigatório | Definição e descrição dos Requisitos de Dados. A especificação deve definir e descrever:- Formato de Dados (JSON, XML, TXT e etc)- Estrutura de Dados, envolvendo tipos de dados. | Dono do Produto, Responsável pelo Produto ou Time de Produto
Modelo de Arquitetura da APIopcional | Modelo que especifica e detalha a arquitetura da API- Tecnologias, Softwares, Modelo de Arquitetura (Desenho e Descrição)Exemplo de Modelo de Arquitetura de API com REST: | Arquiteto de Software[2] / Líder Técnico

<!--EndFragment-->
</body>
</html>
<BR>
<BR>
<B>Artefatos de Saída</B><BR>
<html><body>
<!--StartFragment--><p data-pm-slice="1 4 []"><strong>Saída</strong></p>

Item | Descrição | Responsável
-- | -- | --
Código Fonte (programas codificados)obrigatório | Código Fonte (programa codificado) desenvolvidos para implementar as funcionalidades (requisitos funcionais). O código ainda abrange bibliotecas, componentes, interfaces, scripts, serviços e builds. | Desenvolvedores
Script de Configuraçãoobrigatório | Script que demonstra como fazer a configuração para uso da API, incluído a definição de endpoints, chaves e tudo que é necessário para configurar clientes e servidor da API. | Desenvolvedores
Documentação obrigatório | Descreve a API e de forma sucinta as classes, objetos, objetos, métodos, funções, bibliotecas, serviços componentes, APIs definidas e/ou utilizadas no código fonte.Exemplo de Documentação da API ISNBhttps://brasilapi.com.br/docs#tag/IBGE/paths/~1ibge~1uf~1v1~1{code}/get | Desenvolvedores
Teste Unitárioobrigatório | Teste que evidencia e demonstra que as unidades de API funcionam isoladamente | Desenvolvedores
Teste de Integraçãoobrigatório | Teste que evidencia e demonstra que as unidades de software quando integradas funcionam. | Desenvolvedores

<!--EndFragment-->
</body>
</html>

Saída

Item

Descrição

Responsável

Código Fonte (programas codificados)  

Código Fonte (programa codificado) desenvolvidos para implementar as funcionalidades (requisitos funcionais). O código ainda abrange bibliotecas, componentes, interfaces, scripts, serviços e builds.

Desenvolvedores

Script de Configuração  

Script que demonstra como fazer a configuração para uso da API, incluído a definição de endpoints, chaves e tudo que é necessário para configurar clientes e servidor da API.

Desenvolvedores

Documentação   

Descreve a API e de forma sucinta as classes, objetos, objetos, métodos, funções, bibliotecas, serviços componentes, APIs definidas e/ou utilizadas no código fonte.Exemplo de Documentação da API ISNB[https://brasilapi.com.br/docs#tag/IBGE/paths/~1ibge~1uf~1v1~1{code}/get](https://brasilapi.com.br/docs#tag/IBGE/paths/~1ibge~1uf~1v1~1%7Bcode%7D/get)

Desenvolvedores

Teste Unitário  

Teste que evidencia e demonstra que as unidades de API funcionam isoladamente

Desenvolvedores

Teste de Integração  

Teste que evidencia e demonstra que as unidades de software quando integradas funcionam.

Desenvolvedores