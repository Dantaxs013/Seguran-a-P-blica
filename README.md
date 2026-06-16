# Seguranca-Publica
Visão Geral
Este projeto acadêmico foi desenvolvido com o objetivo de aplicar Inteligência Artificial no mapeamento e análise da Segurança Pública na região da Baixada Santista. A plataforma coleta dados regionais e utiliza algoritmos de IA para processar as informações, oferecendo uma visão clara das manchas criminais e auxiliando na compreensão dos índices de risco através de painéis interativos e mapas.

Principais Funcionalidades:
Extração e Processamento com IA: Automação na coleta da base de dados de segurança pública da Baixada Santista e uso de inteligência artificial para apuração, limpeza e estruturação das informações.
Mapeamento Geoespacial de Risco: Visualização interativa dos dados em mapa (MapView), permitindo a identificação visual de áreas com maior incidência de ocorrências (mapa de calor/mancha criminal).
Painel de Insights Inteligentes: Um módulo dedicado (AI Insights) que traduz os dados brutos em análises textuais e preditivas geradas pela IA, facilitando a interpretação estatística.
Filtros Avançados e Estatísticas: Ferramentas para que o usuário possa segmentar as ocorrências por município, período ou tipo de crime, com atualização em tempo real dos painéis estatísticos.

Arquitetura e Tecnologias
O sistema foi projetado com uma divisão clara de responsabilidades:
Front-end (Interface): Construído em React com Vite e estilizado com Tailwind CSS. A interface conta com painéis dinâmicos e componentes modernos para garantir uma navegação fluida e intuitiva ao analisar os mapas e gráficos.
Back-end e Inteligência Artificial: Desenvolvido em Python, responsável por fazer a ponte de comunicação e executar os modelos analíticos (ai_model.py) que processam o volume de dados criminais.
