# Política de Privacidade e Termos de Uso - OmniChat for WhatsApp

**Última atualização:** 14 de dezembro de 2026

**OmniChat for WhatsApp** - Chrome Web Store *(link disponível após a publicação)*

*English version below.*

Este documento descreve como o **OmniChat for WhatsApp** ("nós", "nosso" ou "a extensão") lida com os dados dos usuários e as condições de uso da extensão. O OmniChat segue o princípio do **uso mínimo de dados e processamento local**: não há servidores próprios, e todo o funcionamento acontece dentro do navegador do usuário.

Ao instalar e usar o OmniChat for WhatsApp, você concorda com as práticas e condições descritas aqui.

> O OmniChat for WhatsApp é um projeto independente. Não é afiliado, endossado nem patrocinado pela WhatsApp LLC ou pela Meta Platforms, Inc. "WhatsApp" é uma marca registrada da WhatsApp LLC.

---

## PARTE 1: POLÍTICA DE PRIVACIDADE

### 1. Coleta e Uso de Informações

O OmniChat permite usar várias contas do WhatsApp Web ao mesmo tempo no mesmo perfil do navegador, dando a cada conta um armazenamento isolado dentro de `web.whatsapp.com`, e gerenciar essas contas a partir de uma página própria (o Hub).

* **Nenhum dado é enviado ao desenvolvedor:** nós não coletamos, não recebemos, não rastreamos e não armazenamos informações pessoais em servidores próprios. A extensão não faz nenhuma requisição de rede por conta própria. Não há análises de uso, anúncios nem rastreadores.
* **Suas mensagens não são lidas:** a extensão não lê, não copia e não armazena o conteúdo das suas conversas, contatos, mídias ou números de telefone do WhatsApp. Nas abas do WhatsApp Web, ela lê apenas:
  * o **número de mensagens não lidas** presente no título da página;
  * a **presença de elementos da tela** que indicam se a conta está carregando, exibindo o QR Code ou conectada;
  * o **ícone (favicon)** da página, para desenhar por cima dele a cor da conta e o contador.
* **Notificações:** quando o WhatsApp Web exibe uma notificação na área de trabalho, a extensão apenas acrescenta o nome da conta ao título (ex.: `[Suporte] Maria: Bom dia!`) e, ao clicar, foca a aba correspondente. O conteúdo da notificação não é armazenado nem transmitido.
* **Nenhum dado de navegação é monitorado:** a extensão só atua em `https://web.whatsapp.com/*` e não lê seu histórico nem outras páginas.

### 2. Armazenamento Local

A extensão salva no seu dispositivo apenas o necessário para funcionar:

1. **Lista de contas** (`chrome.storage.local`): para cada conta, um identificador aleatório (UUID), o nome, a cor, o emoji e as notas que **você** digitou, a ordem na lista e o último estado conhecido (conectada ou aguardando QR Code).
2. **Preferências** (`chrome.storage.local`): tema, idioma, limite de inatividade para hibernação e as opções de bloquear cookies e de avisar quando uma conta for desconectada.
3. **Estado da sessão do navegador** (`chrome.storage.session`, apagado quando o navegador é fechado): qual aba pertence a qual conta, o número de não lidas, o estado e o horário da última atividade de cada conta. Uma cópia do vínculo entre abas e contas também fica em `chrome.storage.local`, usada para recuperação após reiniciar o navegador.
4. **Sessões do WhatsApp:** os dados de login e o cache de cada conta são gravados **pelo próprio WhatsApp Web** no armazenamento do site `web.whatsapp.com` (IndexedDB, localStorage, sessionStorage, caches), como acontece normalmente. A extensão apenas renomeia esses itens com o prefixo `omnichat_<identificador-da-conta>_`, para separar as contas. A extensão não lê o conteúdo desses dados.

> 🔒 **Nota de Segurança:** todos esses dados ficam no seu dispositivo. Nada é sincronizado ou enviado a servidores do desenvolvedor.

### 3. Comunicação com o WhatsApp

