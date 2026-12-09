# FUTEBOL PRO – Versão 1.0

Projeto inicial para um aplicativo Android de análise estatística de futebol, integrado à API-Football.

## O que já está preparado
- Backend Node.js que consulta a API-Football sem expor a chave no aplicativo.
- Endpoint para listar partidas por data.
- Endpoint para consultar estatísticas de uma partida.
- Aplicativo Flutter simples para Android que lista os jogos e permite consultar estatísticas.
- Configuração inicial para publicação do backend no Render.

## Importante
Este pacote é uma base de integração, não um aplicativo publicado nem um APK pronto.
As previsões de vitória, escanteios, cartões e ambas marcam ainda precisam de um módulo de cálculo validado com histórico suficiente. O app não inventa probabilidades quando faltam dados.

## 1. Criar a chave no backend
No painel do Render, crie um serviço Web Node e configure:
- `API_FOOTBALL_KEY`: sua chave privada da API-Football
- `PORT`: normalmente o Render define automaticamente

Use `backend/` como diretório raiz do serviço.

## 2. Publicar o backend
Envie o conteúdo da pasta `backend` para um repositório GitHub e conecte esse repositório ao Render.
Build command: `npm install`
Start command: `npm start`

Depois de publicar, copie a URL HTTPS do serviço.

## 3. Executar o app Flutter
Instale Flutter em um computador ou use um ambiente de desenvolvimento compatível. No celular Android, você pode guardar o projeto no GitHub e editar pelo navegador, mas compilar o APK exige um ambiente com Flutter/Android SDK.

Na pasta `app`, execute:
```bash
flutter pub get
flutter run --dart-define=API_BASE_URL=https://SUA-URL-DO-RENDER
```

## 4. Segurança
- Nunca coloque `API_FOOTBALL_KEY` no código Flutter.
- Nunca envie sua chave em mensagens ou capturas de tela.
- Configure a chave somente nas variáveis de ambiente do Render.

## Próxima etapa
Depois que o backend estiver publicado, implementar o motor estatístico usando dados históricos por equipe e competição, com validação e indicação de confiança/amostra.
