# ⚖️ SK Jurídico — MANUAL ÚNICO (todos os manuais juntos, sem repetição)

> Feito em 18/12 juntando os manuais 1.0, 1.2, 1.3, 1.3/1.4, 1.5 e 1.7. Quando o mesmo assunto aparece em várias versões, fica **só a versão mais nova** (as "Novidades" de cada versão foram somadas). No fim: o relatório de correções e o mapa de rotas do 1.7.6.

## 📑 Índice

1. Visão Geral — versões 1.0, 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
2. Novidades v1.7.0 — versões 1.3.0, 1.3/1.4, 1.5, 1.7
3. Estrutura de Pastas — versões 1.0, 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
4. Instalação Local (sem Replit) — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
5. Variáveis de Ambiente — versões 1.0, 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
6. Como Usar o Assistente Principal — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
7. Editor TipTap — Formatação ABNT Corrigida — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
8. Formatação ABNT Automática — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
9. Templates de Petição por Área do Direito — versões 1.7
10. Modo Colaborativo — Múltiplos Advogados — versões 1.7
11. Busca de Jurisprudência + Geração Automática de Peças — versões 1.7
12. Calendário de Prazos Processuais — versões 1.7
13. Notificações Push de Movimentações — versões 1.7
14. Assinatura Digital ICP-Brasil — versões 1.7
15. Integração Nativa PJe — versões 1.7
16. Importação de Arquivos — versões 1.0, 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
17. Exportação para Word (DOCX) com Template — versões 1.3/1.4, 1.5, 1.7
18. Biblioteca de Ementas — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
19. Histórico de Gerações de IA — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
20. Busca de Jurisprudência — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
21. Assistente de Código Web — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
22. Configurações — Chaves de API — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
23. Dark Mode Azul-Marinho (Navy) — Alto Contraste — versões 1.7
24. PWA — Instalação no Celular/Desktop — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
25. Google Drive — Envio de Documentos — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
26. Integrações com Sistemas Judiciais — versões 1.3/1.4, 1.5, 1.7
27. Referência Completa da API — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
28. Proteção por Senha — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
29. Guia EAS — Build APK via Expo Cloud — versões 1.7
30. Guia Capacitor — Build APK Local — versões 1.7
31. Guia Desktop — Executável Electron — versões 1.7
32. GitHub Actions — CI/CD Automático — versões 1.5, 1.7
33. Troubleshooting — versões 1.7
34. Roadmap Futuro (v1.8.0+) — versões 1.2, 1.3.0, 1.3/1.4, 1.5, 1.7
35. Guia Completo — Versão Independente (Sem Replit) — versões 1.7
36. Tecnologias Utilizadas — versões 1.0
37. Configuração do Banco Neon (Gratuito) — versões 1.0
38. Como Rodar Localmente (fora do Replit) — versões 1.0
39. Como Buildar para Produção — versões 1.0
40. Como Testar — versões 1.0
41. Como Salvar e Testar Configurações — versões 1.0
42. Voz e TTS — versões 1.0
43. Preparação para Versão Mobile / PWA — versões 1.0
44. Independência do Replit (Produção sem Replit) — versões 1.0
45. Gerar ZIP do Projeto — versões 1.0
46. O que Foi Mantido da Estrutura Original — versões 1.0
47. O que Foi Adicionado / Melhorado — versões 1.0
48. O que Pode Ser Melhorado Futuramente — versões 1.0
49. Uso de Ementas como Referência para IA — versões 1.2, 1.3.0, 1.3/1.4, 1.5
50. Exportação para Word (DOCX) — versões 1.2, 1.3.0
51. Painel Administrativo — versões 1.2, 1.3.0, 1.3/1.4, 1.5
52. Capacitor — Build Android/iOS (tema navy) — versões 1.2, 1.3.0, 1.3/1.4, 1.5
53. Novidades v1.1.0 e v1.2.0 — versões 1.2
54. Novidades por Versão — versões 1.3.0, 1.3/1.4, 1.5
55. Referência Rápida de Provedores de IA — versões 1.3.0, 1.3/1.4, 1.5
56. Guia de Integrações Judiciais — versões 1.3.0, 1.3/1.4, 1.5
57. SyncStorage — Armazenamento Local Resiliente — versões 1.3/1.4, 1.5
58. Standalone & APK Android — v1.5.0 — versões 1.3/1.4, 1.5
59. Desktop — Executável Windows/macOS/Linux (Electron) — versões 1.5
60. EAS — Build APK na Nuvem (sem Android Studio) — versões 1.5

## 1. Visão Geral

O **SK Jurídico** é um assistente jurídico com IA voltado para advogados brasileiros. Ele gera petições, minutas, pareceres e outros documentos jurídicos com formatação ABNT automática, usando modelos de linguagem como Gemini, OpenAI, Groq, Perplexity e qualquer provedor compatível com OpenAI.

**Princípio fundamental:** todas as chaves de API são configuradas pelo próprio usuário. O sistema nunca usa chaves de terceiros, garantindo privacidade e controle total sobre os dados.

### Arquitetura geral

```
Usuário ──► Frontend React/Vite (porta configurável via PORT)
                │
                ▼
           API Express 5 (porta 8080 ou PORT)
                │
         ┌──────┴───────┐
         ▼              ▼
   PostgreSQL      FileStorage (JSON)
   (produção)      (LOCAL_MODE=1 ou ELECTRON_MODE=1)
```

---

## 2. Novidades v1.7.0

### Autenticação JWT + Multi-usuário
- `POST /api/auth/register` — cria conta com nome, email, senha
- `POST /api/auth/login` — retorna JWT válido por 7 dias
- `GET /api/auth/me` — retorna usuário autenticado
- `GET /api/auth/verificar-oab` — verifica número OAB via CFOAB/TJ
- `POST /api/auth/refresh` — renova token expirado

### Prazos Processuais com Push Notifications
- `GET /api/prazos` — lista prazos do usuário (filtros por status, urgência)
- `POST /api/prazos` — cria novo prazo com metadados do processo
- `PUT /api/prazos/:id` — edita prazo existente
- `DELETE /api/prazos/:id` — remove prazo
- `POST /api/prazos/notificar` — dispara notificação manual
- `POST /api/fcm/subscribe` — registra token FCM do dispositivo
- Notificações automáticas 3 dias, 1 dia e no dia do prazo

### Assinatura Digital (BirdID / VIDaaS / ICP-Brasil)
- `POST /api/assinatura/birdid/token` — obtém token BirdID via OAuth2
- `POST /api/assinatura/birdid/assinar` — assina documento com certificado A3 na nuvem
- `POST /api/assinatura/vidaas/assinar` — assina via VIDaaS (Serpro)
- `POST /api/assinatura/verificar` — verifica assinaturas digitais existentes

### PJe — Integração com Tribunal
- `POST /api/pje/login` — autentica no PJe do tribunal
- `POST /api/pje/upload-peticao` — envia petição para processo no PJe
- `GET /api/pje/process/:numero` — consulta dados do processo

### Google Drive — Sincronização Completa
- `GET /api/drive/sync/listar` — lista documentos no Drive
- `POST /api/drive/sync/upload` — sobe documento com metadados jurídicos
- `GET /api/drive/sync/baixar/:fileId` — baixa documento do Drive
- `GET /api/drive/oauth/url` — inicia fluxo OAuth2 para autorização

### Escritório (Multi-usuário)
- Página `/escritorio` — gerencia equipe, plano e permissões
- Perfis: Sócio, Associado, Estagiário, Administrativo
- Cada membro tem suas próprias chaves de API e histórico

### Service Worker v3 + Offline
- Cache offline completo (documentos, prazos, jurisprudência)
- Background Sync para documentos criados offline
- Push notifications via FCM (Firebase Cloud Messaging)
- Instalação PWA melhorada com ícones e splash screen

### Outras Melhorias v1.4.0
- **TipTap v3**: `preserveWhitespace: 'full'` no setContent — formatação ABNT 100% preservada
- **OCR de imagens**: Vision API melhorada + fallback com metadados + guia de alternativas
- **Upload**: Aceita agora JPG, PNG, GIF, WebP, TIFF, BMP, HEIC, ODT, EPUB
- **Mobile**: Tabs horizontais roláveis, textarea sem zoom no iOS, botões maiores
- **SyncStorage**: IndexedDB + localStorage com API unificada para offline
- **Integrações**: e-SAJ, PROJUDI, SEEU, Eproc, PJud — config e status unificados
- **local-config.ts**: FCM, BirdID, VIDaaS, JWT, Drive OAuth2 como campos typed
- **Capacitor APK**: Config completa para Android (SDK 26+) e iOS (14+)

---

### T001 — Importação universal de arquivos
- Suporte a imagens (OCR), áudio e vídeo além de PDF/DOCX/TXT
- Detecção automática de tipo por extensão e MIME type

