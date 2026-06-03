<!--
{
  "source": "https://docs.joomla.org/Help5.x:Scheduled_Tasks:_Options",
  "title": "Configuração de tarefas agendadas ",
  "description": "", 
  "author": ""
}
-->

## Descrição

Selecione o botão Opções na Barra de Ferramentas para configurar tarefas programadas.

### Configurar a guia de Tarefas

![task timeout setting](../../../pt/images/maintenance/scheduled-tasks-configuration/01-configure-tasks-tab.png)

- **Tempo Limite da Tarefa** O padrão é 300 segundos.

### Guia Agendador Preguiçoso

![lazy schedule setting](../../../pt/images/maintenance/scheduled-tasks-configuration/02-lazy-scheduler-tab.png)

- Tarefas **habilitadas** são acionadas por visitantes do site.
- Tarefas **desabilitadas** devem ser acionadas por um cron job externo.
- **Intervalo de Solicitação** O padrão é 300 segundos.

### Aba Web Cron

![web cron setting](../../../pt/images/maintenance/scheduled-tasks-configuration/03-webcron-tab.png)

- **Web Cron** Desabilitado é o padrão. Quando habilitado, requer um hash para acionar a tarefa. Antes do primeiro salvamento, há uma mensagem indicando que uma chave é necessária. Após o salvamento, há um campo contendo uma URL de link Webcron para copiar.

*Traduzido por openai.com*
