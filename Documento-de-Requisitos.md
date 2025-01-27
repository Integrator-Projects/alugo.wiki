Requisitos Funcionais

RF001 | Acesso à plataforma
-- | --
Ator | Usuário (Proprietário e funcionário)
Detalhes | Os administradores terão acesso ao sistema com permissões para gerenciar todas as funcionalidades, como cadastro de imóveis, inquilinos, contratos e configurações gerais.
Prioridade | Obrigatória

RF002 | Manter imóveis (prédios ou casas)
-- | --
Ator | Usuário (Proprietário e funcionário)
Detalhes | Permitir o cadastro de imóveis com detalhes como endereço, tipo, características (número de quartos, vagas de garagem, etc.), status (disponível, ocupado) e valor. Será possível listar, editar, remover e filtrar imóveis por tipo (casa ou apartamento) e disponibilidade.
Prioridade | Obrigatória

RF003 | Manter contratos
-- | --
Ator | Usuário (Proprietário e funcionário)
Detalhes | Gerenciamento completo dos contratos, incluindo criação, edição, renovação e encerramento (inativar contrato). Os contratos devem conter informações do imóvel, locador, locatário e prazos.
Prioridade | Obrigatória

RF004 | Manter inquilinos
-- | --
Ator | Usuário (Proprietário e funcionário)
Detalhes | Responsável por cadastrar inquilinos, informando seus dados como nome, cpf e outras informações necessárias
Prioridade | Obrigatória

RF005 | Convidar funcionário
-- | --
Ator | Usuário (Proprietário)
Detalhes | Responsável por enviar convite de acesso para novos funcionários
Prioridade | Obrigatória

RF006 | Cadastrar-se no sistema
-- | --
Ator | Usuário (Funcionário)
Detalhes | Ao receber o convite, o funcionário poderá concluir o cadastro para ter acesso ao sistema.
Prioridade | Obrigatória

RF007 | Fila de espera de imóveis
-- | --
Ator | Usuário (Proprietário e funcionário)
Detalhes | Gerenciar interessados em imóveis com uma fila de espera organizada .
Prioridade | Obrigatória

Requisitos Não Funcionais

[RNF 01] | Interface amigável para diferentes tipos de usuários
-- | --
Categoria | Usabilidade

[RNF 02] | Utilização de autenticação e autorização para proteger dados sensíveis
-- | --
Categoria | Segurança

[RNF 03] | Capacidade de ser ampliado para acomodar esse crescimento
-- | --
Categoria | Escalabilidade

[RNF 04] | O sistema será desenvolvido com uma arquitetura modular, facilitando a adição de novas funcionalidades e correções futuras.
-- | --
Categoria | Manutenibilidade