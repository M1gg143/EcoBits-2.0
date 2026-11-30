EcoBIts — versão atualizada do MVP Brasil

O que mudou nesta versão
- Removida a seção de cadastro/login do site. O e-mail permanece apenas no formulário de contato.
- Adicionado o Guia Inteligente de Descarte: a pessoa escolhe o eletrônico e seu estado, recebe orientações práticas e pode aplicar o filtro correspondente aos pontos de coleta.
- Adicionado ordenamento por proximidade: ao permitir a localização, os pontos EcoBIts aprovados que tenham latitude/longitude são ordenados do mais próximo ao mais distante e mostram a distância aproximada.
- Mantida a leitura de pontos aprovados no Supabase e a integração com Google Maps.
- Mantidos filtros por cidade/nome e por material.

Arquivos
- index.html: interface e conteúdo.
- styles.css: estilos e responsividade.
- script.js: mapa, filtros, guia de descarte e cálculo de distância.
- config.js: URL/chave pública do Supabase e chave do Google Maps.
- supabase_schema.sql: estrutura inicial do banco e políticas.

Configuração
1. Crie o projeto no Supabase.
2. Execute supabase_schema.sql no SQL Editor.
3. Preencha config.js com Project URL e chave pública (anon/publishable).
4. No Google Cloud, habilite Maps JavaScript API e Geocoding API, configure faturamento e restrinja a chave por domínio e API.
5. Abra o projeto por servidor local (Live Server ou python -m http.server 5500), não por file://.

Como publicar pontos
- Esta versão não oferece cadastro de conta nem formulário público para sugerir pontos.
- Cadastre os pontos reais pela área administrativa do Supabase.
- Só marque status='verified' depois de verificar o estabelecimento, endereço, telefone e materiais aceitos.
- Para ordenar por proximidade e desenhar marcadores, preencha latitude e longitude.

Importante
- O Google Maps continua oferecendo pesquisa externa mesmo sem chave, mas os marcadores próprios exigem a API configurada.
- A distância é uma estimativa em linha reta; o link Como chegar abre a rota no Google Maps.
- A chave service_role do Supabase nunca deve ser colocada em config.js ou no navegador.
- Antes de produção, revise políticas RLS, LGPD, termos, privacidade, backups e limites/custos das APIs.