### T002 — Dark mode navy aprimorado
- Tema azul-marinho profissional (#0f172a) com alto contraste
- Variáveis CSS `--navy-*` para consistência em todos os componentes

### T003 — TipTap: preservação de formatação
- `preserveWhitespace: "full"` no parseOptions
- `keepOnSplit: false` em todos os marks (bold, italic, link, color)
- Sem limpeza de estilos inline ao editar

### T004 — Painel de banco de dados
- Console SQL admin completo (qualquer operação)
- Visualização de tabelas, colunas e contagem
- Reconexão dinâmica com nova URL

### T005 — Detecção automática de chaves por prefixo
- `sk-` → OpenAI, `AIza` → Google/Gemini, `gsk_` → Groq, `pplx-` → Perplexity
- `xai-` → xAI/Grok, `ant-` → Anthropic, `or-` → OpenRouter
- Endpoint `POST /api/settings/key-detect` retorna provedor e campo correto

### T006 — Jurisprudência expandida
- Busca direta STF via API ElasticSearch pública (resultados completos)
- Busca direta STJ via SCON (parser HTML + fallback URL)
- Busca direta TST via API pública
- Consulta de andamentos TJSP (processo individual)
- Todos os endpoints incluem `fallbackUrl` para acesso manual

### T007 — Export DOCX com template ABNT real
- Parser HTML semântico (h1/h2/h3, p, li, strong, em)
- Times New Roman 12pt, espaçamento 1,5 (360 twips)
- Margens ABNT: 3cm superior/esquerda, 2cm inferior/direita
- Recuo de 1,25cm na primeira linha dos parágrafos
- Cabeçalho de template configurável (via `word_template_header` no banco)
- Títulos detectados automaticamente em caixa alta centralizada

### T008 — Layout mobile
- Botões maiores (min-height 44px) para toque
- Painel horizontal → vertical em telas < 768px
- Safe area insets para iPhone com notch

### T009 — SyncStorage lib
- Nova lib `@workspace/sync-storage` no monorepo
- localStorage + IndexedDB fallback + Map em memória
- API: `get`, `set`, `delete`, `getJson`, `setJson`, `getOr`, `getAll`, `has`, `clear`
- Singleton global `syncStorage` + helpers `skStorage.*`

### T010 — Capacitor APK com tema navy
- Cores atualizadas: `#0f172a` (navy) no SplashScreen, StatusBar, iOS
- Android SDK 26-34, APK release
- Sem dependência alguma da Replit

### T011 — Integrações sistemas judiciais
- e-SAJ: consulta pública de andamentos TJSP/TJBA/TJSC/TJCE
- PROJUDI: links diretos TJGO/TJPR/TJAM
- eProc: consulta TRF4/TRF5
- PJud: STJ pesquisa pública
- Credenciais salvas por sistema (encrypted no banco)
- Novos endpoints STF/STJ/TST/TJSP com fetch real + fallback

### T012 — OCR Tesseract.js
- Fallback automático quando Google Vision não está configurado
- Suporte a português e inglês
- Funciona em upload individual e em lote
- Instalação: `pnpm --filter @workspace/api-server add tesseract.js`

---

---

### Novidades v1.3.0 (incluídas em v1.5.0)

As melhorias da v1.3.0 (T001–T012) estão todas incluídas. Veja o sumário:
- T001: Importação universal (PDF, DOCX, áudio, vídeo, imagem/OCR)
- T002: Dark mode navy `#0f172a` com alto contraste
- T003: TipTap v3 com preservação total de formatação
- T004: Painel de banco de dados completo (SQL admin)
- T005: Detecção automática de chaves por prefixo
- T006: Jurisprudência: STF + STJ + TST + TJSP (APIs diretas)
- T007: DOCX export ABNT real (Times New Roman, margens CNJ, template)
- T008: Layout mobile (botões ≥ 44px, safe area)
- T009: SyncStorage lib (localStorage + IndexedDB + memória)
- T010: Capacitor APK com tema navy
- T011: Integrações e-SAJ/PROJUDI/eProc/PJud/STF/STJ/TST/TJSP
- T012: OCR Tesseract.js gratuito (sem chave de API)

### Novidades v1.5.0

#### Desktop Electron (NOVO)
- Executável standalone para Windows (.exe), macOS (.dmg) e Linux (.AppImage)
- Backend Express embutido — inicia automaticamente em segundo plano
- Bandeja do sistema, menu nativo, atalhos de teclado
- Atualizações automáticas via electron-updater
- Instalador NSIS para Windows com criação de atalho na área de trabalho
- Preload seguro — intercepta chamadas `/api/*` para o backend local

#### EAS Build APK (NOVO)
- `eas.json` com 3 perfis: development (APK debug), preview (APK release), production (AAB)
- `app.json` com permissões Android e iOS configuradas
- `scripts/build-eas.sh` — build APK na nuvem sem Android Studio
- Suporte a `EXPO_TOKEN` para CI/CD
- Fallback automático para build local via Gradle se EAS não disponível

#### GitHub Actions CI/CD (NOVO)
- `build-android.yml`: APK via Gradle + EAS opcional, upload automático em Releases
- `build-desktop.yml`: Win/Mac/Linux em paralelo via matrix, Release automática
- Build manual via `workflow_dispatch` com seleção de perfil
- Secrets configuráveis para assinatura do APK (keystore)

#### Script `build-apk.sh` atualizado
- Suporte a `CAPACITOR_SERVER_URL` para configurar URL do backend no APK
- Instruções claras para Android Studio quando SDK não está disponível

#### Documentação completa v1.5.0
- MANUAL.md com 28 seções (3 novas: Desktop, EAS, GitHub Actions)
- Seção de configuração do servidor no APK passo a passo
- Tabelas de variáveis de ambiente completas
- Guias de instalação Docker, manual e APK

---

Esta versão implementa 13 melhorias consolidadas no produto.

### 2.0.1 Dark Mode Azul-Marinho Navy (T002)

O modo escuro utiliza um tema **azul-marinho profissional** (WCAG AA):
- `--background: 222 32% 9%` — azul-marinho muito escuro
- `--primary: 213 94% 55%` — azul elétrico (botões/destaques)
- `--foreground: 210 40% 94%` — branco-azulado (contraste ≥ 7:1)
- SplashScreen Capacitor: `backgroundColor: "#0d1526"` com spinner `"#3b82f6"`

Ative em qualquer tela clicando no ícone 🌙 no canto superior direito.

### 2.0.2 TipTap: Botão ABNT e CSS Variables (T003)

- Novo botão **ABNT** na barra de ferramentas do editor: reformata todo o documento para justificado com um clique.
- Toolbar e área de edição agora usam CSS variables (`bg-card`, `bg-muted/50`) em vez de cores hardcoded zinc — garantindo compatibilidade com qualquer tema.
- Tabelas no editor têm estilos dark mode corretos.

### 2.0.3 OCR Local — Tesseract.js (T012)

Instalado o `tesseract.js v5` no servidor. Quando uma imagem é enviada **sem** chave Google Vision configurada:
1. Tenta OCR automático local (PT/EN) com Tesseract.js — sem custo, sem API
2. Só exibe instrução de fallback se o OCR não extrair texto suficiente

### 2.0.4 Upload: Mensagem de Áudio/Vídeo Melhorada (T001)

Ao importar áudio/vídeo, o texto extraído agora inclui:
- Tamanho do arquivo e aviso para arquivos > 25 MB
- Instruções passo-a-passo numeradas para usar o botão "Transcrever Áudio"
- Lista dos provedores compatíveis (OpenAI Whisper, Groq Whisper, Custom)

### 2.0.5 Busca de Jurisprudência: IA Integrada (T006)

A busca por IA em `/jurisprudencia` usa exclusivamente as chaves do próprio usuário (configuradas em Configurações → Chaves IA). Configure pelo menos uma chave (Gemini, OpenAI ou Custom) para usar busca enriquecida por IA. A busca no DataJud CNJ funciona sem IA.

### 2.0.6 Configurações — DB Panel (T004)

Aba **Banco de Dados** em Configurações com:
- Status de conexão em tempo real
- Teste de nova URL (Neon, Supabase, Railway, Render)
- Listagem de tabelas
- Executor de queries SQL (apenas SELECT)
- Guia de configuração Neon gratuito

### 2.0.7 Configurações — Auto-Detecção de Chave (T005)

Aba **Detectar** em Configurações: cole qualquer chave de API e o sistema identifica automaticamente o provedor pelo prefixo (`AIza`, `sk-`, `gsk_`, `pplx-`, `xai-`, `cDZH`, etc.).

### 2.0.8 Configurações — Integrações Jurídicas (T011)

Aba **Tribunais** em Configurações com suporte a:
- **e-SAJ** (TJSP, TJBA, TJSC, TJCE)
- **PROJUDI** (TJGO, TJPR, TJAM e outros)
- **SEEU** — execução penal unificada
- **eProc** (TRF4, TRF5 e tribunais federais)
- **PJud** (STJ)
- **PDPJ/CNJ**

### 2.0.9 SyncStorage Local (T009)

`lib/sync-storage` implementado com:
- IndexedDB como armazenamento primário
- localStorage como fallback automático
- Stores: `kv` (chave-valor), `documents` (docs offline), `history` (histórico IA)
- `initSyncStorage()` migra localStorage → IndexedDB na inicialização

### 2.0.10 Capacitor — Config APK Android/iOS (T010)

`capacitor.config.ts` criado na raiz com:
- `appId: "com.skjuridico.app"` · `appName: "SK Jurídico IA"`
- Suporte a `SERVER_URL` para APK conectar a servidor remoto
- SplashScreen azul-marinho (`#0d1526`), StatusBar escura, Keyboard resize
- Build options: `releaseType: "APK"`

Para build APK:
```bash
export SERVER_URL=https://seu-servidor.seu-dominio.com.br
npx cap sync android
npx cap open android   # Android Studio → Build → Generate Signed APK
```

### 2.0.11 Template Export DOCX (T007)

Exportação Word com template funcional:
- Lê template do banco de dados pelo `templateId`
- Substitui variáveis `{{CAMPO}}` no cabeçalho
- Adiciona cabeçalho do template → título → conteúdo ABNT
- Margens ABNT: 3cm esquerda/cima, 2cm direita/baixo
- Fonte Times New Roman 12pt, espaçamento 1,5 (linha 360 twips)

### 2.0.12 Mobile CSS Melhorias (T008)

- Toolbar TipTap: botões com `min-height: 2.5rem` em mobile
- Textarea: `font-size: 16px` — previne zoom iOS
- Tablist rolável horizontalmente sem scrollbar visível
- Tabelas no editor com suporte a dark mode via CSS variables

---

### 2.1 Correção — Formatação TipTap: Títulos e Subtítulos

**Problema corrigido:** os títulos H1/H2/H3 inseridos via barra de ferramentas TipTap estavam sendo exibidos com alinhamento centralizado, contrariando a norma ABNT NBR 6022.

**Correção aplicada:**
- `defaultAlignment` do `TextAlign` alterado de `"justify"` para `"left"` — todos os headings iniciam alinhados à esquerda.
- CSS explícito adicionado: H1 (maiúsculas + negrito + esquerda), H2 (maiúsculas + negrito + esquerda), H3 (negrito + esquerda).
- `legal-formatter.ts` atualizado: seções em caixa alta usam `text-align: left`, seguindo ABNT NBR 6022 §5.3.

### 2.2 Dark Mode — Azul-Marinho Navy (v1.7.0)

O tema escuro utiliza a paleta **azul-marinho profissional** (WCAG AA) com alto contraste:
- `--foreground: 210 40% 94%` — branco-azulado (razão ≥ 7:1 sobre o fundo)
- `--muted-foreground: 215 20% 65%` — texto secundário legível (razão ≥ 4.5:1)
- `--background: 222 32% 9%` — azul-marinho profundo
- `--primary: 213 94% 55%` — azul elétrico, legível sobre fundo escuro

### 2.3 Novo — Modo Colaborativo: Múltiplos Advogados em Tempo Real

Múltiplos advogados editam o mesmo documento simultaneamente via **Server-Sent Events (SSE)** — sem WebSocket externo, funciona em qualquer rede HTTP.

Funcionalidades:
- Criar salas nomeadas e compartilhar por ID ou link
- Avatares coloridos únicos por colaborador
- Sincronização automática a cada 500ms de inatividade
- Histórico das últimas 50 versões por sala
- Salas persistem por 2h após o último acesso

### 2.4 Novo — Templates por Área do Direito (21 templates)

7 áreas: Cível, Criminal, Trabalhista, Família, Previdenciário, Tributário, Constitucional.
3 templates por área = 21 templates pré-configurados prontos para uso.

### 2.5 Novo — Geração Automática de Peças com Jurisprudência

Integra busca no DataJud CNJ, STF, STJ e TST com geração: selecione julgados relevantes e a IA gera a petição citando-os diretamente.

### 2.6 Novo — Calendário de Prazos: Vista Mensal

- Visualização por calendário mensal ou lista cronológica
- Cores por status: verde (cumprido), amarelo (próximo ≤48h), vermelho (vencido)

### 2.7 Novo — Notificações Push PWA/FCM

- Service Worker v1.6.0 com suporte a Web Push API
- Alertas de prazos vencendo em 48h
- Funciona com o app fechado (via PWA instalado)

### 2.8 Novo — Assinatura Digital ICP-Brasil Aprimorada

- Integração BirdID e VIDaaS (certificado em nuvem)
- Hash SHA-256 do documento, exportação assinada em PDF

### 2.9 Novo — Integração PJe OAuth + Peticionamento Automatizado

- Autenticação OAuth 2.0 com o PJe
- Consulta de processos por número CNJ
- Upload de petições diretamente ao processo (TJ, TRF, TRT, TST)

---

### 35.1 Dark Mode Azul-Marinho (Navy)

Tema escuro completamente reformulado — saiu o verde-oliva, entrou o azul-marinho profissional:
- `--background: 222 32% 9%` — fundo azul-marinho escuro
- `--primary: 213 94% 55%` — azul elétrico (botões, destaques)
- `--foreground: 210 40% 94%` — texto branco-azulado (contraste WCAG AA ≥ 7:1)
- Toolbar do TipTap: cores explícitas no dark mode (sem texto invisível)
- SplashScreen Capacitor: `#0d1526` com spinner azul `#3b82f6`
- Manifest PWA: `theme_color: #1e40af`, `background_color: #0d1526`

### 35.2 Salvamento de Chaves de API (Corrigido)

- `handleSave` agora sempre envia **todas** as chaves configuradas, não apenas as modificadas
- Rota `POST /api/settings/env-set` agora persiste as chaves no banco de dados (`storage.setSetting()`) além do arquivo local — as chaves sobrevivem a reinicializações do servidor
- Toast mostra contagem de chaves salvas com mensagem descritiva

### 35.3 Labels "Arquivo" e "Áudio" Sempre Visíveis

Removida a classe `hidden sm:inline` que escondia os textos nos botões de importação em telas menores. Agora os labels são sempre visíveis em qualquer tamanho de tela.

### 35.4 Remoção de Dependência Replit (Correção Crítica)

- Removido fallback `AI_INTEGRATIONS_GEMINI_API_KEY` de `ai.ts` e `jurisprudencia.ts`
- O sistema **nunca** usa variáveis `AI_INTEGRATIONS_*` — apenas chaves do próprio usuário
- Garante que as versões Capacitor, Electron e EAS funcionem 100% sem Replit

### 35.5 Service Worker v1.7.0

- Cache atualizado para `sk-juridico-v1.7.0`
- Versões antigas do cache são limpas automaticamente na ativação
- Offline funciona para rotas estáticas e APIs cacheáveis

### 35.6 Pacotes de Distribuição Atualizados

Três ZIPs limpos gerados (sem node_modules, sem Replit):
- `sk-juridico-v1.7.0-capacitor.zip` — para build APK Android/iOS
- `sk-juridico-v1.7.0-electron.zip` — para build Desktop (exe/dmg/AppImage)
- `sk-juridico-v1.7.0-eas.zip` — para build via Expo Cloud (sem Android Studio)

---

## 3. Estrutura de Pastas

```
sk-juridico/
├── artifacts/
│   ├── api-server/                  # Backend Express 5
│   │   └── src/routes/
│   │       ├── ai.ts                # Geração IA com streaming SSE
│   │       ├── colaborativo.ts      # Modo colaborativo SSE+REST ← NOVO v1.6.0
│   │       ├── prazos.ts            # Calendário + FCM push
│   │       ├── assinatura.ts        # Assinatura digital ICP-Brasil
│   │       ├── pje.ts               # Integração PJe OAuth
│   │       ├── jurisprudencia.ts    # DataJud CNJ + STF/STJ/TST
│   │       ├── crud.ts              # Ementas, histórico, templates
│   │       ├── settings.ts          # Chaves de API
│   │       ├── upload.ts            # Upload PDF/DOCX/OCR/áudio
│   │       ├── integracoes.ts       # e-SAJ, PROJUDI, SEEU, eProc
│   │       └── extra.ts             # Exportação DOCX, Drive
│   ├── assistente-juridico/         # Frontend React + Vite
│   │   └── src/pages/
│   │       ├── legal-assistant.tsx  # Página principal
│   │       ├── colaborativo.tsx     # Modo colaborativo ← NOVO v1.6.0
│   │       ├── templates-juridicos.tsx # 21 templates por área
│   │       ├── prazos.tsx           # Calendário de prazos
│   │       ├── assinatura.tsx       # Assinatura ICP-Brasil
│   │       ├── pje.tsx              # Portal PJe
│   │       └── jurisprudencia.tsx   # Busca jurisprudência
│   └── desktop/                     # Electron (executável nativo)
│       ├── main.js                  # Processo principal
│       ├── preload.js               # Bridge segura
│       └── package.json
├── lib/db/src/schema/index.ts       # Schema Drizzle ORM
├── scripts/
│   ├── build-zips-v160.sh          # Gera 4 ZIPs ← NOVO v1.6.0
│   ├── build-eas.sh                # Build via EAS Cloud
│   ├── build-desktop.sh            # Build Electron
│   └── export-zip.sh               # ZIP genérico
└── MANUAL.md                        # Este manual
```

---

## 4. Instalação Local (sem Replit)

### Pré-requisitos

| Ferramenta | Versão mínima | Instalação |
|-----------|--------------|-----------|
| Node.js | 20+ | https://nodejs.org |
| pnpm | 9+ | `npm install -g pnpm` |
| PostgreSQL | 14+ | https://www.postgresql.org |

> **Sem banco de dados?** Use `LOCAL_MODE=1` — os dados são salvos em arquivo JSON local.

### Passo a passo

```bash
# 1. Extrair / clonar o projeto
unzip sk-juridico-v1.6.0-fonte.zip
cd sk-juridico-v1.6.0-fonte

# 2. Instalar dependências
pnpm install

# 3. Configurar variáveis de ambiente
cat > .env << EOF
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sk_juridico
SESSION_SECRET=troque-por-string-aleatoria-longa
# Ou para uso sem banco:
# LOCAL_MODE=1
EOF

# 4. Aplicar schema no banco
pnpm --filter @workspace/db run push

# 5. Iniciar em desenvolvimento
# Terminal 1:
pnpm --filter @workspace/api-server run dev
# Terminal 2:
pnpm --filter @workspace/assistente-juridico run dev

# 6. Acessar
# http://localhost:3000
```

---

## 5. Variáveis de Ambiente

```env
# ── Banco de dados ──────────────────────────────────────────────────────────
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sk_juridico

# Sem banco (dados em arquivo JSON):
LOCAL_MODE=1
LOCAL_DATA_PATH=./dados-juridico.json   # opcional

# ── Segurança ─────────────────────────────────────────────────────────────
SESSION_SECRET=string-aleatoria-longa-aqui

# ── Servidor ──────────────────────────────────────────────────────────────
PORT=8080
NODE_ENV=production

# ── Modo Desktop (Electron) ───────────────────────────────────────────────
ELECTRON_MODE=1
ELECTRON_DATA_PATH=/caminho/dados.json

# ── Push Notifications (opcional) ────────────────────────────────────────
FCM_PROJECT_ID=seu-projeto-firebase
FCM_SERVER_KEY=sua-chave-fcm

# ── DataJud CNJ (opcional, melhora busca jurisprudência) ─────────────────
DATAJUD_API_KEY=sua-chave-datajud
```

> **Chaves de IA** (Gemini, OpenAI, Groq, etc.) são configuradas pela interface gráfica em **Configurações**, não no `.env`. Cada usuário usa suas próprias chaves.

---

## 6. Como Usar o Assistente Principal

### Fluxo básico

1. Cole texto do cliente, fatos do caso ou dados relevantes no painel esquerdo
2. Selecione o tipo de ação (gerar minuta, resumir, revisar, etc.)
3. Clique em **Gerar com IA**
4. O documento aparece no editor TipTap com formatação ABNT automática
5. Refine via painel de chat à direita
6. Exporte para DOCX com o botão de download

### Ações disponíveis

| Ação | Descrição |
|------|-----------|
| Gerar Minuta | Petição/documento completo a partir dos fatos |
| Resumir | Condensa texto longo em pontos principais |
| Revisar | Corrige erros e melhora redação jurídica |
| Simplificar | Reescreve em linguagem mais clara |
| Analisar | Avalia pontos fortes/fracos do argumento |
| Refinar | Melhora o documento já no editor |
| Modo Estrito | Geração objetiva e técnica |
| Modo Redação | Estilo formal acadêmico ABNT |
| Modo Interativo | IA faz perguntas de esclarecimento antes de gerar |

---

## 7. Editor TipTap — Formatação ABNT Corrigida

### Correções v1.6.0

**Antes (bug):** todos os títulos H1/H2/H3 apareciam centralizados ao serem inseridos via barra de ferramentas.

**Após (correto — ABNT NBR 6022):**

| Nível | Alinhamento | Caixa | Peso |
|-------|------------|-------|------|
| H1 | Esquerda | MAIÚSCULAS | Negrito |
| H2 | Esquerda | MAIÚSCULAS | Negrito |
| H3 | Esquerda | Normal | Negrito |
| Parágrafos | Justificado | Normal | Normal |

### Como funciona internamente

```
TextAlign.configure({
  defaultAlignment: "left",      ← corrigido (era "justify")
  alignments: ["left","center","right","justify"],
})
```

```css
/* CSS aplicado automaticamente */
[&_.ProseMirror_h1]:text-left [&_.ProseMirror_h1]:uppercase
[&_.ProseMirror_h2]:text-left [&_.ProseMirror_h2]:uppercase
[&_.ProseMirror_h3]:text-left
```

### Barra de ferramentas

| Controle | Função | Atalho |
|----------|--------|--------|
| **N** | Negrito | Ctrl+B |
| *I* | Itálico | Ctrl+I |
| U̲ | Sublinhado | Ctrl+U |
| 🖊 | Realce colorido | — |
| Tamanho | Fonte em pt | — |
| H1 H2 H3 | Títulos | — |
| ≡ = | Alinhamento | — |
| 🔗 | Inserir link | — |
| ⊞ | Tabela | — |
| 🎨 | Cor do texto | — |

---

## 8. Formatação ABNT Automática

O arquivo `legal-formatter.ts` converte o texto da IA em HTML formatado ABNT:

| Elemento | Estilo aplicado |
|---------|----------------|
| Parágrafos | `text-indent: 4cm`, `text-align: justify`, `line-height: 1.5` |
| Seções (ALL CAPS) | `text-align: left`, negrito, maiúsculas, sem recuo ← **corrigido v1.6.0** |
| Citações longas | recuo 4cm bilateral, fonte 10pt, itálico |
| Fecho (`Nestes termos...`) | sem recuo, justificado |
| Local e data | alinhado à direita |

### Seções reconhecidas automaticamente

`DOS FATOS`, `DO DIREITO`, `DA JURISPRUDÊNCIA`, `DOS PEDIDOS`, `EXMO. SR. DR.`, `EXCELENTÍSSIMO`, `DA COMPETÊNCIA`, `DA LEGITIMIDADE`, `DA FUNDAMENTAÇÃO JURÍDICA`, e outros padrões ABNT.

---

## 9. Templates de Petição por Área do Direito

Acesse via botão **Templates** na navegação superior → `/templates`.

### 21 Templates disponíveis

| Área | Templates |
|------|-----------|
| 🏛️ Cível | Petição Inicial, Contestação, Recurso de Apelação |
| ⚖️ Criminal | Habeas Corpus, Queixa-crime, Embargos de Declaração |
| 👷 Trabalhista | Reclamação Trabalhista, Recurso Ordinário, Acordo Extrajudicial |
| 👨‍👩‍👧 Família | Divórcio Consensual, Guarda e Alimentos, Inventário |
| 🏥 Previdenciário | Concessão de Aposentadoria, Revisão de Benefício, BPC/LOAS |
| 💰 Tributário | Mandado de Segurança, Repetição de Indébito, Impugnação ao Lançamento |
| 🇧🇷 Constitucional | ADI, Mandado de Injunção, ADPF |

### Como usar

1. Acesse **Templates** no menu
2. Selecione a área e clique no template
3. Clique em **Usar Template** — o assistente é preenchido automaticamente
4. Adicione os fatos do caso e clique **Gerar com IA**

---

## 10. Modo Colaborativo — Múltiplos Advogados

Acesse via botão **Colaborar** (👥) na navegação → `/colaborativo`.

### Como funciona

Usa **Server-Sent Events (SSE)** nativos do HTTP. Sem WebSocket externo, sem dependência extra — funciona em qualquer rede onde HTTP funcione.

```
Advogado A ──► POST /api/collab/rooms/:id/update ──► Servidor
                                                          │
Advogado B ◄── SSE event: doc-updated ◄──────────────────┘
```

### Criar e compartilhar uma sala

1. Informe seu **nome na sessão** (ex: `Dr. João Silva`)
2. Clique em **Nova sala colaborativa** e dê um nome
3. Copie o **ID** ou o **link** e envie para os colegas
4. Cada colega acessa pelo link ou inserindo o ID

### Recursos

- Avatares coloridos únicos por colaborador (10 cores distintas)
- Sincronização automática 500ms após parar de digitar
- Histórico das últimas 50 versões
- Salas ativas por 2h após o último acesso

### API do modo colaborativo

```
GET    /api/collab/rooms                    — Lista salas ativas
POST   /api/collab/rooms                    — Cria sala (body: {name, doc?})
GET    /api/collab/rooms/:id                — Estado da sala + documento
POST   /api/collab/rooms/:id/join           — Entrar (body: {name}) → retorna userId, color
POST   /api/collab/rooms/:id/update         — Atualizar doc (body: {userId, html})
GET    /api/collab/rooms/:id/events         — SSE stream (?userId=...)
GET    /api/collab/rooms/:id/history        — Histórico de versões
DELETE /api/collab/rooms/:id/leave          — Sair (body: {userId})
```

---

## 11. Busca de Jurisprudência + Geração Automática de Peças

Acesse via **Jurisprudência** no menu → `/jurisprudencia`.

### Fontes de busca

| Fonte | Base | Gratuito |
|-------|------|---------|
| DataJud CNJ | Nacional (todos os tribunais) | Com chave gratuita |
| STF | Supremo Tribunal Federal | Sim |
| STJ | Superior Tribunal de Justiça | Sim |
| TST | Tribunal Superior do Trabalho | Sim |
| TJSP | Tribunal de Justiça de São Paulo | Sim |

### Gerar peça com jurisprudência

1. Faça uma busca por tema (ex: "responsabilidade civil dano moral")
2. Selecione os julgados relevantes com o checkbox
3. Clique em **Gerar Peça com esta Jurisprudência**
4. O sistema inclui as ementas no prompt de IA automaticamente
5. A petição é gerada citando os julgados reais selecionados

---

## 12. Calendário de Prazos Processuais

Acesse via **Prazos** no menu → `/prazos`.

### Criando um prazo

1. Clique em **Novo Prazo**
2. Informe: tipo, número do processo, data/hora, descrição
3. Salve — aparece no calendário e na lista

### Status dos prazos

| Cor | Status | Critério |
|-----|--------|---------|
| 🟢 Verde | Cumprido | Marcado como concluído |
| 🟡 Amarelo | Próximo | Vence em ≤ 48 horas |
| 🔴 Vermelho | Vencido | Data passou |
| ⚪ Branco | A prazo | Dentro do prazo |

### API de prazos

```
GET    /api/prazos              — Lista todos
POST   /api/prazos              — Cria prazo
PUT    /api/prazos/:id          — Atualiza
DELETE /api/prazos/:id          — Remove
PUT    /api/prazos/:id/status   — Marca como cumprido
POST   /api/prazos/fcm/token    — Registra token push
POST   /api/prazos/fcm/test     — Envia notificação de teste
GET    /api/prazos/alertas      — Prazos vencendo em 48h
```

---

## 13. Notificações Push de Movimentações

### Pré-requisito: projeto Firebase

1. Acesse https://console.firebase.google.com
2. Crie um projeto → **Cloud Messaging** → copie **Server Key** e **Project ID**
3. Configure em **Configurações → Firebase FCM**

### Ativar no navegador

1. Abra o SK Jurídico em HTTPS (obrigatório para push API)
2. Vá em **Prazos → Configurar Notificações**
3. Autorize as notificações do navegador
4. O token FCM é registrado automaticamente

### Como funciona o Service Worker v1.6.0

- Cache offline de assets estáticos
- Recebimento de push em background (app fechado)
- Clique na notificação → abre a página de prazos diretamente
- Atualização automática quando nova versão é disponibilizada

---

## 14. Assinatura Digital ICP-Brasil

Acesse via **Assinatura** no menu → `/assinatura`.

### Provedores suportados

| Provedor | Tipo | Requer |
|---------|------|--------|
| BirdID | Nuvem | Conta + chave API |
| VIDaaS | Nuvem | Conta + chave API |
| Token USB | Local | Certificado A3 |

### Fluxo de assinatura (BirdID/VIDaaS)

1. Configure a chave do provedor em **Configurações → Assinatura Digital**
2. Abra o documento no editor
3. Clique em **Assinar Documento** → selecione o provedor
4. O sistema gera o hash SHA-256 do HTML do documento
5. A assinatura CMS/PKCS#7 é retornada e salva
6. Exporte o documento assinado em PDF

### API de assinatura

```
POST   /api/assinatura/hash         — Gera hash SHA-256
POST   /api/assinatura/assinar      — Envia para o provedor
GET    /api/assinatura              — Lista documentos assinados
GET    /api/assinatura/:id/status   — Verifica status
DELETE /api/assinatura/:id          — Remove
```

---

## 15. Integração Nativa PJe

Acesse via **PJe** no menu → `/pje`.

### Tribunais suportados

TJ (qualquer estado), TRF 1-6, TRT (qualquer região), TST.

### Configurar OAuth

1. Em **Configurações → PJe**, informe:
   - URL base do tribunal (ex: `https://pje.tjsp.jus.br/pje`)
   - Client ID e Client Secret OAuth
2. Clique em **Autenticar** → complete o login no portal do tribunal
3. O token de acesso é salvo automaticamente

### Peticionamento

1. Consulte o processo pelo número CNJ
2. Selecione o tipo de peça
3. O documento do editor é enviado diretamente ao PJe
4. Receba a confirmação de protocolo

### API PJe

```
GET/POST /api/pje/config
POST     /api/pje/auth
GET      /api/pje/processos/:numero
POST     /api/pje/processos/:numero/peticionar
```

---

## 16. Importação de Arquivos

Clique em **Importar** ou arraste o arquivo para a área de texto.

| Formato | Extração | Limite |
|---------|----------|--------|
| PDF | pdfjs-dist | 150 MB |
| DOCX | mammoth | 150 MB |
| TXT, HTML, XML | nativo | 150 MB |
| PNG, JPG, BMP, TIFF, WebP | Tesseract.js OCR | 10 MB |
| MP3, M4A, WAV | Transcrição via IA | 25 MB |
| MP4, MOV, WebM | Extração + transcrição | 100 MB |

**OCR local (sem custo):** Tesseract.js processa imagens no servidor, sem enviar para terceiros. Para PDFs escaneados, ativa automaticamente se o texto extraído for insuficiente.

---

## 17. Exportação para Word (DOCX) com Template

Clique em **Exportar DOCX** no editor.

### Configurar template

Em **Configurações → Template de Documento**:
- Cabeçalho: nome do escritório, endereço, OAB, telefone
- Rodapé: texto + número de página automático
- Fonte: Times New Roman 12pt (padrão)
- Margens: 3cm superior/esquerda, 2cm inferior/direita (CNJ)

### Resultado

- Times New Roman 12pt, recuo 4cm, espaçamento 1,5
- Títulos MAIÚSCULAS + negrito
- Cabeçalho com logo do escritório
- Numeração automática de páginas

---

## 18. Biblioteca de Ementas

Acesse via **Ementas** no menu → `/ementas`.

Ementas salvas são usadas como **referência direta para a IA** — a IA incorpora o entendimento jurisprudencial na geração da petição.

### Adicionar e usar

1. Cole o texto da ementa, informe tribunal e relator → **Salvar**
2. Na tela principal → **Biblioteca** → selecione a ementa
3. A IA inclui a ementa automaticamente no contexto de geração

---

## 19. Histórico de Gerações de IA

Acesse via **Histórico** no menu → `/historico`.

Todas as gerações são salvas com: data/hora, modelo, ação, texto de entrada e resultado.

Para recuperar uma geração: selecione → **Restaurar** → carrega no editor.

---

## 20. Busca de Jurisprudência

Acesse via **Jurisprudência** no menu → `/jurisprudencia`.

### Configurar DataJud

Solicite chave gratuita em: https://datajud-wiki.cnj.jus.br → configure em **Configurações → DataJud CNJ API Key**.

---

## 21. Assistente de Código Web

Acesse via **Livre** no menu → `/codigo`.

Cria páginas HTML/CSS/JS com preview em tempo real. Útil para calculadoras jurídicas, contratos em HTML, protótipos de interfaces.

---

## 22. Configurações — Chaves de API

Acesse via **Configurações** no menu → `/configuracoes`.

### Detecção automática de provedor por prefixo

| Provedor | Prefixo da chave | Modelo padrão |
|---------|-----------------|--------------|
| Google Gemini | `AIza...` | gemini-2.0-flash |
| OpenAI | `sk-...` | gpt-4o |
| Groq | `gsk_...` | llama-3.3-70b |
| Perplexity | `pplx-...` | llama-3.1-sonar |
| OpenRouter | `sk-or-...` | auto |
| Custom | qualquer | configurável |

---

## 23. Dark Mode Azul-Marinho (Navy) — Alto Contraste

Ative pelo ícone 🌙 no canto superior direito.

### Paleta v1.6.0 (WCAG AA)

| Variável CSS | Valor | Uso |
|-------------|-------|-----|
| `--background` | `222 47% 6%` | Fundo (navy profundo) |
| `--foreground` | `210 40% 97%` | Texto principal (quase branco) |
| `--primary` | `217 91% 60%` | Botões, links, destaques |
| `--muted-foreground` | `215 25% 75%` | Texto secundário legível |
| `--card` | `222 47% 9%` | Cards e painéis |
| `--border` | `217 30% 22%` | Bordas |

Razão de contraste mínima: **4.5:1** (padrão WCAG AA para texto normal).

---

## 24. PWA — Instalação no Celular/Desktop

**Android (Chrome):** Menu ⋮ → Adicionar à tela inicial

**iOS (Safari):** Compartilhar → Adicionar à Tela de Início

**Desktop (Chrome/Edge):** Ícone 📱 na barra de endereços → Instalar

O app instalado funciona offline para edição e sincroniza ao reconectar.

---

## 25. Google Drive — Envio de Documentos

Configure em **Configurações → Google Drive** com credenciais OAuth do Google Cloud Console. Um clique em **📤 Enviar ao Drive** salva o documento na sua pasta.

---

## 26. Integrações com Sistemas Judiciais

Configure em **Configurações → Sistemas Judiciais**.

| Sistema | Tribunal | Funcionalidade |
|---------|---------|----------------|
| e-SAJ | TJ-SP e outros | Consulta processual |
| PROJUDI | Vários TJs | Consulta + peticionamento |
| SEEU | Execução Penal | Consulta de penas |
| eProc | TRFs | Consulta + peticionamento |
| PJud | Militar | Consulta processual |
| PJe | Nacional | OAuth + peticionamento ← v1.6.0 |

---

## 27. Referência Completa da API

Base URL: `http://localhost:8080/api`

### Saúde e status
```
GET  /api/health
GET  /api/status
```

### Inteligência Artificial
```
POST /api/ai/stream          — Gera documento (SSE streaming)
POST /api/ai/refine          — Refina via chat
POST /api/ai/models          — Lista modelos disponíveis
```

### Colaborativo (v1.6.0)
```
GET    /api/collab/rooms
POST   /api/collab/rooms
GET    /api/collab/rooms/:id
POST   /api/collab/rooms/:id/join
POST   /api/collab/rooms/:id/update
GET    /api/collab/rooms/:id/events   (SSE)
GET    /api/collab/rooms/:id/history
DELETE /api/collab/rooms/:id/leave
```

### Prazos + Push
```
GET/POST        /api/prazos
PUT/DELETE      /api/prazos/:id
PUT             /api/prazos/:id/status
POST            /api/prazos/fcm/token
POST            /api/prazos/fcm/test
GET             /api/prazos/alertas
```

### Assinatura Digital
```
POST   /api/assinatura/hash
POST   /api/assinatura/assinar
GET    /api/assinatura
GET    /api/assinatura/:id/status
DELETE /api/assinatura/:id
```

### PJe
```
GET/POST /api/pje/config
POST     /api/pje/auth
GET      /api/pje/processos/:numero
POST     /api/pje/processos/:numero/peticionar
```

### Conteúdo e ementas
```
GET/POST/PATCH/DELETE  /api/ementas
GET/POST/PATCH/DELETE  /api/prompt-templates
GET/POST/PATCH/DELETE  /api/doc-templates
POST                   /api/doc-templates/upload-docx
GET/DELETE             /api/ai-history
```

### Upload e exportação
```
POST /api/upload
POST /api/export/docx
POST /api/extra/drive-upload
```

### Jurisprudência
```
POST /api/jurisprudencia/buscar    — Todos os tribunais
POST /api/jurisprudencia/datajud
POST /api/jurisprudencia/stf
POST /api/jurisprudencia/stj
POST /api/jurisprudencia/tst
```

### Configurações
```
GET/POST /api/settings/:key
GET      /api/config
POST     /api/config/template
```

---

## 28. Proteção por Senha

Por padrão sem autenticação. Para ativar: **Configurações → Segurança** → defina uma senha. Sessões expiram em 24h.

---

## 29. Guia EAS — Build APK via Expo Cloud

> **Use o ZIP:** `sk-juridico-v1.7.0-eas.zip`

### O que é EAS?

**Expo Application Services** compila seu APK na nuvem da Expo. Você não precisa instalar Android Studio, SDK Android ou Java.

### Pré-requisitos

- Conta gratuita em https://expo.dev
- Node.js 20+
- `npm install -g @expo/eas-cli`

### Conteúdo do ZIP EAS

```
sk-juridico-v1.7.0-eas/
├── mobile-eas/
│   ├── App.tsx              ← WebView apontando ao seu servidor
│   ├── app.json             ← Nome, versão, ícones, package name
│   ├── eas.json             ← Perfis de build (preview/production)
│   ├── package.json         ← Dependências Expo
│   ├── babel.config.js
│   └── build.sh             ← Script de build automatizado
├── artifacts/               ← Código do servidor/frontend
├── MANUAL.md
└── MANUAL-EAS.md            ← Guia resumido
```

### Passo a passo

#### 1. Configurar o package name (obrigatório)

Edite `mobile-eas/app.json`:
```json
{
  "expo": {
    "android": {
      "package": "br.com.seuescritorio.skjuridico"
    }
  }
}
```
> Use algo único (ex: `br.com.silvaadvocacia.juridico`). Necessário para a Play Store.

#### 2. Configurar a URL do servidor

Edite `mobile-eas/App.tsx`:
```typescript
// Na mesma rede Wi-Fi:
const SERVER_URL = "http://192.168.1.100:3000";
// Na internet:
const SERVER_URL = "https://sk-juridico.seu-dominio.com.br";
```

#### 3. Fazer login e build

```bash
cd mobile-eas
npm install
eas login           # faça login com sua conta Expo
bash build.sh       # build APK (ou: eas build --platform android --profile preview)
```

O build demora 10-20 minutos. Você recebe o link para download do APK ao final.

#### 4. Instalar no Android

```
No celular:
1. Ative "Instalar de fontes desconhecidas" nas Configurações
2. Baixe o APK pelo link
3. Toque no APK baixado para instalar
```

### Perfis do eas.json

```json
{
  "build": {
    "preview": { "android": { "buildType": "apk" } },
    "production": { "android": { "buildType": "app-bundle" } }
  }
}
```

### Troubleshooting EAS

| Problema | Solução |
|---------|---------|
| `eas: command not found` | `npm install -g @expo/eas-cli` |
| `Not logged in` | `eas login` |
| Build falha (package) | Mude `android.package` em `app.json` para algo único |
| APK não instala | Ative "Fontes desconhecidas" no Android |
| Tela em branco | Verifique a URL do servidor em `App.tsx` |

---

## 30. Guia Capacitor — Build APK Local

> **Use o ZIP:** `sk-juridico-v1.6.0-capacitor.zip`

### O que é Capacitor?

**Capacitor** (Ionic) transforma o app web em APK Android nativo usando WebView. Requer Android Studio instalado localmente.

### Pré-requisitos

- [Android Studio](https://developer.android.com/studio) + Java JDK 17+
- Node.js 20+ e pnpm 9+
- `npm install -g @capacitor/cli`

### Conteúdo do ZIP Capacitor

```
sk-juridico-v1.6.0-capacitor/
├── capacitor.config.ts       ← Configuração do Capacitor (pré-configurado)
├── package-capacitor.json    ← Dependências Capacitor
├── scripts/
│   └── build-apk.sh          ← Script de build automatizado
├── artifacts/                ← Código do servidor/frontend
├── MANUAL.md
└── MANUAL-CAPACITOR.md       ← Guia resumido
```

### Passo a passo

#### 1. Configurar o appId (obrigatório)

Edite `capacitor.config.ts`:
```typescript
const config: CapacitorConfig = {
  appId: "br.com.seuescritorio.skjuridico",  // ← mude aqui
  appName: "SK Jurídico",
  webDir: "artifacts/assistente-juridico/dist",
};
```

#### 2. Instalar dependências Capacitor

```bash
# Copie package-capacitor.json para package.json (na raiz) OU instale manualmente:
npm install @capacitor/android @capacitor/core @capacitor/cli
```

#### 3. Build e sincronização

```bash
# Script automatizado:
bash scripts/build-apk.sh

# Ou manualmente:
pnpm install
pnpm --filter @workspace/assistente-juridico run build
npx cap sync android
npx cap open android
```

#### 4. Gerar o APK no Android Studio

```
Android Studio → Build → Build Bundle(s)/APK(s) → Build APK(s)
APK: android/app/build/outputs/apk/debug/app-debug.apk
```

#### 5. Opções de conexão com o servidor

**Opção A — servidor externo (produção):**
```typescript
server: { url: "https://sk-juridico.seu-dominio.com.br" }
```

**Opção B — servidor local na mesma rede:**
```typescript
server: { url: "http://192.168.1.100:3000", cleartext: true }
```

**Opção C — sem servidor (frontend embutido):**
```typescript
// Deixe `server` sem a propriedade `url`
// O Capacitor serve os arquivos dist/ localmente
```

### Troubleshooting Capacitor

| Problema | Solução |
|---------|---------|
| `cap: command not found` | `npm install -g @capacitor/cli` |
| Gradle sync falha | Verifique Java JDK 17+ (`java -version`) |
| App em branco | Execute `npx cap sync` antes de abrir Android Studio |
| Não conecta servidor | Use IP da máquina (não `localhost`) |
| Erro CORS | Adicione `allowMixedContent: true` no `capacitor.config.ts` |

---

## 31. Guia Desktop — Executável Electron

> **Use o ZIP:** `sk-juridico-v1.7.0-electron.zip`

### O que é Electron?

**Electron** empacota o app web como executável nativo: `.exe` (Windows), `.dmg` (macOS), `.AppImage` (Linux). O usuário instala e usa como qualquer programa, sem precisar de navegador.

### Pré-requisitos

- Node.js 20+ e pnpm 9+
- **macOS:** `xcode-select --install`
- **Linux:** `sudo apt install libnss3 libatk-bridge2.0-0 libgtk-3-0`

### Conteúdo do ZIP Desktop

```
sk-juridico-v1.7.0-electron/
├── artifacts/
│   ├── api-server/          ← Backend (compilado para dist/server.cjs)
│   ├── assistente-juridico/ ← Frontend (compilado para dist/)
│   └── desktop/
│       ├── main.js          ← Processo principal Electron (pré-configurado)
│       ├── preload.js       ← Bridge main↔renderer
│       └── package.json     ← electron-builder configurado
├── scripts/
│   └── build-desktop.sh    ← Script de build automatizado
├── MANUAL.md
└── MANUAL-DESKTOP.md       ← Guia resumido
```

### Como funciona internamente

```
Electron (main.js)
    │
    ├── Inicia servidor Express (porta 8080)
    │   └── LOCAL_MODE=1 — sem PostgreSQL necessário
    │   └── Dados em: ~/Documents/SKJuridico/dados.json
    │
    └── Abre BrowserWindow → http://localhost:3000
        └── Frontend servido pelo Vite (dev) ou dist/ (prod)
```

### Passo a passo

#### 1. Teste em desenvolvimento

```bash
cd sk-juridico-v1.6.0-desktop
pnpm install

# Terminal 1:
pnpm --filter @workspace/api-server run dev

# Terminal 2:
pnpm --filter @workspace/assistente-juridico run dev

# Terminal 3:
cd artifacts/desktop
npm install
npm run electron
```

#### 2. Build do executável

```bash
# Script automatizado (compila tudo e gera o executável):
bash scripts/build-desktop.sh
```

#### 3. Localizar o executável

```
artifacts/desktop/dist-electron/
├── SK Jurídico Setup 1.7.0.exe     ← Windows (instalador NSIS)
├── SK Jurídico-1.7.0.dmg            ← macOS (imagem de disco)
└── SK Jurídico-1.7.0.AppImage       ← Linux (portátil, sem instalação)
```

#### 4. Personalizar appId

Em `artifacts/desktop/package.json`:
```json
{
  "build": {
    "appId": "br.com.seuescritorio.skjuridico",
    "productName": "SK Jurídico"
  }
}
```

### Dados locais salvos em

| SO | Caminho |
|---|---------|
| Windows | `C:\Users\<usuario>\Documents\SKJuridico\dados.json` |
| macOS | `~/Documents/SKJuridico/dados.json` |
| Linux | `~/Documents/SKJuridico/dados.json` |

### Troubleshooting Desktop

| Problema | Solução |
|---------|---------|
| Janela em branco | O servidor Express não iniciou — verifique `build/server.cjs` |
| `electron: command not found` | `cd artifacts/desktop && npm install` |
| Build falha (Windows) | Execute PowerShell como administrador |
| Dados não salvos | Verifique permissão em `~/Documents/SKJuridico/` |
| Erro EADDRINUSE porta 8080 | Mude `PORT` em `main.js` para outra porta |

---

## 32. GitHub Actions — CI/CD Automático

### Build automático de APK (`.github/workflows/build-android.yml`)

Dispara em push para `main`. Configure o secret:
```
GitHub → Settings → Secrets → Actions:
EXPO_TOKEN = token gerado com: eas whoami --auth-token
```

### Build automático Desktop (`.github/workflows/build-desktop.yml`)

Gera executáveis para Windows, macOS e Linux em paralelo. Os arquivos ficam disponíveis em **Releases** do repositório.

---

## 33. Troubleshooting

### Servidor não inicia

```bash
# Verificar porta em uso
lsof -i :8080
# Iniciar com log detalhado
LOG_LEVEL=debug pnpm --filter @workspace/api-server run dev
```

### Banco de dados não conecta

```bash
psql "$DATABASE_URL" -c "SELECT version();"
# Alternativa sem banco:
LOCAL_MODE=1 pnpm --filter @workspace/api-server run dev
```

### IA não responde

1. Verifique a chave em **Configurações**
2. Confirme o saldo na conta do provedor
3. Teste com Groq (gratuito com limites)

### TipTap não formata corretamente

1. Limpe o cache (Ctrl+Shift+R)
2. Verifique `preserveWhitespace: "full"` no `setContent`

### Push notifications não funcionam

- Site deve ser acessado via **HTTPS** (obrigatório para Push API)
- Verifique credenciais FCM em **Configurações → Firebase**
- Confirme Service Worker registrado: DevTools → Application → Service Workers

### Modo colaborativo não sincroniza

1. Confirme que o servidor está acessível por todos na mesma rede/internet
2. Verifique o ID da sala (case-sensitive)
3. Recarregue a página — SSE reconecta automaticamente

### APK instala mas não conecta ao servidor

- Use o **IP da máquina** na rede (ex: `192.168.1.100`), não `localhost`
- Para Capacitor: `allowMixedContent: true` + `cleartext: true` no Android
- Para EAS: configure a URL correta em `App.tsx`

---

## 34. Roadmap Futuro (v1.8.0+)

| Funcionalidade | Previsão |
|---------------|---------|
| Integração Thomson Reuters / LexisNexis | v1.8.0 |
| Modelo de IA fine-tuned para direito brasileiro | v2.0 |
| Reconhecimento de voz em audiências | v2.0 |
| Integração com sistemas de gestão (ERP jurídico) | v2.0 |
| Geração automática de contratos com cláusulas modulares | v2.0 |

---

## 35. Guia Completo — Versão Independente (Sem Replit)

> Este guia ensina a criar e rodar o SK Jurídico em qualquer ambiente — VPS, servidor próprio, computador do escritório, nuvem AWS/GCP/Azure — sem dependência da Replit ou de qualquer serviço externo.

### 36.1 Arquitetura da Versão Independente

```
┌─────────────────────────────────────────────────────────────────┐
│                     SK Jurídico IA v1.7.0                       │
│                     (100% independente)                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────┐    ┌──────────────────┐                   │
│  │  Frontend React  │    │   API Express 5  │                   │
│  │  Vite + TipTap   │◄──►│   Node.js 20+   │                   │
│  │  Porta 3000      │    │   Porta 8080     │                   │
│  └──────────────────┘    └────────┬─────────┘                   │
│                                   │                              │
│               ┌───────────────────┼──────────────────┐          │
│               ▼                   ▼                  ▼          │
│         PostgreSQL          Arquivo JSON         Memória        │
│         (produção)         (LOCAL_MODE=1)      (temporário)     │
│                                                                  │
│  IA: Gemini / OpenAI / Groq / Perplexity / Custom               │
│      (chaves do usuário — sem serviços externos)                 │
└─────────────────────────────────────────────────────────────────┘
```

### 36.2 Pré-requisitos do Servidor

| Componente | Versão mínima | Instalação |
|-----------|--------------|-----------|
| Node.js | 20 LTS | https://nodejs.org |
| pnpm | 9+ | `npm install -g pnpm` |
| PostgreSQL | 14+ | https://postgresql.org |
| Git | qualquer | https://git-scm.com |

**PostgreSQL é opcional.** Com `LOCAL_MODE=1` o sistema usa arquivo JSON local.

### 36.3 Instalação Completa do Zero

```bash
# 1. Clone o projeto
git clone https://github.com/seu-usuario/sk-juridico.git
cd sk-juridico

# 2. Configure as variáveis de ambiente
cp .env.example .env
nano .env   # edite DATABASE_URL e SESSION_SECRET

# 3. Instale dependências
pnpm install

# 4. Aplique as migrações do banco
pnpm --filter @workspace/db run push

# 5. Inicie o sistema
bash start-local.sh
```

Acesse: http://localhost:3000

### 36.4 Configuração do Banco de Dados

**Opção A — PostgreSQL local:**
```bash
# Ubuntu/Debian:
sudo apt install postgresql
sudo -u postgres psql -c "CREATE USER sk_user WITH PASSWORD 'sk_pass';"
sudo -u postgres psql -c "CREATE DATABASE sk_juridico OWNER sk_user;"

# No .env:
DATABASE_URL=postgresql://sk_user:sk_pass@localhost:5432/sk_juridico
```

**Opção B — Neon (nuvem gratuita, sem instalação):**
```
1. Acesse https://neon.tech e crie uma conta gratuita
2. Crie um projeto e copie a connection string
3. No .env: DATABASE_URL=postgresql://user:pass@ep-xxx.neon.tech/dbname?sslmode=require
```

**Opção C — Sem banco (modo local simples):**
```bash
# No .env:
LOCAL_MODE=1
# Dados salvos em: ./dados/sk_juridico_dados.json
```

### 36.5 Funcionamento SEM Inteligência Artificial

O SK Jurídico funciona sem nenhuma chave de IA configurada. As funcionalidades disponíveis são:

| Funcionalidade | Sem IA | Com IA |
|---------------|--------|--------|
| Editor TipTap (ABNT) | ✅ | ✅ |
| Importação PDF/DOCX/TXT | ✅ | ✅ |
| Importação imagens (OCR local Tesseract) | ✅ | ✅ |
| Exportação DOCX com template | ✅ | ✅ |
| Biblioteca de ementas | ✅ | ✅ |
| Templates (21 modelos pré-prontos) | ✅ | ✅ |
| Busca DataJud CNJ | ✅ | ✅ |
| Histórico de documentos | ✅ | ✅ |
| Modo colaborativo (SSE) | ✅ | ✅ |
| Filtrador de processos | ✅ | ✅ |
| Calculadora previdenciária | ✅ | ✅ |
| Tramitação Inteligente | ✅ | ✅ |
| Geração automática de petições | ❌ | ✅ |
| Revisão e refinamento por IA | ❌ | ✅ |
| Transcrição de áudio/vídeo | ❌ | ✅ |
| Análise jurisprudencial por IA | ❌ | ✅ |
| OCR avançado (Google Vision) | ❌ | ✅ |

**Para ativar IA:** acesse Configurações → Chaves IA e configure pelo menos uma chave (Gemini é gratuito).

### 36.6 Importação e Exportação de Arquivos

O sistema suporta todos os tipos comuns de arquivo:

| Tipo | Extensões | Método |
|------|----------|--------|
| Documentos Word | .docx, .doc | mammoth.js (extração completa) |
| PDF | .pdf | pdfjs-dist (texto extraído) |
| Texto puro | .txt, .md | leitura direta |
| Imagens | .jpg, .png, .webp, .gif, .bmp | Tesseract.js (OCR local) |
| Áudio | .mp3, .wav, .ogg, .m4a, .webm | OpenAI/Groq Whisper (requer chave) |
| Vídeo | .mp4, .avi, .mov, .mkv | extração de áudio + Whisper |

**Limite de upload:** 150 MB por arquivo.

**Exportação:**
- DOCX com template personalizado (margens ABNT, Times New Roman 12pt)
- Copiar HTML formatado para a área de transferência
- Imprimir diretamente do editor

### 36.7 Produção com PM2 (processo sempre ativo)

```bash
# Instala PM2
npm install -g pm2

# Compila a API
BASE_PATH=/api PORT=8080 pnpm --filter @workspace/api-server run build
# Compila o frontend
BASE_PATH=/ PORT=3000 pnpm --filter @workspace/assistente-juridico run build

# Inicia com PM2
pm2 start artifacts/api-server/dist/index.mjs \
  --name sk-juridico-api \
  --env production \
  -- --env PORT=8080,BASE_PATH=/api

# Serve o frontend compilado (ex: nginx ou serve)
pm2 serve artifacts/assistente-juridico/dist 3000 --name sk-juridico-web --spa

# Salva e configura inicialização automática
pm2 save
pm2 startup
```

### 36.8 Produção com Docker

```dockerfile
# Dockerfile
FROM node:20-alpine
RUN npm install -g pnpm
WORKDIR /app
COPY . .
RUN pnpm install --frozen-lockfile
RUN BASE_PATH=/api PORT=8080 pnpm --filter @workspace/api-server run build

EXPOSE 8080
ENV PORT=8080 BASE_PATH=/api NODE_ENV=production
CMD ["node", "artifacts/api-server/dist/index.mjs"]
```

```bash
# Build e inicialização
docker build -t sk-juridico .
docker run -d \
  -p 8080:8080 \
  -e DATABASE_URL="postgresql://..." \
  -e SESSION_SECRET="sua-chave-secreta" \
  --name sk-juridico \
  sk-juridico
```

### 36.9 Versão Mobile Independente (Capacitor + servidor próprio)

```bash
# Passo 1: Suba o servidor (VPS ou rede local)
bash start-local.sh

# Passo 2: Configure a URL no capacitor.config.ts
export SERVER_URL=https://sk-juridico.seu-dominio.com.br
# ou em rede local: export SERVER_URL=http://192.168.1.100:8080

# Passo 3: Compile o frontend para assets estáticos
BASE_PATH=/ PORT=3000 pnpm --filter @workspace/assistente-juridico run build

# Passo 4: Sincronize com o Android Studio
npm install -g @capacitor/cli
npx cap add android   # só na primeira vez
npx cap sync android

# Passo 5: Gere o APK
npx cap open android
# Android Studio → Build → Generate Signed APK
```

**O APK resultante:**
- Carrega o SK Jurídico do servidor configurado
- Funciona na mesma rede Wi-Fi (escritório) ou via internet
- Sem Google Play, sem conta Replit, sem serviços externos
- Dados ficam no servidor próprio (banco PostgreSQL)

### 36.10 Instrução Completa: Criar Versão Mobile do Zero

Execute estes comandos em sequência em qualquer Linux/macOS:

```bash
#!/usr/bin/env bash
# ════════════════════════════════════════════════════════════════
# SK Jurídico IA v1.7.0 — Setup Mobile Completo (independente)
# Execute: bash setup-mobile-completo.sh
# Sem Replit. Sem serviços externos. 100% seu.
# ════════════════════════════════════════════════════════════════

set -e

# 1. Dependências globais
npm install -g pnpm @capacitor/cli @expo/eas-cli

# 2. Instala dependências do projeto
pnpm install

# 3. Configura banco (ajuste conforme sua instalação)
# Para modo sem banco: adicione LOCAL_MODE=1 no .env
pnpm --filter @workspace/db run push 2>/dev/null || true

# 4. Compila tudo
BASE_PATH=/api PORT=8080 pnpm --filter @workspace/api-server run build
BASE_PATH=/ PORT=3000 pnpm --filter @workspace/assistente-juridico run build

# 5. Configura Capacitor
export SERVER_URL="${SERVER_URL:-http://$(hostname -I | awk '{print $1}'):8080}"
npx cap add android 2>/dev/null || true
npx cap sync android

# 6. Inicia o servidor (para testes na rede local)
PORT=8080 BASE_PATH=/api NODE_ENV=production \
  node artifacts/api-server/dist/index.mjs &

echo ""
echo "════════════════════════════════════════════════"
echo "  Setup concluído!"
echo "  API:      http://localhost:8080/api"
echo "  Frontend: http://localhost:3000"
echo "  APK:      npx cap open android"
echo "            → Build → Generate Signed APK"
echo "  SERVER_URL configurado: $SERVER_URL"
echo "════════════════════════════════════════════════"
```

### 36.11 Chaves de API: Configuração Interna

Todas as chaves são configuradas **pela interface** em Configurações → Chaves IA.
São salvas no banco de dados (criptografadas) e nunca expostas no código.

Para configurar via variáveis de ambiente (alternativa):

```bash
# No .env
GEMINI_API_KEY=AIza...        # Google Gemini (gratuito)
OPENAI_API_KEY=sk-...         # OpenAI GPT-4
GROQ_API_KEY=gsk_...          # Groq (gratuito com limites)
PERPLEXITY_API_KEY=pplx-...   # Perplexity
CUSTOM_API_KEY=...            # Qualquer provedor compatível com OpenAI
CUSTOM_API_URL=https://...    # URL base do provedor
CUSTOM_API_MODEL=...          # Modelo a usar
```

As variáveis de ambiente têm **menor prioridade** que as chaves configuradas pela interface.

---

*Manual SK Jurídico IA v1.7.0 · Maio 2026*
*Desenvolvido para uso 100% local — sem dependências de serviços proprietários externos*

---
# 📦 Partes que só existiam nos manuais antigos

## 36. Tecnologias Utilizadas

| Camada | Tecnologia |
|--------|-----------|
| Runtime | Node.js 24 |
| Gerenciador | pnpm workspaces |
| Linguagem | TypeScript 5.9 |
| Frontend | React 18 + Vite |
| Roteamento | Wouter |
| Estado/fetch | TanStack Query |
| UI | Tailwind CSS + shadcn/ui |
| Editor | TipTap v3 |
| Backend | Express 5 |
| ORM | Drizzle ORM |
| Banco | PostgreSQL (Neon / Supabase / Railway / local) |
| Validação | Zod v4 + drizzle-zod |
| IA | @google/genai (Gemini), openai (OpenAI/Groq/OpenRouter/etc) |
| PDF | pdfjs-dist (extração de texto) |
| Word | mammoth (extração) + docx (exportação) |
| Build | esbuild (CJS bundle) |
| PWA | Service Worker + Web App Manifest |

---

## 37. Configuração do Banco Neon (Gratuito)

1. Acesse **[neon.tech](https://neon.tech)** e crie uma conta gratuita
2. Crie um novo projeto → escolha a região mais próxima (ex: South America)
3. No painel do projeto, clique em **"Connect"** → copie a **Connection String**
   - Formato: `postgresql://user:senha@host.neon.tech/dbname?sslmode=require`
4. Defina a variável de ambiente:
   - **No Replit:** Secrets → adicione `DATABASE_URL` com o valor copiado
   - **Local:** adicione ao seu `.env`
5. Crie as tabelas:
   ```bash
   pnpm --filter @workspace/db run push
   ```
6. Verifique em **Configurações → Banco de Dados** → botão "Listar"

### Outras opções de banco

| Provedor | URL de conexão |
|----------|---------------|
| Supabase | `postgresql://postgres:senha@db.xxx.supabase.co:5432/postgres` |
| Railway | `postgresql://postgres:senha@xxx.railway.app:5432/railway` |
| Local | `postgresql://postgres:senha@localhost:5432/sk_juridico` |
| Neon | `postgresql://user:senha@host.neon.tech/dbname?sslmode=require` |

---

## 38. Como Rodar Localmente (fora do Replit)

### Pré-requisitos
- Node.js 20+ (recomendado: 22 ou 24)
- pnpm 9+
- PostgreSQL ou conta Neon

### Passos

```bash
# 1. Instalar dependências
pnpm install

# 2. Configurar variáveis
cp .env.example .env
# Edite .env com suas credenciais

# 3. Criar tabelas no banco
pnpm --filter @workspace/db run push

# 4. Rodar em desenvolvimento (em 2 terminais)
pnpm --filter @workspace/api-server run dev   # terminal 1
pnpm --filter @workspace/assistente-juridico run dev  # terminal 2

# Ou usar concurrently:
pnpm run dev  # se houver script raiz configurado
```

Acesse: `http://localhost:PORT` (PORT definido para o frontend)

---

## 39. Como Buildar para Produção

```bash
# Build do backend (gera bundle CJS em api-server/dist/)
pnpm --filter @workspace/api-server run build

# Build do frontend (gera estáticos em assistente-juridico/dist/public/)
pnpm --filter @workspace/assistente-juridico run build

# Rodar o backend compilado
node artifacts/api-server/dist/index.cjs
```

**Variáveis necessárias em produção:**
```bash
DATABASE_URL=postgresql://...
SESSION_SECRET=string-aleatoria-longa
PORT=8080
NODE_ENV=production
```

---

## 40. Como Testar

```bash
# Verificar tipos TypeScript
pnpm run typecheck

# Testar endpoints da API
curl http://localhost:8080/api/health
curl http://localhost:8080/api/settings/db-status

# Testar upload de arquivo
curl -X POST http://localhost:8080/api/upload/extract-text \
  -F "files=@/caminho/para/arquivo.pdf"
```

---

## 41. Como Salvar e Testar Configurações

1. Acesse a página **Configurações** (ícone ou menu)
2. **Banco de Dados:** veja o status de conexão atual; cole uma URL de teste e clique no ícone de teste; clique em "Listar" para ver as tabelas
3. **Chaves de IA:** cole a chave no campo correspondente, clique no ícone de teste (tubo de ensaio) para validar antes de salvar
4. Clique em **"Salvar Configurações"** para persistir no banco
5. As chaves ficam mascaradas após salvar (mostram apenas os primeiros 8 caracteres)

---

## 42. Voz e TTS

O sistema usa **edge-tts** (Python) no servidor para gerar áudio em português:
- Voz: `pt-BR-FranciscaNeural` (Microsoft Edge TTS, gratuito)
- Velocidade: +18% (configurável em `routes/settings.ts`)
- Formato de saída: MP3

**Requisito:** Python 3 com `edge-tts` instalado:
```bash
pip install edge-tts
```

**No frontend:**
- Botão "Voz OFF/ON" no painel de resultado
- O texto do editor é enviado ao `/api/tts` e reproduzido no browser
- Compatível com mobile (iOS Safari requer interação do usuário antes de reproduzir)

---

## 43. Preparação para Versão Mobile / PWA

### PWA (recomendado — sem loja de apps)

O projeto já está configurado como PWA:
- `manifest.json` com nome, ícones, cores e shortcuts
- `sw.js` (Service Worker) com cache offline do shell
- Meta tags Apple e Android no `index.html`

**Como instalar no celular:**
- **Android (Chrome):** Menu → "Adicionar à tela inicial"
- **iPhone (Safari):** Compartilhar → "Adicionar à Tela de Início"
- **Desktop:** ícone de instalação na barra de endereço

### Capacitor (APK nativo)

Para gerar um APK Android real:

```bash
# 1. Instalar Capacitor
pnpm add -D @capacitor/core @capacitor/cli @capacitor/android

# 2. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 3. Inicializar Capacitor
npx cap init "SK Juridico" "br.com.skjuridico"

# 4. Adicionar Android
npx cap add android

# 5. Copiar build para Capacitor
npx cap copy

# 6. Abrir no Android Studio
npx cap open android
```

**Atenção:** O backend precisa estar hospedado em um servidor externo (não no celular). Configure a URL do backend no frontend antes do build.

---

## 44. Independência do Replit (Produção sem Replit)

O projeto foi projetado para rodar em qualquer ambiente:

| Componente Replit | Substituição |
|-------------------|-------------|
| Secrets (env vars) | `.env` ou variáveis do sistema operacional |
| Database (PostgreSQL) | Neon, Supabase, Railway, ou PostgreSQL local |
| Hosting | VPS, Railway, Render, Fly.io, DigitalOcean |
| Vite plugins Replit | São ignorados em `NODE_ENV=production` |

**Dependências Replit no código:**
- `@replit/vite-plugin-runtime-error-modal` — só em dev
- `@replit/vite-plugin-cartographer` — só se `REPL_ID` estiver definido
- `@replit/vite-plugin-dev-banner` — só se `REPL_ID` estiver definido

Em produção (`NODE_ENV=production`), nenhum plugin Replit é carregado.

---

## 45. Gerar ZIP do Projeto

```bash
bash scripts/export-zip.sh
```

O arquivo `sk-juridico-YYYYMMDD-HHMMSS.zip` é gerado na raiz do projeto.  
**Exclusões automáticas:** `node_modules`, `dist`, `.git`, `.cache`, skills internas.

No Replit: painel de arquivos (Files) → clique direito no ZIP → Download.

---

## 46. O que Foi Mantido da Estrutura Original

- Todas as páginas e rotas do projeto ZIP2 original
- Editor TipTap v3 com extensões Table e FontSize
- Formatação ABNT automática (`legal-formatter.ts`)
- Sistema de autenticação por senha + sessão
- Storage com fallback em memória se banco indisponível
- Todas as rotas de IA com streaming SSE
- Upload multer com limites de 150 MB
- Extração de PDF via pdfjs-dist
- Exportação DOCX via docx
- Integração DataJud CNJ

## 47. O que Foi Adicionado / Melhorado

- `.env.example` completo com documentação
- `manifest.json` PWA com shortcuts
- `sw.js` Service Worker para cache offline
- `index.html` com meta tags PWA, Apple, tema, lang=pt-BR
- Tela de configurações com status real do banco de dados
- Endpoint `GET /api/settings/db-status` — testa conexão atual
- Endpoint `POST /api/settings/db-test` — testa URL de banco customizada
- Endpoint `POST /api/settings/db-init` — lista tabelas existentes
- Endpoint `GET /api/settings/app-info` — versão, uptime, memória
- Botão "Listar tabelas" na tela de configurações
- Instruções de configuração Neon diretamente na tela
- Script `scripts/export-zip.sh` para exportação
- `MANUAL.md` completo

## 48. O que Pode Ser Melhorado Futuramente

- OCR de imagens (Tesseract.js ou API Vision)
- Geração de ícones PNG reais (192px e 512px) para PWA completo
- Push notifications para prazos processuais
- Sincronização offline com IndexedDB
- Build Capacitor automatizado (CI/CD)
- Modo multi-usuário com autenticação JWT completa
- Rate limiting por IP na API
- Compressão gzip nas respostas do servidor
- Monitoramento de saúde com health checks externos

## 49. Uso de Ementas como Referência para IA

Esta é uma das funcionalidades mais poderosas do sistema. Ementas salvas na biblioteca podem ser enviadas diretamente para a IA como jurisprudência de referência.

### Como funciona (v1.2.0 — CORRIGIDO)

1. **Vá para a aba "Ementas"** no painel da direita
2. **Selecione as ementas** clicando nos cartões — uma marca azul aparece
3. As ementas selecionadas aparecem em um banner abaixo do cabeçalho
4. Ao clicar em "Gerar com IA", as ementas são **injetadas diretamente no prompt** do usuário com a instrução: *"CITE-AS LITERALMENTE NA SEÇÃO DA JURISPRUDÊNCIA"*
5. O documento gerado incluirá as ementas na seção "DA JURISPRUDÊNCIA"

### Correção aplicada v1.2.0

O sistema anterior adicionava as ementas apenas ao *system prompt*, onde podiam ser ignoradas pelo modelo. Agora são injetadas também no *user prompt* com marcação explícita, garantindo que o modelo as utilize e as cite literalmente.

### Dicas

- Salve ementas com categoria clara ("STJ", "STF", "TRT-SP") para filtrar rapidamente
- Use o botão "Importar da Área de Transferência" para colar ementas copiadas de sites jurídicos
- A busca no DataJud CNJ tem botão "Salvar Ementa" direto no resultado

---

## 50. Exportação para Word (DOCX)

Clique no ícone **"Word"** (W) na barra do resultado. O arquivo DOCX é gerado no servidor com:
- Formatação ABNT (margens 3cm/2cm/3cm/2cm)
- Fonte Times New Roman 12pt
- Espaçamento 1.5
- Cabeçalho com dados do escritório (configurável em Configurações → Template Word)

---

## 51. Painel Administrativo

Acesse em **/admin** ou pelo link "Painel Admin" em Configurações.

### Funcionalidades

| Seção | Descrição |
|-------|-----------|
| Dashboard | Banco (conectado/offline), Node.js versão, Uptime, RAM usada |
| Variáveis de Ambiente | Lista todas as variáveis (valores sensíveis mascarados) |
| Definir Variável | Salva no arquivo de config local sem reiniciar o servidor |
| Console SQL | Execute queries SELECT no banco (somente leitura) |
| Rotas da API | Lista todas as rotas documentadas com método e descrição |

### Segurança
- O painel não requer autenticação separada mas é acessível apenas localmente
- Em produção, proteja `/admin` com autenticação no nginx ou coloque atrás de VPN

---

## 52. Capacitor — Build Android/iOS (tema navy)

```bash
# 1. Build do frontend
pnpm --filter @workspace/assistente-juridico run build

# 2. Inicializar Capacitor (apenas na primeira vez)
npx cap init "SK Juridico" "br.adv.skjuridico"

# 3. Adicionar plataforma
npx cap add android
# ou: npx cap add ios

# 4. Copiar build para Capacitor
npx cap copy

# 5. Sincronizar plugins
npx cap sync

# 6. Abrir no Android Studio / Xcode
npx cap open android
# ou: npx cap open ios
```

**Importante**: Em `capacitor.config.ts`, configure:
```ts
{
  appId: "br.adv.skjuridico",
  appName: "SK Jurídico",
  webDir: "dist",
  server: { url: "https://seu-backend.com" }
}
```

---

## 53. Novidades v1.1.0 e v1.2.0

### v1.1.0 (Maio 2026)
- Botão Google Drive no cabeçalho (substitui GitHub)
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Campos Drive em Configurações
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

### v1.2.0 (Maio 2026)

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito no HTML; SW v2 com melhor tratamento |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt com marcação explícita |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 — ambas as ramas retornavam `center`; corrigido para `justify` |
| 4 | Recuo 4cm não aparecendo corretamente | `StyledParagraph` agora separa `text-indent` do `text-align` (sem conflito com TextAlign) |
| 5 | Formatação perdida ao pressionar Enter no editor | `keepOnSplit: true` adicionado ao atributo `style` do `StyledParagraph` |
| 6 | Apple-touch-icon usava SVG | Corrigido para usar `icon-192.png` |
| 7 | Instrução "EXCLUSIVAMENTE no texto" conflitava com ementas | Instrução reformulada para priorizar uso das ementas |

---

## 54. Novidades por Versão

### v1.3.0 (Maio 2026) — Mega-melhoria

#### Novas funcionalidades

| # | Funcionalidade | Descrição |
|---|---------------|-----------|
| 1 | **Auto-Detect de chaves** | Cole qualquer chave → sistema detecta provedor pelo prefixo (AIza, sk-ant-, gsk_, pplx-, xai-, etc.) |
| 2 | **9 provedores de IA** | +Anthropic (Claude), Groq (grátis), OpenRouter, xAI (Grok), Together AI, Mistral |
| 3 | **OCR de imagens** | Google Vision API para JPG, PNG, TIFF, WebP — extração de texto de documentos digitalizados |
| 4 | **60+ tribunais** | DataJud em paralelo — STF, STJ, TST, TSE, STM, TRF1-6, TRT1-24, todos os 27 TJs |
| 5 | **Busca IA jurisprudência** | Análise e síntese de teses jurisprudenciais via IA com SSE streaming |
| 6 | **Template DOCX fixado** | Cabeçalho do template DB aplicado corretamente na exportação; HTML→DOCX preserva bold/italic |
| 7 | **SyncStorage (IndexedDB)** | Persistência local robusta com fallback automático localStorage |
| 8 | **Integrações judiciais** | e-SAJ, PROJUDI, SEEU, eProc, PJud — rotas e UI de configuração |
| 9 | **Capacitor APK** | `capacitor.config.ts` completo para build Android sem dependência Replit |
| 10 | **DB Panel completo** | Query SQL, listar tabelas, reconexão, teste URL, guia Neon |
| 11 | **RTF, ODT, EPUB** | Novos formatos na importação (adm-zip para ODT/EPUB, regex para RTF) |
| 12 | **Transcrição áudio/vídeo** | Whisper via OpenAI/Groq para MP3, MP4, WAV, OGG, WebM |
| 13 | **Endpoint `/upload/ocr`** | OCR dedicado — aceita base64 ou URL de imagem |
| 14 | **`trust proxy`** | Express configurado para confiar no proxy Replit (fix ERR_ERL_UNEXPECTED_X_FORWARDED_FOR) |

#### Melhorias

| # | Item | Detalhes |
|---|------|---------|
| 1 | **Dark mode verde-oliva** | Tema profissional HSL(100,14%,9%) fundo; HSL(82,52%,44%) destaque; alto contraste |
| 2 | **TipTap preserva formatação** | `p[style]` respeita inline exatamente; `p:not([style])` recebe ABNT padrão; removido `text-indent-[inherit]` bug |
| 3 | **Mobile** | Botões `min-h-11`, CSS responsivo, barra lateral colapsável |
| 4 | **Upload encoding** | Detecção UTF-8/Latin-1 automática; multiplos arquivos simultâneos |
| 5 | **Configurações 7 abas** | Auto-Detect · Chaves IA · Custom/Groq · Banco DB · Tribunais · OCR/Drive · Segurança |
| 6 | **Detecção MIME robusta** | PDF, DOCX, imagem pela extensão + magic bytes quando Content-Type incorreto |

#### Correções

| # | Problema | Correção |
|---|----------|----------|
| 1 | CSS `text-indent-[inherit]` destruía recuo ABNT | Removido do TipTap className |
| 2 | Export DOCX sem formatação | `htmlToDocxParagraphs()` processa HTML completo com detecção de títulos, datas, fechos, citações |
| 3 | `integracoes.ts` não registrada | Adicionada ao `routes/index.ts` |
| 4 | Rate-limit warning no log | `app.set("trust proxy", 1)` adicionado antes do rateLimit |
| 5 | Detecção de tipos na importação | MIME + extensão + magic bytes para PDF, DOCX, imagens |

---

### v1.2.0 (Maio 2026)

| # | Problema | Correção |
|---|----------|----------|
| 1 | Tela azul/branca ao importar arquivo no PWA | `background-color` explícito; SW v2 |
| 2 | Ementas não reconhecidas pela IA | Injeção direta no user prompt |
| 3 | Cabeçalho centralizado em vez de justificado | Bug no `legal-formatter.ts` linha 70 corrigido |
| 4 | Recuo 4cm com conflito | `StyledParagraph` separa `text-indent` do `text-align` |
| 5 | Formatação perdida ao pressionar Enter | `keepOnSplit: true` no atributo `style` |
| 6 | Apple-touch-icon SVG | Corrigido para `icon-192.png` |

### v1.1.0 (Maio 2026)

- Botão Google Drive no cabeçalho
- Painel Administrativo (`/admin`)
- Ícones PWA reais 192×192 e 512×512
- Rate limiting (300/min geral, 30/min IA)
- Compressão gzip automática
- Novos endpoints: `env-list`, `env-set`, `db-query`, `drive-upload`

---

## 55. Referência Rápida de Provedores de IA

| Provedor | Prefixo | Melhor para | Custo |
|---------|---------|------------|-------|
| Google Gemini | `AIza...` | Documentos longos, PT-BR | Grátis |
| Anthropic Claude | `sk-ant-...` | Redação jurídica refinada | Pago |
| Groq | `gsk_...` | Velocidade (Llama 3.3) | **Grátis** |
| OpenAI GPT-4o | `sk-proj-...` | Uso geral, confiável | Pago |
| Perplexity | `pplx-...` | Busca na internet | Pago |
| OpenRouter | `sk-or-...` | 100+ modelos | Variado |
| xAI Grok | `xai-...` | Análise e raciocínio | Pago |
| Together AI | `together-...` | Baixo custo | Pago |
| Mistral | (sem prefixo) | Documentos EU/PT | Pago |
| Ollama/LM Studio | (qualquer) | **100% local, grátis** | Grátis |

---

## 56. Guia de Integrações Judiciais

### e-SAJ (TJSP, TJBA, TJSC, TJCE)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha do e-SAJ
3. Informe o tribunal (ex: `tjsp`)
4. O sistema verificará a conexão automaticamente

### PROJUDI (TJGO, TJPR, TJAM e outros)
1. Acesse Configurações → Integrações
2. Informe CPF/Login OAB e senha PROJUDI
3. Informe o tribunal (ex: `tjgo`)

### SEEU (Execução Penal — DEPEN)
1. Acesse Configurações → Integrações
2. Informe CPF do advogado e senha SEEU
3. Acesse em seeu.mj.gov.br para obter credenciais

### Eproc (TRF1, TRF4 e outros)
1. Acesse Configurações → Integrações
2. Informe CPF e senha Eproc
3. Os tribunais TRF1, TRF4 e TJRS suportam este sistema

### PJud (TJMG, TJMT, TJTO)
1. Acesse Configurações → Integrações
2. Informe CPF e senha PJud

---

## 57. SyncStorage — Armazenamento Local Resiliente

O **SyncStorage** (`@workspace/sync-storage`) é uma lib TypeScript incluída no projeto que oferece armazenamento local com fallback automático:

```
localStorage → IndexedDB → Map em memória
```

### Uso no frontend

```typescript
import { skStorage, syncStorage } from "@workspace/sync-storage";

// API rápida (singleton global)
await skStorage.set("minha-chave", "valor");
const val = await skStorage.get("minha-chave");          // string | null
const num = await skStorage.getOr("contador", "0");      // com padrão
await skStorage.setJson("config", { tema: "escuro" });   // JSON
const cfg = await skStorage.getJson<Config>("config");   // parse automático

// Classe completa
const store = new SyncStorage();
console.log(store.backend); // "localStorage" | "indexedDB" | "memory"
await store.getAll();        // todos os pares chave-valor
await store.clear();         // limpar tudo
```

### Quando usar

- Preferências de interface (tema, layout, modo IA)
- Rascunhos de documentos offline
- Cache de resultados de busca
- Histórico de sessão em apps Capacitor (Android/iOS)
- Fallback quando o banco de dados estiver indisponível

### Comportamento em diferentes ambientes

| Ambiente | Backend escolhido |
|----------|------------------|
| Navegador normal | localStorage (+ IndexedDB como backup) |
| Modo incógnito com bloqueio de storage | IndexedDB |
| App Capacitor (Android/iOS) | localStorage nativo do WebView |
| SSR / Node.js | Map em memória |
| Quota excedida no localStorage | IndexedDB automático |

---

## 58. Standalone & APK Android — v1.5.0

### Novidades v1.5.0
- **Aba "Servidor"** em Configurações: configure a URL do backend, teste conexão, execute SQL livre e visualize variáveis de ambiente — tudo sem sair do app.
- **Fetch interceptor global**: qualquer chamada `/api/...` é redirecionada para a URL configurada. Zero mudança de código ao trocar de servidor.
- **Console SQL Admin completo**: INSERT, UPDATE, DELETE, ALTER TABLE, CREATE TABLE — sem restrição de SELECT. Use com responsabilidade.
- **Projeto Android pronto** (`android/`): abra no Android Studio e clique em Build → Generate APK.
- **Sem dependência alguma da Replit**: nenhuma variável de ambiente, SDK, login ou API da Replit é necessária.
- **`vite.config.ts` independente**: PORT e BASE_PATH são opcionais (padrão: 23893 e `/`). Build funciona offline.
- **`docker-compose.yml`**: suba PostgreSQL + backend + frontend nginx em um comando.
- **`.env.example`**: template completo com todas as variáveis documentadas.
- **`Dockerfile.api`** e **`nginx.conf`** incluídos para deploy em qualquer VPS.

---

### Configuração do Servidor no App (APK)

1. Abra o app → Configurações → aba **Servidor**
2. Informe a URL do seu backend, ex.: `http://192.168.1.10:8080` ou `https://meuservidor.com`
3. Clique em **Salvar** e depois em **Testar conexão**
4. Configure suas chaves de IA nas outras abas normalmente

A URL fica salva em `localStorage` e persiste entre sessões. Para voltar ao modo web relativo (sem URL externa), clique em **Limpar**.

---

### Opção A — Docker (mais fácil)

Pré-requisito: Docker e Docker Compose instalados.

```bash
# 1. Extraia o ZIP e entre na pasta
cd sk-juridico

# 2. Configure as variáveis (edite o .env)
cp .env.example .env
nano .env   # ou notepad .env no Windows

# 3. Suba tudo com Docker
docker compose up -d

# 4. Inicialize o banco (apenas primeira vez)
docker exec sk_juridico_api node -e "
  const { checkDbAndInitStorage } = require('./storage.js');
  checkDbAndInitStorage();
"

# 5. Acesse no navegador
# http://localhost
```

---

### Opção B — Manual (sem Docker)

**Pré-requisitos**: Node.js 20+, pnpm, PostgreSQL

```bash
# 1. Instale dependências
pnpm install

# 2. Configure o banco
psql -U postgres -c "CREATE DATABASE sk_juridico;"
psql -U postgres -c "CREATE USER sk_user WITH PASSWORD 'sk_pass';"
psql -U postgres -c "GRANT ALL ON DATABASE sk_juridico TO sk_user;"

# 3. Configure o .env
cp .env.example .env
# Edite DATABASE_URL, SESSION_SECRET, etc.

# 4. Inicialize o schema do banco
pnpm --filter @workspace/db run push

# 5. Inicie o servidor
./scripts/start-servidor.sh

# 6. Sirva o frontend (em outro terminal)
# Opção simples com npx serve:
npx serve artifacts/assistente-juridico/dist/public -p 3000
# Ou configure nginx com nginx.conf incluído
```

---

### Opção C — APK Android

**Pré-requisitos**: Node.js 20+, pnpm, Android Studio com SDK 33+

```bash
# 1. Instale dependências
pnpm install

# 2. Dê permissão de execução ao script
chmod +x scripts/build-apk.sh

# 3. (Opcional) Configure URL do backend
export CAPACITOR_SERVER_URL=http://192.168.1.10:8080

# 4. Execute o script de build
./scripts/build-apk.sh
```

O script irá:
1. Compilar o frontend React (Vite)
2. Sincronizar com o projeto Android (`android/`)
3. Compilar o APK via Gradle (se Android SDK disponível)

Se o Android SDK não estiver instalado:
1. Abra a pasta `android/` no Android Studio
2. Clique em **Build → Generate Signed Bundle/APK → APK**
3. Escolha debug (teste) ou release (produção)
4. Instale o `.apk` no celular

---

### Estrutura do ZIP `sk-juridico-v1.5.0.zip`

```
sk-juridico-v1.5.0.zip
├── android/                    # Projeto Android (Capacitor) — pronto para Android Studio
│   └── app/src/main/assets/public/  # Frontend compilado (já incluído)
├── artifacts/
│   ├── assistente-juridico/
│   │   ├── src/                # Código-fonte React/TypeScript
│   │   └── dist/public/        # Build de produção (pronto para deploy)
│   └── api-server/
│       ├── src/                # Código-fonte Express
│       └── dist/               # Build de produção (index.cjs)
├── lib/db/                     # Schema Drizzle ORM
├── scripts/
│   ├── build-apk.sh            # Script de build do APK
│   └── start-servidor.sh       # Script para iniciar o servidor
├── .env.example                # Template de variáveis de ambiente
├── docker-compose.yml          # PostgreSQL + backend + nginx
├── Dockerfile.api              # Imagem Docker do backend
├── nginx.conf                  # Config nginx com proxy para /api/
├── capacitor.config.ts         # Configuração Capacitor APK
├── package.json                # Dependências pnpm
├── pnpm-lock.yaml              # Lock de dependências
└── MANUAL.md                   # Este manual
```

---

### Admin SQL — Console Completo

Em Configurações → aba **Servidor** → seção "Admin SQL", você pode executar qualquer SQL:

```sql
-- Ver todas as tabelas
SELECT table_name FROM information_schema.tables WHERE table_schema='public';

-- Contar histórico de IA
SELECT COUNT(*) FROM ai_history;

-- Limpar histórico antigo
DELETE FROM ai_history WHERE created_at < NOW() - INTERVAL '30 days';

-- Ver configurações
SELECT * FROM app_settings;

-- Alterar uma configuração
UPDATE app_settings SET value = 'novo_valor' WHERE key = 'gemini_api_key';

-- Ver estrutura de uma tabela
SELECT column_name, data_type FROM information_schema.columns
WHERE table_name = 'ai_history' ORDER BY ordinal_position;
```

> **Atenção**: O console admin permite qualquer operação, incluindo DROP TABLE e DELETE sem WHERE. Use com cuidado em produção.

---

### Variáveis de Ambiente — Referência Completa

| Variável | Obrigatória | Descrição |
|----------|-------------|-----------|
| `PORT` | Não (padrão: 8080) | Porta do servidor backend |
| `DATABASE_URL` | Recomendada | URL de conexão PostgreSQL |
| `SESSION_SECRET` | Sim (produção) | Chave secreta para sessões |
| `GEMINI_API_KEY` | Uma IA obrigatória | Google Gemini |
| `OPENAI_API_KEY` | Opcional | OpenAI GPT-4o |
| `GROQ_API_KEY` | Opcional | Groq (grátis) |
| `PERPLEXITY_API_KEY` | Opcional | Perplexity (busca web) |
| `ANTHROPIC_API_KEY` | Opcional | Claude |
| `OPENROUTER_API_KEY` | Opcional | OpenRouter (100+ modelos) |
| `APP_PASSWORD` | Opcional | Senha de acesso ao app |
| `DATAJUD_API_KEY` | Opcional | DataJud CNJ |
| `JWT_SECRET` | Opcional | Autenticação multi-usuário |
| `FCM_SERVER_KEY` | Opcional | Push notifications |
| `GOOGLE_VISION_API_KEY` | Opcional | OCR de imagens |

Todas as variáveis também podem ser configuradas via interface gráfica em:
- Configurações → **Chaves IA** (chaves de IA)
- Configurações → **Banco DB** (banco de dados)
- Configurações → **Servidor** → Variáveis de Ambiente (lista completa)

---

---

## 59. Desktop — Executável Windows/macOS/Linux (Electron)

O SK Jurídico v1.5.0 inclui um executável desktop completo baseado em **Electron**, que empacota o backend Express e o frontend React em um único instalador. Funciona 100% offline (exceto chamadas à IA que precisam de internet).

### O que está incluído no executável

| Componente | Descrição |
|-----------|-----------|
| Backend Express | Inicia automaticamente na porta 8080 |
| Frontend React | Servido diretamente pelo Electron |
| Bandeja do sistema | Ícone na barra de tarefas com menu rápido |
| Atualizações automáticas | electron-updater (produção) |
| Menu nativo | Arquivo, Editar, Visualizar, Ajuda |

### Requisitos para build

- Node.js 20+
- pnpm 9+
- API e frontend previamente compilados (`pnpm run build`)

### Build local

```bash
# 1. Compilar todos os pacotes
pnpm --filter @workspace/api-server run build
pnpm --filter @workspace/assistente-juridico run build

# 2. Instalar dependências do Electron
cd artifacts/desktop
npm install

# 3. Gerar executável para sua plataforma
npm run build:win    # Windows (.exe + instalador NSIS)
npm run build:mac    # macOS (.dmg)
npm run build:linux  # Linux (.AppImage + .deb)
npm run build:all    # Todas as plataformas

# Ou usar o script:
bash scripts/build-desktop.sh
```

### Executáveis gerados

```
artifacts/desktop/dist-electron/
├── SK Juridico Setup 1.5.0.exe      # Windows — instalador
├── SK Juridico 1.5.0.exe            # Windows — portable (sem instalar)
├── SK Juridico 1.5.0.dmg            # macOS — disk image
├── SK Juridico 1.5.0.AppImage       # Linux — executável universal
└── SK Juridico_1.5.0_amd64.deb     # Linux — pacote Debian/Ubuntu
```

### Configuração inicial (primeira execução)

1. Abra o executável — o backend inicia automaticamente em segundo plano
2. Vá em **Configurações → Banco DB** e informe a URL PostgreSQL  
   (ou deixe em branco para usar armazenamento em memória)
3. Configure suas chaves de IA em **Configurações → Chaves de API**
4. Pronto — o app funciona normalmente como na versão web

### Arquivo `.env` no modo desktop

Coloque um arquivo `.env` na mesma pasta do executável para definir variáveis de ambiente:

```env
DATABASE_URL=postgresql://usuario:senha@localhost:5432/sk_juridico
SESSION_SECRET=sua-chave-secreta-aqui
PORT=8080
```

### Atualização automática

Em produção, o Electron verificará automaticamente atualizações usando `electron-updater`. Configure um servidor de atualização ou use GitHub Releases (padrão). Ao detectar uma nova versão, o usuário é notificado e pode instalar sem sair do app.

### Build cross-platform no GitHub Actions

O workflow `.github/workflows/build-desktop.yml` gera executáveis para todas as plataformas automaticamente a cada release (tag `v*`). Veja a seção 25.

---

## 60. EAS — Build APK na Nuvem (sem Android Studio)

O **EAS** (Expo Application Services) permite compilar o APK Android ou bundle iOS **sem precisar instalar Android Studio ou Xcode** localmente. O build acontece nos servidores da Expo gratuitamente (até 30 builds/mês no plano gratuito).

### Por que usar EAS

| Situação | Solução recomendada |
|---------|---------------------|
| Tem Android Studio instalado | `scripts/build-apk.sh` (build local) |
| Não tem Android Studio | `scripts/build-eas.sh` (build na nuvem) |
| CI/CD no GitHub | `.github/workflows/build-android.yml` |
| Quer distribuir na Play Store | EAS + perfil `production` (AAB) |

### Pré-requisitos EAS

```bash
# 1. Criar conta gratuita em https://expo.dev
# 2. Instalar EAS CLI
npm install -g @expo/eas-cli

# 3. Fazer login
eas login
```

### Build APK debug (desenvolvimento)

```bash
bash scripts/build-eas.sh
# Ou diretamente:
EAS_PROFILE=development bash scripts/build-eas.sh
```

### Build APK release (distribuição)

```bash
EAS_PROFILE=preview bash scripts/build-eas.sh
```

### Build AAB para Google Play

```bash
EAS_PROFILE=production bash scripts/build-eas.sh
```

### Perfis de build (`eas.json`)

| Perfil | Formato | Uso |
|--------|---------|-----|
| `development` | APK debug | Testes internos, dispositivo físico |
| `preview` | APK release | Distribuição manual, beta testers |
| `production` | AAB (App Bundle) | Google Play Store |

### Acompanhar o build

Após iniciar, o EAS exibe um link para acompanhar o build em tempo real em `https://expo.dev`. Quando concluído, o arquivo APK/AAB fica disponível para download direto no painel.

### Download e instalação do APK

```
1. Baixe o APK do painel EAS ou do GitHub Actions
2. Transfira para o celular Android
3. Abra o arquivo no celular
4. Configurações → Segurança → Fontes desconhecidas → Permitir
5. Instalar
6. Abra o app → Configurações → URL do servidor
   Informe: https://seu-backend.com  (ou IP local)
```

### Configurar backend no APK

No primeiro uso, o app precisa saber onde está o backend:

1. Abra o app instalado
2. Vá em **Configurações → Servidor**
3. Informe a URL do backend: `https://seudominio.com` ou `http://192.168.1.10:8080`
4. Clique em **Testar conexão**
5. Se OK, configure as chaves de IA normalmente

A URL fica salva em SyncStorage e persiste entre sessões.

---

---
# 🛠 Relatório de correções

**Data:** 05/04/2026
**Projeto:** Assistente Jurídico — Integração das correções do CodeSpace

---

## 1. Editor de Texto (TipTap)

| Correção | Status |
|---|---|
| `onReady` com `useCallback` estável (evita cursor pulando) | ✅ Aplicado — idêntico ao pacote externo |
| `onChange` com guard `lastSetInitData` (evita renders duplicados) | ✅ Aplicado — idêntico |
| Bibliotecas TipTap (14 extensões, versão 3.20.1) | ✅ Idênticas ao pacote externo |
| Nenhuma biblioteca de editor removida ou conflitante | ✅ Confirmado |

**Verificação:** `diff tiptap-editor.tsx` → **ZERO diferenças** entre pacote externo e app atual.

---

## 2. Chat de Voz — Jurídico (/)

| Correção | Status |
|---|---|
| `continuous=false` no Speech Recognition (captura mais limpa) | ✅ Aplicado |
| `recognition.stop()` explícito após captura (evita texto duplicado) | ✅ Aplicado |
| Guard `alreadySent` contra envio duplo | ✅ Aplicado |
| Timeout 500ms entre tentativas (mais estável) | ✅ Aplicado |
| TTS fallback rate 1.15x (fala mais rápida) | ✅ Aplicado |
| Preferência voz Google PT-BR no fallback | ✅ Aplicado |
| Pitch 1.05 (tom mais natural) | ✅ Aplicado |

---

## 3. Chat de Voz — Campo Livre (/codigo)

| Correção | Status |
|---|---|
| Chat de voz completo (modal com histórico) | ✅ Adicionado (não existia antes) |
| Botão "VOZ" no header do Assistente Livre | ✅ Adicionado |
| TTS com edge-tts + fallback speechSynthesis | ✅ Adicionado |
| Digitação como alternativa ao microfone | ✅ Adicionado |
| Usa mesma chave/provedor configurado no Campo Livre | ✅ Adicionado |
| Ditado de texto: `continuous=false` com stop imediato | ✅ Aplicado |
| Guard `captured` contra captura duplicada | ✅ Aplicado |

---

## 4. Backend — Rotas e IA

| Correção | Status |
|---|---|
| Gemini direto via `AI_INTEGRATIONS_GEMINI_API_KEY` em `geminiStream()` | ✅ Aplicado |
| Gemini direto via `AI_INTEGRATIONS_GEMINI_API_KEY` em `geminiStreamMessages()` | ✅ Aplicado |
| Modelo `gemini-2.5-flash` como fallback padrão | ✅ Aplicado |
| Placeholder nas chaves OpenAI/Gemini (evita crash sem env var) | ✅ Aplicado |
| Rotas CNJ Comunicações (`/api/cnj/comunicacoes`) | ✅ Adicionado |
| Download certidões CNJ (`/api/cnj/comunicacoes/certidao/:hash`) | ✅ Adicionado |
| Fatal error handler com `process.exit(1)` | ✅ Aplicado |

---

## 5. Frontend — Páginas e Navegação

| Correção | Status |
|---|---|
| Página Comunicações CNJ (`/comunicacoes`) | ✅ Adicionada |
| Link "Comunicações" no menu do Jurídico | ✅ Adicionado |
| Ordem do menu: PDPJ → Comunicações → Tramitação | ✅ Aplicado |
| Rota `/comunicacoes` em App.tsx | ✅ Adicionada |
| ErrorBoundary envolvendo todas as rotas | ✅ Já existia |

---

## 6. PWA e Produção

| Correção | Status |
|---|---|
| Cache control `no-cache` para `sw.js` (service worker) | ✅ Aplicado |
| Cache control `no-cache` para `manifest.json` | ✅ Aplicado |
| TTS edge-tts com `--rate=+18%` (velocidade aumentada) | ✅ Já estava aplicado |
| `python3` em vez de `python` para edge-tts | ✅ Já estava aplicado |

---

## 7. Banco de Dados

| Item | Status |
|---|---|
| Schema (`shared/schema.ts`) — 16 tabelas | ✅ Idêntico ao pacote externo |
| Storage (`server/storage.ts`) | ✅ Idêntico ao pacote externo |
| Nenhuma tabela nova necessária | ✅ Confirmado |

**Tabelas verificadas:** users, snippets, custom_actions, ementas, ai_history, prompt_templates, doc_templates, shared_pareceres, processos_monitorados, app_settings, tramitacao_publicacoes, djen_clientes, djen_publicacoes, djen_execucoes, conversations, messages.

---

## 8. Dependências (package.json)

| Item | Status |
|---|---|
| Todas as dependências do pacote externo presentes | ✅ Confirmado |
| Nenhuma biblioteca removida indevidamente | ✅ Confirmado |
| `axios` adicionado (necessário para rotas CNJ) | ✅ Extra nosso |

---

## 9. Variáveis de Ambiente

| Variável | Status |
|---|---|
| `DATABASE_URL` | ✅ Configurada |
| `SESSION_SECRET` | ✅ Configurada |
| `DATAJUD_API_KEY` | ✅ Configurada |
| `PDPJ_PEM_PRIVATE_KEY` | ✅ Configurada |
| `AI_INTEGRATIONS_GEMINI_API_KEY` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_GEMINI_BASE_URL` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_OPENAI_API_KEY` | ✅ Configurada (Replit) |
| `AI_INTEGRATIONS_OPENAI_BASE_URL` | ✅ Configurada (Replit) |

---

## Método de Verificação

Todas as correções foram verificadas por comparação direta (`diff`) entre os arquivos do pacote externo (`/tmp/extract_complete/`) e os arquivos atuais do projeto. Os seguintes arquivos foram confirmados como **100% idênticos**:

- `client/src/components/tiptap-editor.tsx`
- `shared/schema.ts`
- `server/storage.ts`
- `tailwind.config.ts`
- Todos os 40+ componentes UI em `client/src/components/ui/`
- Todas as integrações em `client/replit_integrations/` e `server/replit_integrations/`

As únicas diferenças restantes são:
1. `data-testid` extras no Campo Livre (melhoria nossa para testes)
2. Cores do ErrorBoundary (tema escuro vs claro — puramente cosmético)

**Conclusão:** Todas as correções do pacote externo (CodeSpace) foram integradas com sucesso.

---

*Relatório gerado automaticamente em 05/04/2026*

---
# 🧭 Mapa de rotas do 1.7.6


- ❌ não existe · GET `/api/v2/connection` · tela: _sobras-do-replit/automation/files/src/triggers/slackTriggers.ts:132
- ✅ existe · GET `/api/_erros` · tela: client/public/cacador-erros.js:62
- ✅ existe · DELETE `/api/_erros` · tela: client/public/cacador-erros.js:132
- ⚠️ nome parecido · GET `/api/tags` → certo: `/api/tts` · tela: client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/ai-code-studio.js:2, client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/limpador.js:2, client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/projeto-lab.js:2, client/public/ferramentas/mini-juridico/ferramentas/limpador.html:552, client/public/ferramentas/mini-juridico/js/10-ia.js:126
- ❌ não existe · GET `/api/chat` · tela: client/public/ferramentas/mini-juridico/ferramentas/cacabug/ferramentas/limpador.js:2, client/public/ferramentas/mini-juridico/ferramentas/limpador.html:486
- ❌ não existe · GET `/api/ai/chat` · tela: client/public/ferramentas/mini-juridico/ferramentas/comparador.html:314
- ❌ não existe · GET `/api/version` · tela: client/public/ferramentas/mini-juridico/js/10-ia.js:125
- ❌ não existe · POST `/api/pull` · tela: client/public/ferramentas/mini-juridico/js/80-config.js:139
- ✅ existe · GET `/api/ollama/status` · tela: client/public/ollama.html:92, client/src/components/ollama-card.tsx:34
- ⚠️ método diferente · GET `/api/ollama/ligar` · tela: client/public/ollama.html:94, client/src/components/ollama-card.tsx:42
- ⚠️ método diferente · GET `/api/ollama/baixar` · tela: client/public/ollama.html:99, client/src/components/ollama-card.tsx:49
- ✅ existe · GET `/api/prazos/alertas` · tela: client/public/sw.js:177
- ✅ existe · GET `/api/auth/check` · tela: client/src/App.tsx:129
- ✅ existe · POST `/api/tts` · tela: client/src/pages/codigo.tsx:174, client/src/pages/jurisprudencia.tsx:402, client/src/pages/legal-assistant.tsx:540
- ✅ existe · POST `/api/code-assistant` · tela: client/src/pages/codigo.tsx:207, client/src/pages/codigo.tsx:391, client/src/pages/legal-assistant.tsx:1266
- ✅ existe · POST `/api/cnj/comunicacoes` · tela: client/src/pages/comunicacoes-cnj.tsx:110
- ✅ existe · GET `/api/settings/app-info` · tela: client/src/pages/configuracoes.tsx:487
- ✅ existe · GET `/api/corporativo/advogado/cpf/:p` · tela: client/src/pages/consulta-corporativo.tsx:116
- ✅ existe · GET `/api/corporativo/advogado/oab/:p/:p` · tela: client/src/pages/consulta-corporativo.tsx:141
- ✅ existe · GET `/api/corporativo/magistrados/:p` · tela: client/src/pages/consulta-corporativo.tsx:166
- ✅ existe · GET `/api/pdpj/status` · tela: client/src/pages/consulta-pdpj.tsx:78
- ✅ existe · POST `/api/pdpj/test-connection` · tela: client/src/pages/consulta-pdpj.tsx:114
- ✅ existe · POST `/api/pdpj/comunicacoes` · tela: client/src/pages/consulta-pdpj.tsx:135
- ✅ existe · POST `/api/pdpj/representados` · tela: client/src/pages/consulta-pdpj.tsx:160
- ✅ existe · POST `/api/pdpj/habilitacao` · tela: client/src/pages/consulta-pdpj.tsx:190
- ✅ existe · POST `/api/pdpj/pessoa` · tela: client/src/pages/consulta-pdpj.tsx:219
- ✅ existe · POST `/api/datajud/consulta` · tela: client/src/pages/consulta-processual.tsx:141, client/src/pages/consulta-processual.tsx:222, client/src/pages/painel-processos.tsx:220, client/src/pages/painel-processos.tsx:267
- ✅ existe · POST `/api/datajud/consulta-oab` · tela: client/src/pages/consulta-processual.tsx:183, client/src/pages/painel-processos.tsx:138
- ✅ existe · GET `/api/auth/escritorio/check` · tela: client/src/pages/escritorio.tsx:57
- ✅ existe · GET `/api/auth/escritorio/perfil` · tela: client/src/pages/escritorio.tsx:75
- ✅ existe · GET `/api/auth/escritorio/usuarios` · tela: client/src/pages/escritorio.tsx:84
- ✅ existe · POST `/api/auth/escritorio/login` · tela: client/src/pages/escritorio.tsx:95
- ✅ existe · POST `/api/auth/escritorio/registro` · tela: client/src/pages/escritorio.tsx:120
- ✅ existe · PUT `/api/auth/escritorio/perfil` · tela: client/src/pages/escritorio.tsx:150
- ✅ existe · POST `/api/auth/escritorio/usuario` · tela: client/src/pages/escritorio.tsx:164
- ✅ existe · DELETE `/api/auth/escritorio/usuario/:p` · tela: client/src/pages/escritorio.tsx:181
- ✅ existe · GET `/api/custom-actions` · tela: client/src/pages/jurisprudencia.tsx:459, client/src/pages/jurisprudencia.tsx:787, client/src/pages/jurisprudencia.tsx:799, client/src/pages/jurisprudencia.tsx:810, client/src/pages/legal-assistant.tsx:716, client/src/pages/legal-assistant.tsx:1051, client/src/pages/legal-assistant.tsx:1063, client/src/pages/legal-assistant.tsx:1074
- ✅ existe · GET `/api/ementas` · tela: client/src/pages/jurisprudencia.tsx:463, client/src/pages/jurisprudencia.tsx:821, client/src/pages/jurisprudencia.tsx:833, client/src/pages/jurisprudencia.tsx:844, client/src/pages/legal-assistant.tsx:720, client/src/pages/legal-assistant.tsx:1085, client/src/pages/legal-assistant.tsx:1097, client/src/pages/legal-assistant.tsx:1108
- ✅ existe · GET `/api/ai-history` · tela: client/src/pages/jurisprudencia.tsx:467, client/src/pages/jurisprudencia.tsx:728, client/src/pages/jurisprudencia.tsx:738, client/src/pages/jurisprudencia.tsx:1281, client/src/pages/jurisprudencia.tsx:1370, client/src/pages/jurisprudencia.tsx:1462, client/src/pages/legal-assistant.tsx:724, client/src/pages/legal-assistant.tsx:985, client/src/pages/legal-assistant.tsx:995, client/src/pages/legal-assistant.tsx:1637, client/src/pages/legal-assistant.tsx:1739, client/src/pages/legal-assistant.tsx:1845
- ✅ existe · GET `/api/prompt-templates` · tela: client/src/pages/jurisprudencia.tsx:481, client/src/pages/jurisprudencia.tsx:507, client/src/pages/jurisprudencia.tsx:519, client/src/pages/jurisprudencia.tsx:530, client/src/pages/legal-assistant.tsx:738, client/src/pages/legal-assistant.tsx:764, client/src/pages/legal-assistant.tsx:776, client/src/pages/legal-assistant.tsx:787
- ✅ existe · POST `/api/prompt-templates` · tela: client/src/pages/jurisprudencia.tsx:503, client/src/pages/legal-assistant.tsx:760
- ✅ existe · PATCH `/api/prompt-templates/:p` · tela: client/src/pages/jurisprudencia.tsx:515, client/src/pages/legal-assistant.tsx:772
- ✅ existe · DELETE `/api/prompt-templates/:p` · tela: client/src/pages/jurisprudencia.tsx:527, client/src/pages/legal-assistant.tsx:784
- ✅ existe · GET `/api/doc-templates` · tela: client/src/pages/jurisprudencia.tsx:578, client/src/pages/jurisprudencia.tsx:587, client/src/pages/jurisprudencia.tsx:599, client/src/pages/jurisprudencia.tsx:610, client/src/pages/jurisprudencia.tsx:668, client/src/pages/legal-assistant.tsx:835, client/src/pages/legal-assistant.tsx:844, client/src/pages/legal-assistant.tsx:856, client/src/pages/legal-assistant.tsx:867, client/src/pages/legal-assistant.tsx:925
- ✅ existe · POST `/api/doc-templates` · tela: client/src/pages/jurisprudencia.tsx:583, client/src/pages/legal-assistant.tsx:840, client/src/pages/templates-juridicos.tsx:923
- ✅ existe · PATCH `/api/doc-templates/:p` · tela: client/src/pages/jurisprudencia.tsx:595, client/src/pages/legal-assistant.tsx:852
- ✅ existe · DELETE `/api/doc-templates/:p` · tela: client/src/pages/jurisprudencia.tsx:607, client/src/pages/legal-assistant.tsx:864
- ✅ existe · POST `/api/doc-templates/upload-docx` · tela: client/src/pages/jurisprudencia.tsx:665, client/src/pages/legal-assistant.tsx:922
- ✅ existe · POST `/api/export/word-with-template` · tela: client/src/pages/jurisprudencia.tsx:693, client/src/pages/legal-assistant.tsx:950
- ✅ existe · DELETE `/api/ai-history/:p` · tela: client/src/pages/jurisprudencia.tsx:725, client/src/pages/legal-assistant.tsx:982
- ✅ existe · DELETE `/api/ai-history` · tela: client/src/pages/jurisprudencia.tsx:735, client/src/pages/legal-assistant.tsx:992
- ✅ existe · POST `/api/custom-actions` · tela: client/src/pages/jurisprudencia.tsx:783, client/src/pages/legal-assistant.tsx:1047
- ✅ existe · PATCH `/api/custom-actions/:p` · tela: client/src/pages/jurisprudencia.tsx:795, client/src/pages/legal-assistant.tsx:1059
- ✅ existe · DELETE `/api/custom-actions/:p` · tela: client/src/pages/jurisprudencia.tsx:807, client/src/pages/legal-assistant.tsx:1071
- ✅ existe · POST `/api/ementas` · tela: client/src/pages/jurisprudencia.tsx:817, client/src/pages/legal-assistant.tsx:1081
- ✅ existe · PATCH `/api/ementas/:p` · tela: client/src/pages/jurisprudencia.tsx:829, client/src/pages/legal-assistant.tsx:1093
- ✅ existe · DELETE `/api/ementas/:p` · tela: client/src/pages/jurisprudencia.tsx:841, client/src/pages/legal-assistant.tsx:1105
- ✅ existe · POST `/api/jurisprudencia/buscar` · tela: client/src/pages/jurisprudencia.tsx:951, client/src/pages/legal-assistant.tsx:1218
- ✅ existe · POST `/api/import/url` · tela: client/src/pages/jurisprudencia.tsx:1010, client/src/pages/legal-assistant.tsx:1324
- ✅ existe · POST `/api/upload/extract-text` · tela: client/src/pages/jurisprudencia.tsx:1063, client/src/pages/jurisprudencia.tsx:1558, client/src/pages/jurisprudencia.tsx:1601, client/src/pages/legal-assistant.tsx:1380, client/src/pages/legal-assistant.tsx:1945, client/src/pages/legal-assistant.tsx:1988
- ✅ existe · POST `/api/upload/transcribe` · tela: client/src/pages/jurisprudencia.tsx:1124, client/src/pages/legal-assistant.tsx:1453
- ✅ existe · POST `/api/ai/process` · tela: client/src/pages/jurisprudencia.tsx:1237, client/src/pages/jurisprudencia.tsx:1317, client/src/pages/legal-assistant.tsx:1584, client/src/pages/legal-assistant.tsx:1678
- ✅ existe · POST `/api/ai-history` · tela: client/src/pages/jurisprudencia.tsx:1276, client/src/pages/jurisprudencia.tsx:1365, client/src/pages/jurisprudencia.tsx:1457, client/src/pages/legal-assistant.tsx:1632, client/src/pages/legal-assistant.tsx:1734, client/src/pages/legal-assistant.tsx:1840
- ✅ existe · POST `/api/ai/refine` · tela: client/src/pages/jurisprudencia.tsx:1414, client/src/pages/legal-assistant.tsx:1788
- ✅ existe · GET `/api/demo-key-status` · tela: client/src/pages/legal-assistant.tsx:484
- ✅ existe · GET `/api/demo-key-config` · tela: client/src/pages/legal-assistant.tsx:488
- ✅ existe · POST `/api/voice-chat` · tela: client/src/pages/legal-assistant.tsx:626
- ✅ existe · POST `/api/settings/drive-upload` · tela: client/src/pages/legal-assistant.tsx:2441
- ✅ existe · POST `/api/demo-key-config` · tela: client/src/pages/legal-assistant.tsx:4447, client/src/pages/legal-assistant.tsx:4477, client/src/pages/legal-assistant.tsx:5019, client/src/pages/legal-assistant.tsx:5051
- ✅ existe · GET `/api/ai-usage-summary` · tela: client/src/pages/legal-assistant.tsx:4507
- ✅ existe · POST `/api/ai-usage-credit` · tela: client/src/pages/legal-assistant.tsx:4540
- ✅ existe · POST `/api/demo-key-test` · tela: client/src/pages/legal-assistant.tsx:4991
- ✅ existe · POST `/api/auth/login` · tela: client/src/pages/login.tsx:24
- ✅ existe · GET `/api/processos` · tela: client/src/pages/painel-processos.tsx:108, client/src/pages/painel-processos.tsx:114, client/src/pages/painel-processos.tsx:122, client/src/pages/painel-processos.tsx:177, client/src/pages/painel-processos.tsx:205, client/src/pages/painel-processos.tsx:251, client/src/pages/painel-processos.tsx:287
- ✅ existe · DELETE `/api/processos/:p` · tela: client/src/pages/painel-processos.tsx:112
- ✅ existe · PATCH `/api/processos/:p` · tela: client/src/pages/painel-processos.tsx:120, client/src/pages/painel-processos.tsx:280
- ✅ existe · POST `/api/processos` · tela: client/src/pages/painel-processos.tsx:165, client/src/pages/painel-processos.tsx:191, client/src/pages/painel-processos.tsx:238
- ✅ existe · POST `/api/code/run` · tela: client/src/pages/playground.tsx:511
- ✅ existe · GET `/api/snippets` · tela: client/src/pages/playground.tsx:793, client/src/pages/playground.tsx:796, client/src/pages/playground.tsx:824, client/src/pages/playground.tsx:839, client/src/pages/playground.tsx:851
- ✅ existe · POST `/api/snippets` · tela: client/src/pages/playground.tsx:815
- ✅ existe · DELETE `/api/snippets/:p` · tela: client/src/pages/playground.tsx:836
- ✅ existe · PATCH `/api/snippets/:p` · tela: client/src/pages/playground.tsx:847
- ✅ existe · POST `/api/previdenciario/extrair` · tela: client/src/pages/previdenciario.tsx:335
- ✅ existe · GET `/api/djen/config` · tela: client/src/pages/robo-djen.tsx:101, client/src/pages/robo-djen.tsx:103, client/src/pages/robo-djen.tsx:114
- ✅ existe · PUT `/api/djen/config` · tela: client/src/pages/robo-djen.tsx:112, client/src/pages/robo-djen.tsx:125
- ✅ existe · POST `/api/djen/gerar-token` · tela: client/src/pages/robo-djen.tsx:126
- ✅ existe · GET `/api/djen/clientes` · tela: client/src/pages/robo-djen.tsx:145, client/src/pages/robo-djen.tsx:168, client/src/pages/robo-djen.tsx:179
- ✅ existe · POST `/api/djen/clientes` · tela: client/src/pages/robo-djen.tsx:166
- ✅ existe · DELETE `/api/djen/clientes/:p` · tela: client/src/pages/robo-djen.tsx:177
- ✅ existe · GET `/api/djen/publicacoes` · tela: client/src/pages/robo-djen.tsx:186, client/src/pages/robo-djen.tsx:208
- ✅ existe · POST `/api/djen/executar` · tela: client/src/pages/robo-djen.tsx:205
- ✅ existe · GET `/api/pesquisa/oab` · tela: client/src/pages/robo-djen.tsx:232
- ✅ existe · GET `/api/pesquisa/processo` · tela: client/src/pages/robo-djen.tsx:258
- ✅ existe · GET `/api/jwt/status` · tela: client/src/pages/token-generator.tsx:61
- ✅ existe · POST `/api/jwt/generate` · tela: client/src/pages/token-generator.tsx:92
- ✅ existe · GET `/api/settings/tramitacao_token` · tela: client/src/pages/tramitacao.tsx:52, client/src/pages/tramitacao.tsx:62
- ✅ existe · PUT `/api/settings/tramitacao_token` · tela: client/src/pages/tramitacao.tsx:60
- ✅ existe · GET `/api/tramitacao/clientes` · tela: client/src/pages/tramitacao.tsx:63, client/src/pages/tramitacao.tsx:86, client/src/pages/tramitacao.tsx:88, client/src/pages/tramitacao.tsx:100
- ✅ existe · GET `/api/tramitacao/test` · tela: client/src/pages/tramitacao.tsx:74
- ✅ existe · GET `/api/tramitacao/clientes/:p` · tela: client/src/pages/tramitacao.tsx:102
- ✅ existe · GET `/api/tramitacao/notas` · tela: client/src/pages/tramitacao.tsx:111, client/src/pages/tramitacao.tsx:114, client/src/pages/tramitacao.tsx:115
- ✅ existe · GET `/api/tramitacao/usuarios` · tela: client/src/pages/tramitacao.tsx:124, client/src/pages/tramitacao.tsx:126
- ✅ existe · POST `/api/tramitacao/notas` · tela: client/src/pages/tramitacao.tsx:136
- ✅ existe · DELETE `/api/tramitacao/notas/:p` · tela: client/src/pages/tramitacao.tsx:152
- ✅ existe · GET `/api/tramitacao/publicacoes` · tela: client/src/pages/tramitacao.tsx:158, client/src/pages/tramitacao.tsx:168, client/src/pages/tramitacao.tsx:182
- ✅ existe · POST `/api/tramitacao/sync-publicacoes` · tela: client/src/pages/tramitacao.tsx:166
- ✅ existe · PATCH `/api/tramitacao/publicacoes/:p/lida` · tela: client/src/pages/tramitacao.tsx:181
- ✅ existe · GET `/api/health` · tela: electron/main.cjs:41

## 📘 Só no manual
- POST `/api/assinatura/assinar` (_sobras-do-replit/MANUAL.md:625)
- GET `/api/assinatura` (_sobras-do-replit/MANUAL.md:626)
- GET `/POST` (_sobras-do-replit/MANUAL.md:659)
- POST `/api/pje/auth` (_sobras-do-replit/MANUAL.md:660)
- GET `/api/pje/processos/:p` (_sobras-do-replit/MANUAL.md:661)
- POST `/api/pje/processos/:p/peticionar` (_sobras-do-replit/MANUAL.md:662)
- POST `/api/ai/stream` (_sobras-do-replit/MANUAL.md:828)
- POST `/api/ai/models` (_sobras-do-replit/MANUAL.md:830)
- PUT `/DELETE` (_sobras-do-replit/MANUAL.md:848)
- GET `/POST/PATCH/DELETE` (_sobras-do-replit/MANUAL.md:874)
- GET `/DELETE` (_sobras-do-replit/MANUAL.md:878)
- POST `/api/upload` (_sobras-do-replit/MANUAL.md:883)
- POST `/api/extra/drive-upload` (_sobras-do-replit/MANUAL.md:885)
- POST `/api/jurisprudencia/datajud` (_sobras-do-replit/MANUAL.md:891)
- POST `/api/jurisprudencia/stf` (_sobras-do-replit/MANUAL.md:892)
- POST `/api/jurisprudencia/stj` (_sobras-do-replit/MANUAL.md:893)
- POST `/api/jurisprudencia/tst` (_sobras-do-replit/MANUAL.md:894)
- GET `/api/config` (_sobras-do-replit/MANUAL.md:900)
- POST `/api/config/template` (_sobras-do-replit/MANUAL.md:901)

## 🖥 No servidor, sem uso na tela
- POST `/api/assinatura/hash`
- POST `/api/assinatura/birdid/authorize`
- POST `/api/assinatura/birdid/token`
- GET `/api/assinatura/birdid/certificado`
- POST `/api/assinatura/birdid/assinar`
- POST `/api/assinatura/vidaas/authorize`
- GET `/api/assinatura/lista`
- POST `/api/assinatura/verificar`
- GET `/api/assinatura/config/status`
- POST `/api/auth/escritorio/refresh`
- POST `/api/auth/escritorio/logout`
- GET `/api/collab/rooms`
- POST `/api/collab/rooms`
- GET `/api/collab/rooms/:p`
- POST `/api/collab/rooms/:p/join`
- POST `/api/collab/rooms/:p/update`
- POST `/api/collab/rooms/:p/cursor`
- GET `/api/collab/rooms/:p/events`
- GET `/api/collab/rooms/:p/history`
- DELETE `/api/collab/rooms/:p/leave`
- GET `/api/djen/execucoes`
- GET `/api/processos-monitorados`
- POST `/api/processos-monitorados`
- PATCH `/api/processos-monitorados/:p`
- DELETE `/api/processos-monitorados/:p`
- POST `/api/share/parecer`
- POST `/api/webhooks/tramitacao`
- POST `/api/drive/upload`
- GET `/api/drive/listar`
- GET `/api/drive/download/:p`
- DELETE `/api/drive/arquivo/:p`
- POST `/api/drive/sync/push`
- POST `/api/drive/oauth/refresh`
- GET `/api/drive/sync/status`
- GET `/api/drive/config/status`
- GET `/api/datajud/tribunais`
- POST `/api/export/word`
- POST `/api/template/vars/preview`
- GET `/api/template/vars/lista`
- GET `/api/export/download-package`
- GET `/api/healthz`
- GET `/api/integracoes/status`
- POST `/api/integracoes/credenciais`
- DELETE `/api/integracoes/credenciais/:p`
- POST `/api/integracoes/esaj/consulta`
- POST `/api/integracoes/projudi/consulta`
- POST `/api/integracoes/eproc/consulta`
- POST `/api/integracoes/pjud/consulta`
- POST `/api/settings/key-detect`
- GET `/api/integracoes/sistemas`
- POST `/api/integracoes/stf/buscar`
- POST `/api/integracoes/stj/buscar`
- POST `/api/integracoes/tjsp/processo`
- POST `/api/integracoes/tst/buscar`
- GET `/api/jurisprudencia/tribunais`
- POST `/api/jurisprudencia/processo`
- POST `/api/jurisprudencia/buscar-ia`
- GET `/api/pje/consulta/:p`
- POST `/api/pje/consulta`
- GET `/api/pje/movimentos/:p`
- GET `/api/pje/tribunais`
- GET `/api/pje/config/status`
- GET `/api/prazos`
- POST `/api/prazos`
- PUT `/api/prazos/:p/status`
- POST `/api/prazos/fcm/token`
- DELETE `/api/prazos/fcm/token`
- POST `/api/prazos/fcm/test`
- POST `/api/auth/logout`
- GET `/api/settings/ai-config`
- PUT `/api/settings/ai-config`
- GET `/api/settings/system-status`
- PUT `/api/settings/app-password`
- POST `/api/settings/database-reconnect`
- GET `/api/perplexity-key-status`
- POST `/api/export/docx`
- POST `/api/git-push`
- GET `/api/settings/db-status`
- POST `/api/settings/db-test`
- POST `/api/settings/db-init`
- GET `/api/settings/env-list`
- POST `/api/settings/env-set`
- POST `/api/settings/db-query`
- POST `/api/settings/db-query-admin`
- GET `/api/settings/db-describe/:p`
- GET `/api/status`
- GET `/api/status/ia`
- GET `/api/status/banco`
- GET `/api/status/integracoes`
- POST `/api/extract-text`
- POST `/api/import-url`
- POST `/api/upload/ocr`
