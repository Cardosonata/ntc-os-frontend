🌐 NTC OS — Global Command Center

O NTC OS é o sistema nervoso central e a interface de acesso (Single Sign-On e Intranet) do ecossistema Hub NTC. Desenvolvido para eliminar a latência operacional, este portal unifica a gestão de quatro braços corporativos numa única arquitetura escalável.

🏗️ A Arquitetura do Ecossistema

Este repositório contém o Front-end e o Gateway de Roteamento para as seguintes verticais:

🔵 NCS (Núcleo de Consultoria e Serviços): Motor de vendas B2B, metodologias RevOps e auditorias operacionais (Diagnósticos Express e Pacotes PM).

🟢 ONI Systems: Braço de infraestrutura tecnológica, orquestração de Agentes IA, pipelines n8n e deploy Zero-Touch.

🟠 NaTEC Media: Agência criativa e produtora, operando a "Máquina de Colagem", fatiamento de mídia e distribuição omnichannel.

🟣 SEAP (Simplifica Treinamentos): Operação educacional, gestão do conhecimento corporativo e o ambiente virtual SIEDAP Academy.

⚙️ Funcionalidades Principais (Módulos)

Master Blueprint & Kanban (AFZ): Gestão visual de tarefas e projetos entre departamentos, priorizados por SLAs.

Omniverse (Motor de Tematização): Alteração dinâmica de variáveis CSS globais para campanhas sazonais (ex: Black Friday) com um clique.

Laboratório de Dados (NTC Core): Captura de fluxo de consciência (Segundo Cérebro) sincronizada com o banco de dados.

Gateway de Captação: Landing pages integradas com webhooks para triagem inteligente de leads.

🛠️ Stack Tecnológica

Front-end: HTML5, Tailwind CSS, React (via SPA concept), Lucide Icons, Chart.js.

Back-end & Orquestração (Integrado): Node.js, Express, Prisma ORM, PostgreSQL (via Supabase), n8n (Webhooks).

Gestão de Dados: Python (Pandas) para rotinas ETL de higienização de leads.

🚀 Como Executar Localmente

Para rodar o NTC OS no seu ambiente de desenvolvimento:

Clone o repositório:

git clone [https://github.com/Cardosonata/ntc-os-frontend.git](https://github.com/Cardosonata/ntc-os-frontend.git)


Entre no diretório:

cd ntc-os-frontend


Inicie o servidor local Node.js:

node server.js


(O portal estará disponível em http://localhost:3000)

Arquitetura de Dados e Gestão Estratégica Hub NTC © 2026 Desenvolvido por Natã Cardoso
