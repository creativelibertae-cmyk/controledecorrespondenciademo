# Controle de Correspondencias para Portaria

Sistema web responsivo para controlar recebimento, aviso, historico e retirada de encomendas em condominios.

## Stack

- Node.js + Express
- SQLite com persistencia em `data/condominio.sqlite`
- HTML, CSS e JavaScript puro no frontend
- Upload de fotos com preview
- Webcam/camera direta pelo navegador
- Login simples por porteiro
- Notificacao real por Twilio ou Z-API quando configurada
- Analise de foto por Claude Vision quando configurada

## Como rodar

1. Instale as dependencias:

```bash
npm install
```

2. Inicie o servidor:

```bash
npm start
```

3. Abra no navegador:

```text
http://localhost:3000
```

## Configuracao de WhatsApp/SMS e IA

Copie `.env.example` para `.env` e preencha as credenciais desejadas.

Para manter somente aviso na tela:

```text
NOTIFICATION_PROVIDER=screen
```

Para SMS/WhatsApp via Twilio:

```text
NOTIFICATION_PROVIDER=twilio
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_FROM=...
```

Para WhatsApp via Z-API:

```text
NOTIFICATION_PROVIDER=zapi
ZAPI_INSTANCE_ID=...
ZAPI_TOKEN=...
ZAPI_CLIENT_TOKEN=...
```

Para WhatsApp oficial via Meta Cloud API:

```text
NOTIFICATION_PROVIDER=meta
META_GRAPH_VERSION=v20.0
META_WHATSAPP_TOKEN=...
META_WHATSAPP_PHONE_NUMBER_ID=...
META_WHATSAPP_TEMPLATE=
META_WHATSAPP_LANGUAGE=pt_BR
```

No ambiente de teste da Meta, deixe `META_WHATSAPP_TEMPLATE` vazio para enviar texto simples ao numero de teste permitido. Em producao, use um template aprovado.

Para leitura da foto por IA:

```text
ANTHROPIC_API_KEY=...
ANTHROPIC_MODEL=claude-3-5-sonnet-latest
```

## Acesso inicial

- Usuario: `admin`
- Senha: `admin123`

Tambem existe um porteiro de exemplo:

- Usuario: `porteiro`
- Senha: `123456`

## Estrutura

```text
src/
  server.js       Backend Express, rotas, SQLite e uploads
public/
  index.html      Interface principal
  styles.css      Visual responsivo da portaria
  app.js          Regras de tela, filtros, webcam, notificacoes e impressao
uploads/          Fotos das encomendas
data/             Banco SQLite criado automaticamente
```

## Funcionalidades entregues

- Cadastro de moradores/unidades com nome, apartamento, telefone e e-mail
- Login por porteiro
- Relogio em tempo real no cabecalho
- Registro de encomenda com data/hora automatica
- Transportadora, porteiro recebedor, codigo de rastreio/QR e observacoes
- Upload com preview e captura por camera
- Notificacao visual automatica ao registrar
- Status pendente, recebido e retirado
- Confirmacao de retirada com assinatura digital
- Impressao termica de comprovante de retirada
- Historico completo por unidade em timeline
- Busca e filtros por texto, status, unidade e alerta
- Alertas de encomendas com mais de 3, 5 ou 7 dias
- Relatorio mensal por unidade com tela pronta para imprimir/salvar em PDF
- Download de PDF mensal por unidade gerado pelo backend
- PWA basico instalavel e com cache inicial
- Dashboard no estilo PortaFacil, com cards, ultimas encomendas e pendencias

## Melhorias futuras

- Integrar WhatsApp/SMS real com Twilio, Z-API ou provedor local.
- Adicionar leitura por IA da foto usando GPT com visao para sugerir transportadora, codigo e observacoes.
- Usar PostgreSQL em producao com backups automaticos.
- Criar permissoes por perfil: sindico, zelador, porteiro e administradora.
- Enviar lembretes automaticos de encomendas paradas.
- Adicionar dashboard de SLA por transportadora e unidade.
