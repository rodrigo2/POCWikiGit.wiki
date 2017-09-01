# Caso de Uso 1 do Modulo 1

| UC1234 | Manter Cliente  |
| ------------- | ------------- |
| Objetivo | Descrição textual do objetivo do caso de uso e seu papel no sistema. <br> Organizar os termos comuns no glossário.  |
| Ator Principal | Gerente Financeiro  |
| Atores Secundários | (Opcional) |
| Funcionalidade | [link para funcionalidade](link404) |
| Fluxo Principal | Incluir Cliente |
| Fluxos Alternativos | 1. Alterar Cliente |
|  | 2. Remover Cliente |
| Fluxos de Exceção | 1. CPF Inválido ao incluir cliente |
|  | 2. Remover cliente ativo |


**Fluxos de Eventos** 

Descrição dos cenários possíveis de utilização do caso de uso, separados em:

 - Principal (PR) 
 - Alternativos (AL01, AL02, ...)
 - Exceção (EX01, EX02, ...)

Cada fluxo é nomeado com o prefixo + nome do fluxo

**Referências:**

 - As referências internas: Atores (inc. sistema) e Outros Fluxos devem estar em **negrito**
 - As referências externas: Regras de Negócios, Diagramas, Outros Casos de Uso, Recursos externos (planilhas, documentos, etc) devem ser representados com [links](link-nao-existe)

</span>.

## Nome-do-Fluxo-Principal

Cenário que culmina no objetivo principal do caso de uso. 

Deve existir sempre um e apenas um fluxo principal. 

Este deve ser nomeado com o prefixo “PR:” e o cenário que descreve. Exemplo: “PR: Incluir Cliente”

O fluxo principal sempre coincide com o objetivo principal do Ator.`

1. **Ator X**  acessa a tela XYZ
1. **Sistema** apresenta a tela com os campos em branco
1. **Ator X** insere os dados aciona o comando para prosseguir **[AL01]**
*acima uma referencia ao fluxo alternativo 01*
1. **Sistema** executa a integração contábil conforme [link-para-diagrama-uml-da-int-contabil](link404)


## AL01: Nome-do-Fluxo-Alternativo-01

Cenários alternativos de utilização do caso de uso que culminam em sucesso.

Um caso de usto pode ter um, vários ou nenhum cenário alternativo.

Este deve ser nomeado com o prefixo “AL”, um numerador e o cenário que descreve. Exemplo: “AL01: Excluir Cliente”

Todo fluxo alternativo representa uma opção de utilização do caso de uso, mas sempre de sucesso.


1. **Sistema** executa ABC..
1. **Ator X** insere dados..
1. **Sistema** valida a entrada de acordo com a RN [link-para-regra-de-negocios](link404)
