# Política de Privacidade e Termos de Uso - OmniFlow Tab

**Última atualização:** Dezembro de 2026

**OmniFlow Tab** - Chrome Web Store *(link disponível após a publicação)*

*English version below.*

Este documento descreve como o **OmniFlow Tab** ("nós", "nosso" ou "a extensão") lida com os dados dos usuários e as condições de uso da extensão. O OmniFlow Tab segue o princípio do **uso mínimo de dados e processamento local**: não há servidores próprios, e a sincronização opcional acontece somente na conta Google do próprio usuário.

Ao instalar e usar o OmniFlow Tab, você concorda com as práticas e condições descritas aqui.

---

## PARTE 1: POLÍTICA DE PRIVACIDADE

### 1. Coleta e Uso de Informações

O OmniFlow Tab substitui a página de nova guia do navegador por uma tela minimalista com busca, despertadores, timer Pomodoro e lembretes diários.

* **Nenhum dado é enviado ao desenvolvedor:** nós não coletamos, não recebemos, não rastreamos e não armazenamos informações pessoais (nome, e-mail, endereço ou dados de conta) em servidores próprios. Não há análises de uso, anúncios nem rastreadores.
* **Nenhum dado de navegação é monitorado:** a extensão não lê seu histórico, cookies nem o conteúdo das páginas que você visita.
* **Busca:** o texto digitado na caixa de busca da nova guia vai diretamente para o **mecanismo de busca padrão configurado no seu navegador**, pela API nativa `chrome.search`. A extensão não registra nem armazena suas pesquisas.

### 2. Armazenamento Local

A extensão salva no seu dispositivo (`chrome.storage.local`) apenas o conteúdo que você cria e suas preferências:

1. **Despertadores:** horário, título, dias da semana, som escolhido e estado (ativo/inativo).
2. **Lembretes diários:** horário, título e marcação de "concluído hoje".
3. **Pomodoro:** tempos de foco e pausas, número de ciclos, som e estado atual do timer.
4. **Preferências:** módulos visíveis na nova guia e idioma (Português ou Inglês).

> 🔒 **Nota de Segurança:** esses dados ficam no seu dispositivo e são apagados quando você desinstala a extensão.

### 3. Sincronização Opcional com o Google Drive

Se, e somente se, você clicar em **Conectar ao Google Drive**:

