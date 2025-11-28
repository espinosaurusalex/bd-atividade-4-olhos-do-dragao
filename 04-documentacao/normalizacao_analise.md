Tabela: JOGADOR
| Atributos | ID_Jogador (PK), Nome, Email, DataCadastro |
| :--- | :--- |
| **1FN Atendida?** | **SIM** |
| **Justificativa (1FN):** | Todos os atributos são **atômicos** (não contêm listas ou múltiplos valores em uma célula), e a chave primária (PK) `ID_Jogador` garante a unicidade da linha. |
| **2FN Atendida?** | **SIM** |
| **Justificativa (2FN):** | A chave primária (`ID_Jogador`) é **simples** (formada por uma única coluna). Quando a chave é simples, a 2FN é automaticamente atendida, pois não há possibilidade de dependência parcial. |


| Atributos | ID_Personagem (PK), Nome, Nível, Classe, Vida, Mana, Experiência, ID_Jogador (FK) |
| :--- | :--- |
| **1FN Atendida?** | **SIM** |
| **Justificativa (1FN):** | Todos os atributos são atômicos e a PK `ID_Personagem` é única. |
| **2FN Atendida?** | **SIM** |
| **Justificativa (2FN):** | A chave primária (`ID_Personagem`) é simples. |

| Atributos | ID_Item (PK), Nome, Tipo, Raridade, AtributoBônus |
| :--- | :--- |
| **1FN Atendida?** | **SIM** |
| **Justificativa (1FN):** | Todos os atributos são atômicos. |
| **2FN Atendida?** | **SIM** |
| **Justificativa (2FN):** | A chave primária (`ID_Item`) é simples. |

2.1 Todas as Tabelas Principais (JOGADOR, PERSONAGEM, ITEM, etc.)
| Requisito | Análise |
| :--- | :--- |
| **3FN Atendida?** | **SIM** |
| **Justificativa (3FN):** | Em todas as tabelas principais, não identificamos atributos não-chave que dependem de *outros* atributos não-chave. Todos os campos (Nome, Nível, Raridade, etc.) dependem **diretamente** da respectiva Chave Primária. |
| **Exemplo de Não-Atendimento:** | Se a tabela ITEM tivesse um campo `Preco_Raridade` que dependesse apenas do campo não-chave `Raridade`, a 3FN seria violada. Isso foi evitado. |

