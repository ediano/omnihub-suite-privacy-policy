---
title: OmniHub Suite Privacy Policy
---

# OmniHub Suite — Privacy Policy

**Last updated:** December 7, 2026 · [Versão em português](#pt)

This is the single privacy policy for the three OmniHub Suite browser extensions:

| Extension | What it does | Accesses Google user data? |
| --- | --- | --- |
| [OmniFlow Tab](https://chromewebstore.google.com/detail/plmemgpibdipcdehmhogklcbcodiabcl) | New tab with alarms, Pomodoro, reminders and calendar | **Yes, only if you connect** Google Drive or Google Calendar |
| [Code Syntax Hub](https://chromewebstore.google.com/detail/neojcaeeoommblkjjdcalokledibfimn) | Formats and highlights JSON, JavaScript and CSS | No |
| [OmniCanvas Privacy](https://chromewebstore.google.com/detail/cofipknbkehhaildehfcljkedlbpcccp) | Blurs content on web pages for visual privacy | No |

## 1. Common practices

* The developer runs no servers and does not receive, sell, rent or share your data.
* No analytics, ads or trackers, and no remotely hosted code.
* Uninstalling an extension deletes the data it stored in your browser.

## 2. Google user data (OmniFlow Tab only)

Access is optional and only happens after you connect Google Drive or Google Calendar.

### Data accessed
* **Google Calendar** (`calendar.events`), primary calendar only: event ID, title, description, location, dates and times, recurrence, reminders, guest email addresses, event link and Google Meet link.
* **Google Drive** (`drive.appdata`): only the `omniflow-state.json` file, created by the extension in its hidden application data folder.

### How the data is used
* **Calendar:** to show your events on the new tab (next 14 days and any period you open in the calendar view), fire alerts, and create, edit or delete events when you ask.
* **Drive:** to back up and sync your alarms, reminders, Pomodoro settings and preferences across your browsers.
* The data is not used for advertising, profiling, creditworthiness, or to train AI or machine learning models.

### Data sharing, transfer and disclosure
* The developer does not receive, sell or share Google user data. There are no developer servers or third-party services: the extension talks directly to Google APIs.
* If you add guests to an event, Google emails them an invitation with the event details.

### Data protection
* All communication with Google uses HTTPS (TLS).
* The OAuth token is managed by Chrome (`chrome.identity`); the extension does not store it and never sees your password.
* The cache is kept in the extension's storage in your Chrome profile, isolated from websites. The extension adds no encryption of its own to this cache, so protect access to your computer.
* The alert shown over a web page uses a closed Shadow DOM.
* Only the scopes needed for the features are requested.

### Retention and deletion
* **Calendar:** the cache stays in the browser while Calendar is connected and is erased when you click **Disconnect** or uninstall. The text of an active alert is kept only in session storage, cleared when Chrome closes.
* **Drive:** the file stays in your account until you delete it in Google Drive → Settings → Manage apps → OmniFlow Tab → *Delete hidden app data*.
* **Revocation:** at any time at https://myaccount.google.com/permissions.
* The developer keeps no copy of any data.

### Limited Use
OmniFlow Tab's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 3. Other data, by extension

### OmniFlow Tab
* **Stored locally:** alarms, reminders and their notes, Pomodoro settings and preferences. If you connect Google Drive, a copy goes to your own Drive app data folder.
* **Bookmarks and favicons:** optionally shown on the new tab, read locally and never sent or synced.
* **Search:** text goes to your browser's default search engine.
* **Access to all sites:** only to show an alert on the active tab when it fires. Page content is not read.

### Code Syntax Hub
* Formatting happens locally in your browser. File contents and API responses are never transferred.
* **Stored locally:** theme, font size, monitoring options and the list of ignored sites.
* **Host access:** to detect JSON, JavaScript and CSS files, which can be served from any address.

### OmniCanvas Privacy
* Blur effects are applied locally. Messages, prompts, contacts and credentials are not collected.
* **Stored locally:** the selected privacy mode and PIN configuration.
* **Host access:** to apply the blur on supported platforms.
* Optional donation links open Buy Me a Coffee or Livepix, which process payments under their own policies.

## 4. Changes and contact

Changes are published on this page with a new date. Questions: [open an issue](https://github.com/ediano/omnihub-suite-privacy-policy/issues) or use the Chrome Web Store support channel.

---

<a id="pt"></a>

# OmniHub Suite — Política de Privacidade

Política única das três extensões: **OmniFlow Tab**, **Code Syntax Hub** e **OmniCanvas Privacy**. Somente o OmniFlow Tab acessa dados de usuário do Google, e apenas se você conectar o Google Drive ou o Google Agenda.

## 1. Práticas comuns

* O desenvolvedor não opera servidores e não recebe, vende, aluga nem compartilha seus dados.
* Não há análises de uso, anúncios, rastreadores nem código hospedado remotamente.
* Desinstalar uma extensão apaga os dados que ela salvou no navegador.

## 2. Dados de usuário do Google (somente OmniFlow Tab)

O acesso é opcional e só acontece depois que você conecta o Google Drive ou o Google Agenda.

### Quais dados são acessados
* **Google Agenda** (`calendar.events`), somente a agenda principal: identificador do evento, título, descrição, local, datas e horários, recorrência, lembretes, e-mails dos convidados, link do evento e link do Google Meet.
* **Google Drive** (`drive.appdata`): somente o arquivo `omniflow-state.json`, criado pela própria extensão na pasta oculta do aplicativo.

### Como os dados são usados
* **Agenda:** exibir seus eventos na nova guia (próximos 14 dias e os períodos que você abrir na visão de calendário), disparar alertas e criar, editar ou excluir eventos quando você pede.
* **Drive:** fazer backup e sincronizar seus despertadores, lembretes, Pomodoro e preferências entre os seus navegadores.
* Os dados não são usados para publicidade, perfilamento, análise de crédito nem para treinar modelos de IA ou aprendizado de máquina.

### Com quem os dados são compartilhados, transferidos ou divulgados
* O desenvolvedor não recebe, não vende e não compartilha dados de usuário do Google. Não há servidores próprios nem serviços de terceiros: a extensão se comunica diretamente com as APIs do Google.
* Se você adicionar convidados a um evento, o Google envia o convite com os detalhes do evento a essas pessoas.

### Como os dados são protegidos
* Toda comunicação com o Google usa HTTPS (TLS).
* O token OAuth é gerenciado pelo Chrome (`chrome.identity`); a extensão não o grava nem vê sua senha.
* O cache fica no armazenamento da extensão no seu perfil do Chrome, isolado dos sites. A extensão não aplica criptografia própria a esse cache; proteja o acesso ao seu computador.
* O aviso exibido sobre uma página usa um Shadow DOM fechado.
* Somente os escopos necessários são solicitados.

### Retenção e exclusão
* **Agenda:** o cache fica no navegador enquanto a agenda estiver conectada e é apagado ao clicar em **Desconectar** ou ao desinstalar. O texto de um alerta em andamento fica apenas no armazenamento de sessão, apagado ao fechar o Chrome.
* **Drive:** o arquivo permanece na sua conta até você apagá-lo em Google Drive → Configurações → Gerenciar apps → OmniFlow Tab → *Excluir dados ocultos do app*.
* **Revogação:** a qualquer momento em https://myaccount.google.com/permissions.
* O desenvolvedor não guarda cópia de nenhum dado.

### Uso Limitado
O uso e a transferência, para qualquer outro aplicativo, de informações recebidas das APIs do Google pelo OmniFlow Tab seguem a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de Uso Limitado.

## 3. Outros dados, por extensão

### OmniFlow Tab
* **Salvos localmente:** despertadores, lembretes e notas, Pomodoro e preferências. Se você conectar o Google Drive, uma cópia vai para a pasta de dados do app no seu próprio Drive.
* **Favoritos e ícones:** exibidos opcionalmente na nova guia, lidos localmente e nunca enviados nem sincronizados.
* **Busca:** o texto vai para o mecanismo de busca padrão do navegador.
* **Acesso a todos os sites:** apenas para mostrar o alerta na aba ativa. O conteúdo das páginas não é lido.

### Code Syntax Hub
* A formatação acontece localmente. O conteúdo de arquivos e respostas de API nunca é transferido.
* **Salvos localmente:** tema, tamanho da fonte, opções de monitoramento e lista de sites ignorados.
* **Acesso a sites:** para detectar arquivos JSON, JavaScript e CSS, que podem vir de qualquer endereço.

### OmniCanvas Privacy
* O desfoque é aplicado localmente. Mensagens, prompts, contatos e credenciais não são coletados.
* **Salvos localmente:** o modo de privacidade e a configuração de PIN.
* **Acesso a sites:** para aplicar o desfoque nas plataformas suportadas.
* Links opcionais de doação abrem o Buy Me a Coffee ou o Livepix, que processam pagamentos sob suas próprias políticas.

## 4. Alterações e contato

Mudanças são publicadas nesta página com nova data. Dúvidas: [abra uma issue](https://github.com/ediano/omnihub-suite-privacy-policy/issues) ou use o suporte da Chrome Web Store.
