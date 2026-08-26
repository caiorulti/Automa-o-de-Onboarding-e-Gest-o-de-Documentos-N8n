📌 Sobre o Projeto
Em processos de implantação e onboarding de clientes, o envio manual de documentos (como certificados digitais, dados cadastrais e planilhas de produtos) gera gargalos operacionais e erros de organização.

Esta automação monitora respostas recebidas em um Google Forms/Sheets, realiza a verificação de duplicidade de pastas no Google Drive, baixa dinamicamente os anexos enviados e os organiza em diretórios individuais por cliente. Por fim, valida a conclusão da tarefa diretamente na planilha de controle.

🎯 Objetivo
Eliminar tarefas manuais: Automatizar o download e upload de arquivos enviados via formulário.

Padronizar a organização: Garantir que todo cliente tenha sua pasta própria criada no Google Drive com nomenclatura padronizada.

Evitar duplicidade: Verificar a existência de pastas antes de criar novos diretórios.

Visibilidade operacional: Atualizar o status do processo na planilha para acompanhamento da equipe de atendimento e implantação.

🛠️ Estrutura do Workflow (Como Funciona)
Gatilho de Entrada (Google Sheets Trigger): Detecta em tempo real quando um novo formulário de cadastro é preenchido.

Filtragem de Status (Filter): Garante que apenas novos registros sem status de processamento entrem na esteira.

Busca de Diretório (Search Files and Folders): Consulta o Google Drive para verificar se o cliente já possui uma pasta criada.

Decisão Condicional (If):

Se a pasta existir: Redireciona o fluxo sem recriar o diretório.

Se a pasta NÃO existir: Cria a pasta com o nome do cliente.

Manipulação do Anexo (Download & Upload): Extrai a URL/ID do anexo vindo da resposta do formulário, realiza o download do arquivo binário e envia direto para a pasta do cliente.

Finalização (Update Row): Marca a linha da planilha correspondente como Concluído usando a coluna Carimbo de data/hora como chave única de busca.

🧰 Tecnologias Utilizadas
n8n (Workflow Automation Engine)

Google Sheets API

Google Drive API

JavaScript (para manipulação e regex de parâmetros binários/IDs)

👥 Para Quem Esse Projeto é Interessante?
Equipes de Customer Success & Onboarding: Que precisam coletar e organizar documentos de novos clientes sem perda de tempo.

Empresas de Implantação de E-commerce/ERP: Que recebem planilhas de cadastro e certificados digitais frequentemente.

Desenvolvedores & Analistas de Automação: Que buscam templates funcionais de integração de APIs do ecossistema Google no n8n.

Operações de BPO & Suporte: Que necessitam de trilha de auditoria e status de tarefas atualizados em tempo real.
