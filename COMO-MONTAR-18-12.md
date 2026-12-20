# ⚖️ SK Jurídico 1.7.6 — conserto de 18/12 (J)

## O que foi consertado
- **🧩 Plano B (a "recepção" dentro do app):** quando não tem servidor (APK, PWA, abrir pelo index, Servir), a IA agora usa **qualquer chave** que você salvou: Gemini, OpenRouter, Groq ou a Chave Própria. Antes era só Gemini.
- As chaves de **Groq/OpenRouter salvas em Configurações** agora ficam guardadas no aparelho (antes davam erro sem servidor), e a tela Configurações mostra ✓ quando tem chave.
- **Ler PDF e Word** (botão Arquivo), **baixar Word** (.docx com margens ABNT), **buscar jurisprudência no DataJud** e **ler site** agora funcionam sem servidor (o arquivo `client/public/sk-porteiro.js` faz isso no aparelho).
- A página do **🦙 Ollama** também usa o plano B (não dá mais "HTTP 501").
- Templates: um modelo sem texto não derruba mais a tela.
- Tirei a pasta `_sobras-do-replit` (lixo do Replit).
- **Servidor sem banco (Termux / PC sem Neon):** 📅 Prazos e alertas não dão mais erro 500 — ficam guardados no próprio jurídico. Assinaturas e Drive mostram lista vazia em vez de erro.
- **(D) Montagem no GitHub:** o arquivo `robo-djen.tsx` não tinha subido porque um exemplo de chave dentro dele parecia uma chave de verdade (o enviador bloqueia "segredos"). Troquei esses exemplos (e os exemplos de endereço de banco com usuário e senha) por textos que não parecem segredo. Nenhuma chave de verdade existe no projeto.
- **🧰 Kits atualizados** (Ferramentas): ⚖️ Mini Jurídico 18/12-AQ, 🐞 Caça-Bug 2.35 e 💬 Meu Chat 08/12-D — todos com o AI Studio 18/12-U.

- **(E) Se a montagem der erro:** em Artifacts aparece **ERRO-PARA-O-CLAUDE** — é só baixar e mandar esse arquivo (não precisa copiar registro).

- **(G) Chave do Gemini nova (começa com AQ.):** agora é reconhecida. E a chave salva no campo do Gemini vale sempre como Gemini, comece com o que começar.

- **(H) Telas que nunca abriram:** 🧮 Auditoria e ⚖️ Comparador apontavam para arquivos que não existiam. Agora a Auditoria abre a Calculadora da Sentença e o Comparador abre o Comparador de Versões. Voltaram para 🧰 Ferramentas: 🧪 Laboratório HTML, 📎 Juntador, 🗂 Organizador e 📚 Colecionador.

- **(I) 🐘 Banco Neon SEM servidor:** na versão index / APK / Netlify, vá em Configurações → Banco DB, cole o endereço do Neon e toque em Testar. Daí em diante ementas, histórico, modelos, prazos etc. vão para o Neon (uma tabela fixa para cada coisa: sk_ementas, sk_ai_history…) e aparecem em qualquer aparelho. O endereço fica SÓ no aparelho. As chaves das IAs continuam só no aparelho. Para desligar: cole a palavra desligar e toque em Testar.

- **(J) Perto de onde se faz a petição:** botões 🔎 **Extrator** (Extrator Jurídico: tira do processo as partes, datas e valores) e 🧮 **Calculadora** na barra de cima, ao lado de Meu Chat e Ferramentas. Em 🧰 Ferramentas também entrou o 🌐 Extrator de Sites.

## Como montar (o GitHub faz tudo — o celular não precisa aguentar nada)
1. Mande esta pasta para um repositório **privado** no GitHub (pelo Caça-Bug / Mini SK: ☁️ GitHub → enviar). **Não mande o arquivo .env.**
2. GitHub → **Actions** → **"Montar o SK Jurídico"** → **Run workflow**.
3. Quando ficar verde ✔, em **Artifacts**:
   - **Juridico-abre-pelo-index** → o index.html que abre sozinho (celular, Netlify, PWA);
   - **Juridico-APK** → o app Android.
4. No app: **Configurações → Chaves IA** → cole a chave do Gemini (grátis em aistudio.google.com) ou OpenRouter/Groq → Salvar.

## 19/12-A — terminal do PC e Laboratório dentro
- **No programa do PC (.exe)**: o jurídico agora liga sozinho o **💻 terminal do computador** e a **⇅ ponte de arquivos** (no lugar do Termux). As ferramentas de dentro (Mini Jurídico, Caça-Bug, Meu Chat, Laboratório) enxergam o terminal sem configurar nada. Projetos ficam em `C:\Mini-SK`.
- **🔬 Laboratório SK** dentro de Ferramentas: Laboratório 2, Caça-Bug, Montador Universal, Monta Projeto, Backup do PC, Faxina, Raio-X… com o botão **📥 Mandar** para entregar o projeto à ferramenta.
- **🧪 Testar IA** e **🌱 Meu Caminho** também em Ferramentas.
- Arquivos novos: `electron/preload.cjs`, `electron/terminal.cjs`, `electron/ponte.cjs`; peça nova no package.json: `ws`.
- Para gerar: mande a pasta para o repositório e rode **Actions → Montar o SK Jurídico** (sai o .exe, o APK e o index).

## 20/12-A — voz Francisco dentro do programa do PC
- O programa do PC liga sozinho a **🗣 voz Francisco** grátis (a mesma do AI Studio) em `http://127.0.0.1:7790`. Os apps de dentro (Chat Leve, Um por Um, AI Studio, Meu Chat) usam ela em ⚙️ → Voz → 🗣 Francisco.
- Arquivo novo: `electron/voz.cjs`; peça nova no package.json: `msedge-tts`. Precisa de internet.
