### Requisitos Funcionais:

 - RF01 -> Adicionar Medicamento
| **Campo**          | **Descrição** |
|--------------------|---------------|
| **Entradas**       | Nome, quantidade, dose, intervalo, duração, hora inicial, observação. |
| **Origem**         | Interface principal do sistema. |
| **Saída**          | Mensagem indicando sucesso ou campos com erros. |
| **Destino**        | Interface principal do sistema. |
| **Ação**           | Obter os dados do formulário e salvar na tabela tblMedicamentos. |
| **Pré-condição**   | O usuário deve estar previamente cadastrado e ativo. |
| **Pós-condição**   | Sessão iniciada com acesso ao sistema. |
| **Efeitos colaterais** | Criação de sessão do usuário e registro do log de acesso. |
| **Descrição**      | O sistema deve permitir que os usuários cadastrados realizem login para acessar as demais funções. |