* O login é feito pelo próprio navegador (`chrome.identity`, OAuth 2.0). A extensão **não vê nem armazena sua senha**, e o token de acesso é gerenciado pelo Chrome.
* A extensão solicita **apenas** o escopo `https://www.googleapis.com/auth/drive.appdata`, que dá acesso exclusivamente a uma **pasta oculta de dados do aplicativo** (`appDataFolder`) na sua própria conta. A extensão **não consegue ver, ler ou alterar nenhum outro arquivo** do seu Google Drive.
* Os dados listados na seção 2 são salvos em um único arquivo JSON nessa pasta, para servir de backup e sincronizar entre os seus navegadores.
* A comunicação acontece diretamente entre o seu navegador e a API do Google Drive. **Nenhum servidor do desenvolvedor participa** desse processo.
* O tratamento desses dados pelo Google segue a [Política de Privacidade do Google](https://policies.google.com/privacy).

**Como revogar:** use **Desconectar** no menu ⋯ da nova guia ou acesse https://myaccount.google.com/permissions. Para apagar a cópia no Drive, vá em Google Drive → Configurações → Gerenciar apps → OmniFlow Tab → *Excluir dados ocultos do app*.

### 4. Transferência e Compartilhamento de Dados com Terceiros

* **Venda de dados:** nós **nunca** vendemos, alugamos, trocamos ou transferimos dados de usuários a terceiros.
* **Finalidade:** os dados são usados exclusivamente para o funcionamento da extensão (exibir e disparar seus alarmes e lembretes e sincronizá-los na sua conta), nunca para publicidade, perfilamento ou avaliação de crédito.
* **Código remoto:** em conformidade com o Manifest V3, a extensão não carrega scripts nem bibliotecas hospedados remotamente. Todo o código está no pacote publicado.

### 5. Permissões do Manifesto e Suas Justificativas

* **`alarms`:** agenda o disparo exato de despertadores, lembretes, fases do Pomodoro e da função "adiar", mesmo com a nova guia fechada.
* **`storage`:** salva localmente os dados e as preferências descritos na seção 2.
* **`offscreen`:** cria um documento invisível usado apenas para **tocar o som** do alarme, já que o service worker da extensão não reproduz áudio.
* **`notifications`:** mostra uma notificação do sistema quando o alerta dispara em páginas onde não é possível exibir o aviso, como `chrome://` ou a Chrome Web Store.
* **`scripting`:** injeta, **somente no momento em que um alerta dispara**, um pequeno aviso isolado (Shadow DOM) no canto da aba ativa, com os botões Dispensar, Adiar e Próximo ciclo. O script não lê nem altera o conteúdo da página.
* **`identity`:** login opcional com Google para a sincronização descrita na seção 3.
* **`search`:** envia a pesquisa da nova guia ao mecanismo de busca padrão do navegador.
* **Permissões de host (`<all_urls>`):** necessárias para exibir o aviso de alarme na aba que estiver aberta, em qualquer site. Como os alarmes disparam sem uma ação do usuário, a permissão temporária `activeTab` não pode ser usada.
* **Permissão de host (`https://www.googleapis.com/*`):** comunicação com a API do Google Drive para a sincronização opcional.

### 6. Alterações nesta Política

Podemos atualizar este documento para refletir melhorias na extensão ou mudanças nas diretrizes das lojas de navegadores. As atualizações serão publicadas nesta página com a data de revisão atualizada.

---

## PARTE 2: TERMOS DE USO E ISENÇÃO DE RESPONSABILIDADE

### 1. Natureza do Software ("Como Está")

O OmniFlow Tab é um projeto pessoal, desenvolvido e mantido de forma independente. O software é fornecido gratuitamente **"como está"**, sem garantias de qualquer tipo, expressas ou implícitas, incluindo funcionamento contínuo, adequação a um propósito específico ou correção imediata de falhas.

### 2. Confiabilidade dos Alertas

Os alertas dependem do navegador estar aberto e do computador estar ligado e fora do modo de suspensão. Disparos podem atrasar ou não acontecer por causa de configurações do sistema, economia de energia, som desativado ou restrições do navegador.

> ⚠️ **Não use o OmniFlow Tab como único meio de alerta para compromissos críticos**, como horários de medicação, questões de saúde ou segurança, ou obrigações legais e financeiras.

### 3. Limitação de Responsabilidade

Na máxima extensão permitida pela lei aplicável, o desenvolvedor não se responsabiliza por danos diretos ou indiretos decorrentes do uso ou da impossibilidade de uso da extensão, incluindo alertas perdidos, atrasados ou perda de dados. A cópia no Google Drive é um recurso de conveniência e não substitui seus próprios backups.

### 4. Suporte e Atualizações

O desenvolvedor **não tem obrigação** de oferecer suporte técnico dedicado ou correções em prazos determinados. Mudanças em APIs do navegador ou do Google podem exigir ajustes, que serão feitos conforme a disponibilidade do desenvolvedor.

### 5. Serviços de Terceiros

O uso do Google Drive e do mecanismo de busca padrão do seu navegador está sujeito aos termos e às políticas dos respectivos provedores.

---

## Contato

Para dúvidas sobre este documento ou o funcionamento da extensão, abra uma *Issue* neste repositório do GitHub ou use o canal de suporte oficial da Chrome Web Store.

---
---

# Privacy Policy and Terms of Use - OmniFlow Tab

**Last Updated:** December 2026

This document describes how **OmniFlow Tab** ("we", "our" or "the extension") handles user data and the conditions of use. OmniFlow Tab follows a **minimal-data, local-processing** principle: there are no developer servers, and the optional sync happens only in the user's own Google account.

By installing and using OmniFlow Tab, you agree to the practices and conditions described here.

---

## PART 1: PRIVACY POLICY

### 1. Collection of Information

OmniFlow Tab replaces the browser's new tab page with a minimal screen featuring search, alarms, a Pomodoro timer and daily reminders.

* **No data is sent to the developer:** we do not collect, receive, track or store personal information (name, email, address or account data) on any server of our own. There are no analytics, ads or trackers.
* **No browsing data is monitored:** the extension does not read your history, cookies or the content of the pages you visit.
* **Search:** text typed into the new tab search box goes directly to the **default search engine configured in your browser**, through the native `chrome.search` API. Searches are not logged or stored.

### 2. Local Storage

The extension stores on your device (`chrome.storage.local`) only the content you create and your preferences:

1. **Alarms:** time, title, weekdays, selected sound and on/off state.
2. **Daily reminders:** time, title and "done today" status.
3. **Pomodoro:** focus and break durations, number of cycles, sound and current timer state.
4. **Preferences:** visible widgets and language (Portuguese or English).

> 🔒 **Security Note:** this data stays on your device and is deleted when you uninstall the extension.

### 3. Optional Google Drive Sync

Only if you click **Connect Google Drive**:

* Sign-in is handled by the browser itself (`chrome.identity`, OAuth 2.0). The extension **never sees or stores your password**, and the access token is managed by Chrome.
* The extension requests **only** the `https://www.googleapis.com/auth/drive.appdata` scope, which grants access exclusively to a **hidden application data folder** (`appDataFolder`) in your own account. The extension **cannot see, read or modify any other file** in your Google Drive.
* The data listed in section 2 is saved as a single JSON file in that folder, as a backup and to sync across your browsers.
* Communication happens directly between your browser and the Google Drive API. **No developer server is involved.**
* Google's handling of this data is governed by the [Google Privacy Policy](https://policies.google.com/privacy).

**How to revoke:** use **Disconnect** in the ⋯ menu on the new tab, or visit https://myaccount.google.com/permissions. To delete the Drive copy, go to Google Drive → Settings → Manage apps → OmniFlow Tab → *Delete hidden app data*.

### 4. Third-Party Data Sharing

* **Sale of data:** we **never** sell, rent, trade or transfer user data to third parties.
* **Purpose:** data is used solely to operate the extension (showing and firing your alarms and reminders and syncing them to your account), never for advertising, profiling or creditworthiness.
* **Remote code:** in compliance with Manifest V3, the extension does not load remotely hosted scripts or libraries. All code ships in the published package.

### 5. Manifest Permissions and Justification

* **`alarms`:** schedules alarms, reminders, Pomodoro phases and snoozes to fire on time, even with the new tab closed.
* **`storage`:** saves the data and preferences described in section 2 locally.
* **`offscreen`:** creates an invisible document used only to **play the alarm sound**, since the extension's service worker cannot play audio.
* **`notifications`:** shows a system notification when an alert fires on pages where the in-page alert cannot be displayed (such as `chrome://` pages or the Chrome Web Store).
* **`scripting`:** injects, **only when an alert fires**, a small isolated popup (Shadow DOM) in the corner of the active tab with Dismiss, Snooze and Next cycle buttons. It does not read or modify page content.
* **`identity`:** optional Google sign-in for the sync described in section 3.
* **`search`:** sends new tab searches to the browser's default search engine.
* **Host permission (`<all_urls>`):** required to show the alert on whichever site is open when it fires. Because alarms fire without a user action, the temporary `activeTab` permission cannot be used.
* **Host permission (`https://www.googleapis.com/*`):** communication with the Google Drive API for the optional sync.

### 6. Changes to This Policy

We may update this document to reflect improvements to the extension or changes in browser store guidelines. Updates will be posted on this page with a revised date.

---

## PART 2: TERMS OF USE & DISCLAIMER

### 1. Nature of the Software ("As Is")

OmniFlow Tab is a personal project, independently developed and maintained. The software is provided free of charge **"as is"**, without warranty of any kind, express or implied, including continuous operation, fitness for a particular purpose or immediate bug fixes.

### 2. Alert Reliability

Alerts require the browser to be open and the computer to be on and awake. Alerts may be delayed or missed because of system settings, power saving, muted audio or browser restrictions.

> ⚠️ **Do not rely on OmniFlow Tab as your only alert for critical events**, such as medication schedules, health or safety matters, or legal and financial deadlines.

### 3. Limitation of Liability

To the maximum extent permitted by applicable law, the developer is not liable for any direct or indirect damages arising from the use of, or inability to use, the extension, including missed or delayed alerts or data loss. The Google Drive copy is a convenience feature and does not replace your own backups.

### 4. Support and Updates

The developer is **under no obligation** to provide dedicated technical support or fixes within any timeframe. Changes to browser or Google APIs may require adjustments, which will be made at the developer's own pace and availability.

### 5. Third-Party Services

Use of Google Drive and your browser's default search engine is subject to the terms and policies of those providers.

---

## Contact

For questions about this document or the extension's behavior, open an *Issue* in this GitHub repository or use the official Chrome Web Store support channel.