As abas gerenciadas pelo OmniChat são o próprio WhatsApp Web, que continua se comunicando diretamente com os servidores do WhatsApp, exatamente como sem a extensão. O tratamento dessas informações pelo WhatsApp segue a [Política de Privacidade do WhatsApp](https://www.whatsapp.com/legal/privacy-policy). O OmniChat não intercepta, não altera e não registra esse tráfego.

### 4. Transferência e Compartilhamento de Dados com Terceiros

* **Venda de dados:** nós **nunca** vendemos, alugamos, trocamos ou transferimos dados de usuários a terceiros.
* **Finalidade:** os dados são usados exclusivamente para o funcionamento da extensão (separar as contas, exibir contadores e estados, organizar as abas), nunca para publicidade, perfilamento, avaliação de crédito ou treinamento de modelos de inteligência artificial.
* **Sem acesso humano:** ninguém, incluindo o desenvolvedor, tem acesso aos seus dados, pois eles nunca saem do seu navegador.
* **Exportação:** a função **Exportar JSON** gera um arquivo apenas com nomes, cores, emojis, notas e ordem das contas, salvo onde você escolher. Sessões e chaves de criptografia **nunca** são exportadas.
* **Código remoto:** em conformidade com o Manifest V3, a extensão não carrega scripts nem bibliotecas hospedados remotamente. Todo o código está no pacote publicado.

### 4.1. Retenção e Exclusão de Dados

* **Excluir uma conta no Hub** apaga a conta da lista e **todos** os dados de sessão dela no site `web.whatsapp.com` (bancos, chaves e caches com o prefixo da conta).
* **Hibernar** uma conta apenas fecha a aba. A sessão continua salva no seu dispositivo.
* **Desinstalar a extensão** apaga a lista de contas e as preferências. Porém, as sessões do WhatsApp pertencem ao site `web.whatsapp.com` e **continuam no navegador** após a desinstalação. Para apagá-las, exclua as contas no Hub antes de desinstalar, ou limpe os dados do site em `chrome://settings/content/all` → `web.whatsapp.com` → **Excluir dados**.
* Para desconectar uma conta também do seu celular, use **Aparelhos conectados** no aplicativo do WhatsApp.

### 5. Permissões do Manifesto e Suas Justificativas

* **`storage`:** salva localmente a lista de contas, as preferências e o estado da sessão descritos na seção 2.
* **`tabs`:** abre, foca, fecha (hiberna) e organiza a aba de cada conta, e localiza a aba do Hub para não abrir duplicatas.
* **`scripting`:** após reiniciar o navegador ou atualizar a extensão, identifica a qual conta pertence cada aba do WhatsApp já aberta (lendo apenas o identificador da conta guardado pela própria extensão), reconecta o observador da aba e, na tela de **Diagnóstico**, lista os nomes dos bancos de dados do site para conferir o isolamento. Não lê o conteúdo desses bancos.
* **`notifications`:** avisa quando uma conta foi desconectada e precisa de um novo QR Code (pode ser desativado em Ajustes).
* **`declarativeNetRequest`:** opção **desativada por padrão**. Quando ativada, remove os cookies HTTP das requisições feitas pelas abas das contas a `web.whatsapp.com`, para isolamento extra. A extensão não lê os cookies.
* **Permissão de host (`https://web.whatsapp.com/*`):** necessária para isolar o armazenamento de cada conta antes de o WhatsApp Web carregar, exibir o nome e o contador no título e no ícone da aba e identificar as notificações com o nome da conta.

### 6. Alterações nesta Política

Podemos atualizar este documento para refletir melhorias na extensão ou mudanças nas diretrizes das lojas de navegadores. As atualizações serão publicadas nesta página com a data de revisão atualizada.

---

## PARTE 2: TERMOS DE USO E ISENÇÃO DE RESPONSABILIDADE

### 1. Natureza do Software ("Como Está")

O OmniChat for WhatsApp é um projeto pessoal, desenvolvido e mantido de forma independente. O software é fornecido gratuitamente **"como está"**, sem garantias de qualquer tipo, expressas ou implícitas, incluindo funcionamento contínuo, adequação a um propósito específico ou correção imediata de falhas.

### 2. Uso do WhatsApp

O OmniChat não substitui nem modifica o serviço do WhatsApp: cada aba é o WhatsApp Web oficial. Você continua sujeito aos [Termos de Serviço do WhatsApp](https://www.whatsapp.com/legal/terms-of-service) e é responsável por usar apenas contas que você tem o direito de usar.

### 3. Dependência do WhatsApp Web

O isolamento das contas depende de como o WhatsApp Web funciona hoje. Mudanças feitas pelo WhatsApp podem afetar temporariamente o isolamento, os contadores ou a restauração das sessões, até que a extensão seja atualizada. Enquanto o OmniChat estiver ativo, o WhatsApp Web funciona sem o seu *service worker*, então contas hibernadas (com a aba fechada) não recebem notificações até serem abertas.

> ⚠️ **O OmniChat não faz backup das suas conversas.** Para guardar mensagens e mídias, use os recursos de backup do próprio aplicativo do WhatsApp.

### 4. Limitação de Responsabilidade

Na máxima extensão permitida pela lei aplicável, o desenvolvedor não se responsabiliza por danos diretos ou indiretos decorrentes do uso ou da impossibilidade de uso da extensão, incluindo desconexão de contas, notificações perdidas, perda de dados ou qualquer medida tomada pelo WhatsApp em relação às suas contas.

### 5. Suporte e Atualizações

O desenvolvedor **não tem obrigação** de oferecer suporte técnico dedicado ou correções em prazos determinados. Mudanças no navegador ou no WhatsApp Web podem exigir ajustes, que serão feitos conforme a disponibilidade do desenvolvedor.

---

## Contato

Para dúvidas sobre este documento ou o funcionamento da extensão, abra uma *Issue* neste repositório do GitHub ou use o canal de suporte oficial da Chrome Web Store.

---
---

# Privacy Policy and Terms of Use - OmniChat for WhatsApp

**Last Updated:** December 14, 2026

This document describes how **OmniChat for WhatsApp** ("we", "our" or "the extension") handles user data and the conditions of use. OmniChat follows a **minimal-data, local-processing** principle: there are no developer servers, and everything runs inside the user's browser.

By installing and using OmniChat for WhatsApp, you agree to the practices and conditions described here.

> OmniChat for WhatsApp is an independent project. It is not affiliated with, endorsed by or sponsored by WhatsApp LLC or Meta Platforms, Inc. "WhatsApp" is a trademark of WhatsApp LLC.

---

## PART 1: PRIVACY POLICY

### 1. Collection of Information

OmniChat lets you use several WhatsApp Web accounts at the same time in one browser profile, by giving each account its own isolated storage inside `web.whatsapp.com`, and manage those accounts from its own page (the Hub).

* **No data is sent to the developer:** we do not collect, receive, track or store personal information on any server of our own. The extension makes no network requests of its own. There are no analytics, ads or trackers.
* **Your messages are not read:** the extension does not read, copy or store the content of your WhatsApp chats, contacts, media or phone numbers. In WhatsApp Web tabs it only reads:
  * the **unread message count** shown in the page title;
  * the **presence of screen elements** that tell whether the account is loading, showing the QR code or connected;
  * the page **icon (favicon)**, to draw the account colour and counter on top of it.
* **Notifications:** when WhatsApp Web shows a desktop notification, the extension only adds the account name to its title (e.g. `[Support] Maria: Good morning!`) and, when clicked, focuses the matching tab. The notification content is not stored or transmitted.
* **No browsing data is monitored:** the extension only runs on `https://web.whatsapp.com/*` and does not read your history or any other page.

### 2. Local Storage

The extension stores on your device only what it needs to work:

1. **Account list** (`chrome.storage.local`): for each account, a random identifier (UUID), the name, colour, emoji and notes that **you** typed, its position in the list and its last known state (connected or waiting for the QR code).
2. **Preferences** (`chrome.storage.local`): theme, language, inactivity limit for hibernation, and the options to block cookies and to be notified when an account is disconnected.
3. **Browser session state** (`chrome.storage.session`, cleared when the browser closes): which tab belongs to which account, the unread count, state and last activity time of each account. A copy of the tab-to-account mapping is also kept in `chrome.storage.local` to recover after a browser restart.
4. **WhatsApp sessions:** each account's login data and cache are written **by WhatsApp Web itself** to the storage of the `web.whatsapp.com` site (IndexedDB, localStorage, sessionStorage, caches), as usual. The extension only renames those items with the `omnichat_<account-id>_` prefix to keep accounts apart. The extension does not read the content of this data.

> 🔒 **Security Note:** all of this data stays on your device. Nothing is synced or sent to any developer server.

### 3. Communication with WhatsApp

The tabs managed by OmniChat are WhatsApp Web itself, which keeps communicating directly with WhatsApp's servers exactly as it does without the extension. WhatsApp's handling of that information is governed by the [WhatsApp Privacy Policy](https://www.whatsapp.com/legal/privacy-policy). OmniChat does not intercept, modify or log that traffic.

### 4. Third-Party Data Sharing

* **Sale of data:** we **never** sell, rent, trade or transfer user data to third parties.
* **Purpose:** data is used solely to operate the extension (keeping accounts apart, showing counters and states, organising tabs), never for advertising, profiling, creditworthiness or to train artificial intelligence models.
* **No human access:** nobody, including the developer, has access to your data, because it never leaves your browser.
* **Export:** the **Export JSON** feature creates a file containing only the names, colours, emojis, notes and order of your accounts, saved wherever you choose. Sessions and encryption keys are **never** exported.
* **Remote code:** in compliance with Manifest V3, the extension does not load remotely hosted scripts or libraries. All code ships in the published package.

### 4.1. Retention and Deletion

* **Deleting an account in the Hub** removes it from the list and erases **all** of its session data from the `web.whatsapp.com` site (databases, keys and caches carrying the account prefix).
* **Hibernating** an account only closes its tab. The session stays saved on your device.
* **Uninstalling the extension** deletes the account list and preferences. However, WhatsApp sessions belong to the `web.whatsapp.com` site and **remain in the browser** after uninstalling. To erase them, delete the accounts in the Hub before uninstalling, or clear the site data at `chrome://settings/content/all` → `web.whatsapp.com` → **Delete data**.
* To also disconnect an account from your phone, use **Linked devices** in the WhatsApp app.

### 5. Manifest Permissions and Justification

* **`storage`:** saves the account list, preferences and session state described in section 2 locally.
* **`tabs`:** opens, focuses, closes (hibernates) and arranges each account's tab, and finds the Hub tab to avoid duplicates.
* **`scripting`:** after a browser restart or an extension update, identifies which account each already-open WhatsApp tab belongs to (reading only the account identifier stored by the extension itself), reconnects the tab observer and, on the **Diagnostics** screen, lists the site's database names to check isolation. It does not read the content of those databases.
* **`notifications`:** tells you when an account was disconnected and needs a new QR code (can be turned off in Settings).
* **`declarativeNetRequest`:** an option that is **off by default**. When on, it removes HTTP cookies from requests made by account tabs to `web.whatsapp.com`, for extra isolation. The extension does not read the cookies.
* **Host permission (`https://web.whatsapp.com/*`):** required to isolate each account's storage before WhatsApp Web loads, show the account name and counter in the tab title and icon, and label desktop notifications with the account name.

### 6. Changes to This Policy

We may update this document to reflect improvements to the extension or changes in browser store guidelines. Updates will be posted on this page with a revised date.

---

## PART 2: TERMS OF USE & DISCLAIMER

### 1. Nature of the Software ("As Is")

OmniChat for WhatsApp is a personal project, independently developed and maintained. The software is provided free of charge **"as is"**, without warranty of any kind, express or implied, including continuous operation, fitness for a particular purpose or immediate bug fixes.

### 2. Use of WhatsApp

OmniChat does not replace or modify the WhatsApp service: each tab is the official WhatsApp Web. You remain subject to the [WhatsApp Terms of Service](https://www.whatsapp.com/legal/terms-of-service) and are responsible for using only accounts you are entitled to use.

### 3. Dependency on WhatsApp Web

Account isolation depends on how WhatsApp Web works today. Changes made by WhatsApp may temporarily affect isolation, counters or session restore until the extension is updated. While OmniChat is active, WhatsApp Web runs without its service worker, so hibernated accounts (with their tab closed) do not receive notifications until opened.

> ⚠️ **OmniChat does not back up your chats.** To keep messages and media, use the backup features of the WhatsApp app itself.

### 4. Limitation of Liability

To the maximum extent permitted by applicable law, the developer is not liable for any direct or indirect damages arising from the use of, or inability to use, the extension, including disconnected accounts, missed notifications, data loss, or any action taken by WhatsApp regarding your accounts.

### 5. Support and Updates

The developer is **under no obligation** to provide dedicated technical support or fixes within any timeframe. Changes to the browser or to WhatsApp Web may require adjustments, which will be made at the developer's own pace and availability.

---

## Contact

For questions about this document or the extension's behavior, open an *Issue* in this GitHub repository or use the official Chrome Web Store support channel.
