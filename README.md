# GitHub Asset Catalog — zaysauro

Inventário inicial dos repositórios da conta, criado em 2026-11-28 para orientar reaproveitamento de código entre Sofia, OpenBot, Vision Intelligence, Vozual e produtos Cadena.

## Regras desta auditoria

- Não apagar, arquivar, renomear, transferir nem reescrever repositórios.
- Não alterar projetos de produção como Amparo, CRM Vendas ou Cadena BI.
- Não copiar código de um projeto para outro antes de revisar licença, dependências, segurança e compatibilidade.
- Não versionar tokens, arquivos .env, dados pessoais, backups ou dumps.
- Distinguir repositório próprio de fork GitHub: o campo fork do objeto REST é a evidência. A listagem por afiliação não expõe esse campo.
- Esta é uma triagem baseada em metadados, árvores de arquivos e documentação; não equivale a auditoria de segurança ou execução de testes.

## Prioridades de reaproveitamento

| Prioridade | Repositório | Evidência observada | Decisão |
|---|---|---|---|
| P0 | [Sofia](https://github.com/zaysauro/Sofia) | Repositório baseado no código do llama.cpp; CMake, GGML, Metal e múltiplos backends. | Tratar como runtime local de inferência. Não duplicar motor. Verificar divergência do upstream antes de atualizar. |
| P0 | [Vozual](https://github.com/zaysauro/Vozual) | MVP Python com prosódia, volume, pitch, tremor, eventos, CLI, player e formato VZL; licença MIT. | Manter módulo independente e integrar via API/SDK ao Sofia/Vision. |
| P0 | [audio-bridge](https://github.com/zaysauro/audio-bridge) | Next.js API de transcrição; Whisper via provedor remoto, Vercel Blob e API key opcional. | Reutilizar como serviço remoto opcional; não confundir com transcrição offline. Reforçar autenticação, cotas, retenção e isolamento antes de multi-tenant. |
| P1 | [Vision-Intelligence](https://github.com/zaysauro/Vision-Intelligence) | Repositório quase vazio; apenas README inicial. | Construir o produto aqui, sem fingir que já existe implementação. |
| P1 | [qwen-autonomous-agent](https://github.com/zaysauro/qwen-autonomous-agent) | Repositório quase vazio; README inicial. | Especificar primeiro; não usar como dependência até haver código e testes. |
| P1 | [second-brain-local](https://github.com/zaysauro/second-brain-local) | Repositório quase vazio; README inicial. | Definir armazenamento, indexação, recuperação, proveniência e exclusão antes de integrar. |
| P1 | [openbot-workspace](https://github.com/zaysauro/openbot-workspace) | Repositório estava vazio no momento da auditoria. | Este catálogo passa a ser seu documento inicial. |
| P1 | [DOS-LLM](https://github.com/zaysauro/DOS-LLM) | Transformer byte-level treinado do zero; PyTorch; runtime DOS ainda futuro. | Manter separado. Não usar como LLM geral da Sofia. |
| P2 | [Amparo](https://github.com/zaysauro/Amparo) | CRM Next.js/Supabase com RLS, testes, scripts de homologação e documentação. | Código sensível: consumir componentes genéricos somente após revisão; preservar isolamento e política Monday read-only. |
| P2 | [cadena-crm-vendas](https://github.com/zaysauro/cadena-crm-vendas) | CRM de vendas baseado na arquitetura Amparo; RLS, testes, API v2 e política de deploy documentada. | Não misturar com Amparo; usar como referência para padrões de segurança e integração. |
| P2 | [cadena-imoveis-powerbi](https://github.com/zaysauro/cadena-imoveis-powerbi) | Monorepo Cadena BI, inventário/auditoria Monday, paridade Power BI e testes. | Reaproveitar somente bibliotecas e padrões não acoplados a dados da Cadena. |
| P2 | [audio-bridge-cadena](https://github.com/zaysauro/audio-bridge-cadena) | Variante de AudioBridge com identidade visual Cadena. | Evitar manter dois motores de transcrição; avaliar se deve ser apenas configuração/tema do serviço base. |
| P2 | [andaluz3d](https://github.com/zaysauro/andaluz3d) | Tour 3D estático em Three.js, HTML e JSON de planta. | Referência de visualização 3D imobiliária; independente de Sofia. |

## Arquitetura recomendada

### Sofia — núcleo de execução local
- Usar o runtime llama.cpp já mantido no repositório Sofia.
- Separar inferência, memória, ferramentas e interface.
- Tratar Qwen como modelo selecionável, não como dependência fixa.
- Antes de atualizar o fork, comparar commits locais com upstream e preservar patches próprios.

### Visão e mídia
- Vision-Intelligence deve ser o serviço de percepção multimodal: imagem, vídeo, screenshot, OCR e interpretação de UI.
- Vozual deve continuar como motor de legenda contextual/afetiva, com contrato VZL estável.
- AudioBridge deve ser adaptador remoto opcional; definir uma interface de transcrição comum para backend local e remoto.

### Agentes e memória
- qwen-autonomous-agent: protótipo de orquestração/planejamento, sem acoplamento direto ao CRM.
- second-brain-local: memória com fontes, timestamps, embeddings, política de retenção e exclusão.
- OpenBot: camada de execução e automação com aprovação explícita para ações externas ou destrutivas.

### Cadena
- Amparo, CRM Vendas e Cadena BI continuam projetos separados.
- Nunca compartilhar banco, segredos, usuários ou permissões entre produtos por conveniência.
- Integração por APIs/MCP com RBAC/RLS e logs; preferir leitura por padrão.
- Não transportar dados reais para projetos experimentais.

## Riscos e decisões técnicas

1. AudioBridge não é totalmente local: o README informa uso de Whisper via Groq e armazenamento temporário no Vercel Blob. Criar backend local compatível antes de prometer modo offline.
2. Vozual não é streaming ainda: o README documenta pipeline por arquivo e roadmap de streaming; não anunciar baixa latência em tempo real até implementar e medir.
3. Emoção semântica no Vozual é opcional: heurística cobre sinais acústicos; valência/emoção depende de backend adicional.
4. Sofia é código de inferência, não o app Sofia: separar runtime upstream da aplicação pessoal e acompanhar licenças de dependências.
5. Forks: confirmar sempre fork, parent e source via API de metadados antes de sincronizar upstream. Um nome de repositório na conta não prova que seja fork.
6. Segurança: executar secret scanning, revisar permissões, endpoints e políticas de dados antes de qualquer publicação ou integração.

## Inventário da conta

A listagem consultada retornou 96 repositórios próprios/acessíveis com afiliação owner. A lista abaixo é inventário nominal; nem todos foram submetidos a leitura de código nesta primeira triagem.

~~~text
agenda-cultural-api
airbnb
Airbnb-Manager
Amparo
andaluz3d
AnyPS5
audio-bridge
audio-bridge-cadena
BadNotes
betterimg
bruno.github.io
cadena
cadena-academy
cadena-crm-vendas
cadena-financeiro-locacao
cadena-imoveis-powerbi
Cadena-Lia-Chatbot
casal
CL4R1T4S
CloseCircle
CoffeepixelApp
collectify
crm-geral
crm-imobiliario
CRM_Completo
demo-garimpos-do-bau
domore
DOS-LLM
DropForge
Durkheim_Game
eagoraein
evoce
Fluourishly
formulariomcmv
freshair
imobiliaria-toolkit
imovel-toolkit
InventorySystem
kumo-mailer
kumo-studio-ai
kumo-website
leadscraper
lexbrasil
Limitae---versa-o-pronta
Lina-Cadena
local_data_lake
l_formulario_mcmv
mandy
MeuCaixa
MeuPedido
MeuSebo
MondayClone
MyTunes
NaBagagem
NaBagagem-App
NaBagagem-Web
obrunodosimoveis
open-capcutter
openbot-workspace
oquesera
pataperto
pokedeck
pokemonvr
PrideEstoque
pridesistemaestoque
pride_simulador
qr-barcode-generator
qwen-autonomous-agent
raking-cadena-mcmv
ranking-cadena-vendas
ranking-feirao-amparo
relatorios-loca-o
retroplayer
retroverse-vr
SantaPancadaria
second-brain-local
smart-radio
socialrpg
Sofia
SubDinam
superintelligence
Tally
tally-ios
tally-web
TaskTracker
test
tubo
tuesday
VinylHaven
Vision-Intelligence
Vozual
wa-archive
windows-projects
WindowsDinamicIsland
y_formulario_mcmv
zaysauro
~~~

## Próximas ações recomendadas

1. Completar leitura dos metadados REST para registrar fork, parent, source, licença, atividade e tamanho.
2. Auditar dependências, workflows, exposição de segredos e testes dos repositórios prioritários.
3. Fazer comparação upstream de Sofia/llama.cpp sem merge automático.
4. Definir contratos OpenAPI/JSON para Vision, Vozual, AudioBridge e memória local.
5. Só então abrir PRs de integração; nunca copiar módulos diretamente para projetos Cadena em produção sem revisão.

## Fontes e método

- GitHub REST API: [Get a repository](https://docs.github.com/en/rest/repos/repos#get-a-repository) — os campos parent e source são fornecidos quando fork=true.
- Repositórios e arquivos foram consultados diretamente na conta zaysauro em 2026-11-28.
- As decisões refletem READMEs, manifests e árvores de arquivos efetivamente lidos; itens não inspecionados estão marcados como triagem pendente.


## Auditoria de forks e mapa de reaproveitamento

A identificação completa dos forks oficiais e a avaliação dos projetos com maior potencial de reaproveitamento estão em [REUSE-MAP-2026-11-28.md](REUSE-MAP-2026-11-28.md). O relatório confirma 5 forks oficiais entre os 96 repositórios acessíveis e documenta as oportunidades em oquesera, local_data_lake, open-capcutter, Vozual, AudioBridge e freshair.


## Análise técnica do Oquesera

A análise de MCP, autorização multi-tenant, aprovações, RAG, memória, automações e Mastra — com plano de adoção para Sofia e OpenBot — está em [OQUESERA-ADOPTION-REVIEW-2026-11-28.md](OQUESERA-ADOPTION-REVIEW-2026-11-28.md). Decisão: aproveitar padrões e componentes isolados; não duplicar o servidor MCP nem importar o monólito.
