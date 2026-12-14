# Política de Privacidade / Privacy Policy — Timer (`br.com.devura.timer`)

- **Aplicativo / Application:** Timer (`br.com.devura.timer`)
- **Desenvolvedor / Developer:** Devura
- **Contato / Contact:** [contact.devura@gmail.com](mailto:contact.devura@gmail.com)
- **Última atualização / Last updated:** 2026-12-13

---

## Português (Brasil)

Esta Política de Privacidade descreve como o desenvolvedor **Devura** trata informações no aplicativo **Timer** (`br.com.devura.timer`). O aplicativo foi projetado para funcionar **100% offline** e com privacidade total.

### 1. Coleta e compartilhamento de dados
- Nós **não coletamos, armazenamos em servidores externos, compartilhamos, alugamos ou vendemos** quaisquer dados pessoais, identificadores de dispositivo, localização, contatos ou métricas de uso.
- O aplicativo **não exibe anúncios** e **não utiliza SDKs de terceiros, analytics ou rastreamento**.

### 2. Acesso à Internet
- O aplicativo **não solicita a permissão `android.permission.INTERNET`**, tornando tecnicamente impossível qualquer transmissão de dados pela rede.

### 3. Armazenamento local e backup do sistema
- Suas preferências, alarmes, timers, predefinições e estado do cronômetro são salvos exclusivamente no armazenamento interno privado do seu dispositivo (via Android DataStore).
- Caso você utilize o recurso de **Backup do Google / Android** ativado nas configurações do seu aparelho (`allowBackup="true"`), o próprio sistema operacional Android pode realizar backup criptografado desses arquivos de preferências locais na sua conta Google pessoal. **Devura não tem qualquer acesso** a esses backups.

### 4. Arquivos de áudio personalizados
- Se você optar por escolher um áudio do aparelho como toque de alarme ou timer, o aplicativo utiliza apenas o seletor oficial de documentos do sistema Android (`ACTION_OPEN_DOCUMENT`) para reproduzir o arquivo selecionado localmente, sem copiar, indexar ou enviar seu conteúdo para fora do dispositivo.

### 5. Retenção e exclusão de dados
- Todos os dados permanecem somente no seu aparelho enquanto o aplicativo estiver instalado. Você pode apagar todos os dados a qualquer momento limpando os dados do aplicativo nas configurações do Android ou desinstalando o **Timer**.

### 6. Permissões utilizadas e finalidades
- **Alarmes exatos (`USE_EXACT_ALARM` e `SCHEDULE_EXACT_ALARM` no Android 12):** disparar alarmes e timers no horário exato configurado.
- **Notificações (`POST_NOTIFICATIONS`):** exibir notificações permanentes com controles de cronômetro, múltiplos timers e lembrete 1 hora antes dos alarmes.
- **Sobrepor a outros apps (`SYSTEM_ALERT_WINDOW`, opcional):** exibir a mini barra flutuante próxima ao notch ao minimizar o aplicativo, somente quando ativada manualmente pelo usuário nas Configurações.
- **Tela cheia (`USE_FULL_SCREEN_INTENT`):** exibir a tela de alarme ou timer finalizado quando o dispositivo estiver bloqueado.
- **Serviço em primeiro plano (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** manter cronômetro/timers ativos em tempo real e reproduzir o toque do alarme/timer enquanto estiver tocando.
- **Inicialização e energia (`RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `WAKE_LOCK`):** reagendar alarmes e timers após reiniciar o aparelho, vibrar nos alertas e despertar o dispositivo no disparo do alarme.

### 7. Privacidade de crianças
- O aplicativo não coleta dados pessoais de nenhum usuário, incluindo crianças menores de 13 anos.

### 8. Alterações nesta Política de Privacidade
- Eventuais atualizações nesta política serão publicadas nesta mesma página, com a data de revisão atualizada no topo do documento.

### 9. Contato
- Em caso de dúvidas sobre esta Política de Privacidade, entre em contato com **Devura** pelo e-mail: **contact.devura@gmail.com**.

---

## English

This Privacy Policy explains how developer **Devura** handles information in the **Timer** app (`br.com.devura.timer`). The app is engineered to work **100% offline** with privacy by design.

### 1. Data collection and sharing
- We **do not collect, transmit, store on external servers, share, or sell** any personal data, device identifiers, location data, contacts, or usage analytics.
- The app **contains no ads** and **includes no third-party analytics, telemetry, or tracking SDKs**.

### 2. Network access
- The app **does not request `android.permission.INTERNET`**, making any external network transmission technically impossible.

### 3. Local storage and Android Auto Backup
- Your settings, alarms, timers, presets, and active stopwatch state are stored exclusively in your device's private internal storage (via Android DataStore).
- If you have **Android / Google Backup** enabled in your device settings (`allowBackup="true"`), the Android operating system itself may back up those local preference files in encrypted form to your personal Google account. **Devura has zero access** to those backups.

### 4. Custom audio files
- If you choose a custom audio file from your device as an alarm or timer ringtone, the app uses Android's official document picker (`ACTION_OPEN_DOCUMENT`) solely to play the selected file locally, without copying or transmitting its contents off your device.

### 5. Data retention and deletion
- All data stays solely on your device while the app is installed. You can delete all stored data at any time by clearing the app's storage in Android Settings or uninstalling **Timer**.

### 6. Permissions used and purposes
- **Exact alarms (`USE_EXACT_ALARM`, and `SCHEDULE_EXACT_ALARM` on Android 12):** fire alarms and countdown timers at the exact scheduled time.
- **Notifications (`POST_NOTIFICATIONS`):** display ongoing notifications with quick controls for stopwatch, multiple timers, and 1-hour pre-alarm reminders.
- **Display over other apps (`SYSTEM_ALERT_WINDOW`, optional):** display the floating notch mini bar when minimizing the app, only when explicitly enabled by the user in Settings.
- **Full-screen alerts (`USE_FULL_SCREEN_INTENT`):** display the ringing screen over the lock screen when an alarm or timer finishes.
- **Foreground services (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`):** keep live stopwatch/timer controls active and play alarm/timer audio continuously while ringing.
- **Boot & device wake (`RECEIVE_BOOT_COMPLETED`, `VIBRATE`, `WAKE_LOCK`):** restore scheduled alarms after device reboot, vibrate on alerts, and wake the device when an alarm triggers.

### 7. Children's privacy
- The app does not collect personal information from anyone, including children under 13 years of age.

### 8. Changes to this Privacy Policy
- Any updates to this policy will be published at this same URL with an updated revision date at the top.

### 9. Contact
- For any questions regarding this Privacy Policy, please contact **Devura** at **contact.devura@gmail.com**.
