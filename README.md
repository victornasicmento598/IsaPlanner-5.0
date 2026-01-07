# IsaPlanner 5.0

## Visão Geral

O IsaPlanner 5.0 é um planejador de estudos e tarefas interativo, desenvolvido para auxiliar os usuários na organização de suas atividades acadêmicas. A aplicação se destaca pela sua interface moderna e amigável, com um design atrativo e funcionalidades em tempo real, proporcionando uma experiência de usuário dinâmica e eficiente.

## Funcionalidades Principais

- **Visualização de Tarefas:** Apresenta as tarefas em cartões detalhados, com informações sobre tipo, matéria, data de entrega e status.
- **Adição e Edição de Tarefas:** Permite criar novas tarefas e editar as existentes através de um modal intuitivo.
- **Conclusão e Exclusão de Tarefas:** Funcionalidades para marcar tarefas como concluídas e para excluí-las, com uma etapa de confirmação para evitar remoções acidentais.
- **Filtros e Busca:** Ferramentas avançadas para filtrar tarefas por tipo, matéria e realizar buscas por palavras-chave.
- **Dashboard de Progresso:** Um gráfico interativo exibe o progresso geral, mostrando a porcentagem de tarefas concluídas e pendentes.
- **Sincronização em Tempo Real:** Utiliza o Supabase para sincronização de dados em tempo real, garantindo que as informações estejam sempre atualizadas em todos os dispositivos.
- **Modo Offline:** Oferece suporte a armazenamento local, permitindo que o aplicativo funcione mesmo sem conexão com a internet.
- **Notificações Visuais:** Alertas visuais para tarefas atrasadas, que vencem no dia ou no dia seguinte, ajudando o usuário a priorizar suas atividades.
- **Anexos e Captura de Imagens:** Permite anexar arquivos e capturar fotos diretamente pela câmera do dispositivo, facilitando a inclusão de materiais de apoio.

## Tecnologias Utilizadas

- **React:** Biblioteca principal para a construção da interface de usuário.
- **TypeScript:** Garante a tipagem estática, aumentando a robustez e a manutenibilidade do código.
- **Tailwind CSS:** Framework de estilização para a criação de um design moderno e responsivo.
- **Supabase:** Plataforma de backend que oferece banco de dados, autenticação e funcionalidades em tempo real.
- **Lucide React:** Biblioteca de ícones para uma interface visualmente mais clara e agradável.
- **Recharts:** Utilizada para a criação de gráficos interativos no dashboard.

## Estrutura do Projeto

O projeto está organizado da seguinte forma:

- **`components/`:** Contém os componentes React reutilizáveis, como `TaskCard`, `NewTaskModal`, `ConfirmationModal` e `DashboardCharts`.
- **`services/`:** Inclui os módulos responsáveis pela comunicação com o backend (Supabase) e pelo gerenciamento dos dados.
- **`types.ts`:** Define os tipos e interfaces utilizados em toda a aplicação.
- **`App.tsx`:** Componente principal que estrutura a aplicação e gerencia o estado global.
- **`index.tsx`:** Ponto de entrada da aplicação.

## Como Executar o Projeto

Para executar o projeto localmente, siga os passos abaixo:

1. **Instale as dependências:**
   ```bash
   npm install
   ```
2. **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```
3. **Abra o navegador:**
   Acesse http://localhost:5173 para visualizar a aplicação.

## Próximos Passos

- Implementar sistema de notificações push.
- Adicionar funcionalidade de autenticação de usuários.
- Expandir as opções de personalização da interface.

Com o IsaPlanner 5.0, a organização dos estudos se torna uma tarefa mais simples e visualmente agradável, ajudando os usuários a manterem o foco e alcançarem seus objetivos acadêmicos.
