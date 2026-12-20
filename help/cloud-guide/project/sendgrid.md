---
title: Servizio e-mail SendGrid
description: Scopri il servizio e-mail SendGrid per Adobe Commerce sull’infrastruttura cloud e come verificare la configurazione DNS.
exl-id: 06236068-df32-468f-99ec-c379984be136
TQID: https://experienceleague.adobe.com/I4giHpOngkQ0KZYBXZoGJGBXLWme2fxE39uIOGnON-k
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 4297fbcec0f27e1be271f3b8d2d5cd8bf130a180
workflow-type: tm+mt
source-wordcount: '1816'
ht-degree: 0%
---
# Servizio e-mail SendGrid

Il servizio proxy SMTP (Simple Mail Transfer Protocol) di SendGrid fornisce l&#39;autenticazione e la reputazione delle e-mail in uscita, incluso il supporto per:

* Tutte le e-mail transazionali in uscita
* Indirizzi IP dedicati
* Registrazione del dominio, firme di DomainKeys Identified Mail (DKIM) per la convalida del dominio e-mail (solo per gli ambienti Pro Staging e Production)
* Registrazione del dominio personalizzato (solo per Pro)
* Integrazione automatizzata per gli ambienti di integrazione Starter e Pro. Gli ambienti Pro Production e Staging richiedono il provisioning e la configurazione manuali durante il processo di provisioning hardware IaaS (Infrastructure as a Service)

Il proxy SMTP SendGrid non deve essere utilizzato come server e-mail generico per ricevere e-mail in arrivo o per essere utilizzato con campagne di e-mail marketing. Se prevedi di importare e inviare e-mail di benvenuto a un numero elevato di clienti (ad esempio, 10.000 o più), suddividi l’importazione e l’invio tramite e-mail in più giorni. Questa procedura consente di mantenere i limiti di invio giornalieri e protegge la reputazione del mittente.

>[!TIP]
>
>Per evitare problemi di recapito messaggi e verifica del dominio, verifica la configurazione dell’indirizzo e-mail dell’archivio dal menu Amministratore (Archivi > Configurazione > Generale). Deseleziona **[!UICONTROL Use Default]** e sostituisci i valori predefiniti con un dominio di tua proprietà. I servizi e-mail di dominio pubblico o condiviso, come gmail.com e outlook.com, non devono essere configurati come indirizzo e-mail del mittente quando si inviano e-mail tramite Sendgrid.

## Abilitare o disabilitare l’e-mail

Puoi abilitare o disabilitare le e-mail in uscita per ogni ambiente dalla console Cloud o dalla riga di comando.

Per impostazione predefinita, le e-mail in uscita sono abilitate negli ambienti di produzione e staging di Pro. Tuttavia, [!UICONTROL Outgoing emails] potrebbe apparire disabilitato nelle impostazioni dell&#39;ambiente finché non si imposta la proprietà `enable_smtp` tramite la [riga di comando](outgoing-emails.md#enable-emails-in-the-cli) o la [console cloud](outgoing-emails.md#enable-emails-in-the-cloud-console). Puoi abilitare le e-mail in uscita per gli ambienti di integrazione e staging per inviare e-mail di autenticazione a due fattori o reimpostare le e-mail con password per gli utenti del progetto Cloud. Consulta [Configurare le e-mail per il test](outgoing-emails.md).

Se le e-mail in uscita devono essere disabilitate o riabilitate negli ambienti di produzione o staging di Pro, puoi inviare un [ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).

>[!TIP]
>
>L&#39;aggiornamento del valore della proprietà [!UICONTROL enable_smtp] da [riga di comando](outgoing-emails.md#enable-emails-in-the-cli) comporta la modifica del valore dell&#39;impostazione [!UICONTROL Enable outgoing emails] per questo ambiente nella [console cloud](outgoing-emails.md#enable-emails-in-the-cloud-console).

## Dashboard SendGrid

Tutti i progetti Cloud vengono gestiti con un account centrale, pertanto solo l’assistenza ha accesso al dashboard SendGrid. SendGrid non fornisce funzionalità di restrizione dell&#39;account secondario.

Per esaminare i registri attività per verificare lo stato di consegna o un elenco di indirizzi e-mail non recapitati, rifiutati o bloccati, [invia un ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket). Il team di supporto **non può** recuperare i registri attività più vecchi di 30 giorni.

Se possibile, includi le seguenti informazioni nella richiesta:

* l’indirizzo o gli indirizzi e-mail interessati
* il periodo in questione (solo negli ultimi 30 giorni)
* oggetto dell’e-mail

Per gestire in modo più efficace le impostazioni di recapito e-mail, utilizza il tuo [server SMTP o provider di servizi di recapito e-mail](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/communications/email-communications). Per seguire da vicino lo stack di Cloud Service, è inoltre possibile registrarsi per il proprio account del servizio SendGrid.

>[!IMPORTANT]
>
>Se si utilizza un account SendGrid personalizzato, è necessario gestirlo in modo indipendente e gestire eventuali problemi direttamente con SendGrid anziché tramite il supporto Adobe.
>
>Per abilitare il servizio SendGrid proprietario o aggiornare una chiave API esistente, [invia un ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) e includi la chiave API per l&#39;account SendGrid.

## Posta identificata DomainKeys (DKIM)

DKIM è una tecnologia di autenticazione e-mail che consente ai provider di servizi Internet (ISP) di identificare sia indirizzi di mittente legittimi che falsi, una tecnica comunemente utilizzata nelle truffe di phishing e e-mail. DKIM si basa su un proprietario di dominio che gestisce i record DNS. Quando si utilizza DKIM, il server di invio utilizza una chiave privata per firmare i messaggi. Inoltre, il proprietario del dominio aggiunge un record DKIM, che è un record `TXT` modificato, ai record DNS del dominio mittente. Questo record `TXT` contiene una chiave pubblica utilizzata dai server di posta dei destinatari per verificare la firma di un messaggio. La procedura di crittografia a chiave pubblica di DKIM consente ai destinatari di verificare l&#39;autenticità di un mittente. Vedi [Record DKIM spiegati](https://docs.sendgrid.com/ui/account-and-settings/dkim-records).

>[!WARNING]
>
>Le firme di SendGrid DKIM e il supporto per l’autenticazione del dominio sono disponibili solo negli ambienti di produzione e staging per i progetti Pro. Non sono supportati in ambienti Starter.
>
>Per questo motivo, le e-mail transazionali inviate da ambienti Starter hanno più probabilità di essere contrassegnate come spam in quanto non possono essere autenticate completamente.  Negli ambienti Pro, l’abilitazione di DKIM autentica il dominio di invio, migliorando notevolmente il recapito dei messaggi e riducendo la possibilità che i messaggi vengano filtrati come spam.
>
>Per migliorare il tasso di consegna dei messaggi, effettua l&#39;aggiornamento da Starter a Pro oppure utilizza il tuo server SMTP o il provider di servizi di consegna e-mail. Consulta [Configurare le connessioni e-mail](https://experienceleague.adobe.com/it/docs/commerce-admin/systems/communications/email-communications) nella _Guida di Admin Systems_.

### Autenticazione del mittente e del dominio

Per abilitare SendGrid per l’invio di e-mail transazionali per conto dell’utente da ambienti di produzione Pro o di staging, configura le impostazioni DNS in modo da includere le tre voci DNS del sottodominio SendGrid. A ogni account SendGrid viene assegnato un record `TXT` univoco utilizzato per autenticare le e-mail in uscita.

>[!TIP]
>
>Assicurarsi di configurare **[!UICONTROL Sindirizzi e-mail dell&#39;archivio]** con il dominio corretto in **[!UICONTROL Stores > Configuration > General > Store Email Addresses]**. L’autenticazione del dominio viene eseguita sull’indirizzo e-mail del mittente. Se l&#39;impostazione predefinita (`example.com`) è configurata, Sendgrid blocca le e-mail da `example.com`.

**Per abilitare l&#39;autenticazione del dominio**:

1. Per richiedere l&#39;abilitazione di DKIM per un dominio specifico (**Solo ambienti di staging e produzione Pro**), invia un [ticket di supporto](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket).
1. Quindi, aggiorna la configurazione DNS con i record `TXT` e `CNAME` forniti nel ticket di supporto.

**Esempio di record `TXT` con ID account**:

```text
v=spf1 include:u17504801.wl.sendgrid.net -all
```

**Esempio `CNAME` record**:

| Dominio | Punta a | Tipo di record |
| ---------- | ---------- | ------------- |
| em.emaildomain.com | uxxxxxx.wl.sendgrid.net | CNAME |
| s1._domainkey.emaildomain.com | s1.domainkey.uxxxxxx.wl.sendgrid.net | CNAME |
| s2._domainkey.emaildomain.com | s2.domainkey.uxxxxxx.wl.sendgrid.net | CNAME |

### Firme DKIM e protezione automatizzata

Durante la configurazione di un dominio autenticato è possibile scegliere tra protezione automatica e manuale. Se si sceglie la protezione automatica, SendGrid gestisce automaticamente i record DKIM e SPF. Quando si aggiunge un nuovo indirizzo IP di invio dedicato all&#39;account, SendGrid aggiorna immediatamente le impostazioni DNS e la firma DKIM. Se si disattiva la protezione automatica, l&#39;utente è responsabile dell&#39;aggiornamento della firma DKIM ogni volta che si modifica il dominio di invio.

**Esempio di protezione automatizzata abilitata**:

```text
subdomain.mydomain.com. | CNAME | uxxxxxx.wl.sendgrid.net
s1._domainkey.mydomain.com. | CNAME | s1.domainkey.uxxxxxx.wl.sendgrid.net
s2._domainkey.mydomain.com. | CNAME | s2.domainkey.uxxxxxx.wl.sendgrid.net
```

**Esempio di protezione automatizzata disabilitata**:

```text
me12345.mydomain.com | MX | mx.sendgrid.net
me12345.mydomain.com | TXT | v=spf1 include:sendgrid.net ~all
m1._mydomain.com | TXT | k=rsa; t=s; p=<public-key>
```

Dopo aver configurato l&#39;autenticazione del dominio, SendGrid gestisce automaticamente i record SPF (Security Policy Framework) e DKIM. Dopo che SendGrid fornisce i record `CNAME` da aggiungere ai record DNS, è possibile aggiungere indirizzi IP dedicati e apportare altri aggiornamenti all&#39;account senza dover gestire manualmente i record SPF. Consulta [Sicurezza automatizzata e firma DKIM](https://www.twilio.com:443/docs/sendgrid/ui/account-and-settings/dkim-records#automated-security-and-your-dkim-signature).

Per verificare la configurazione DNS:

```
dig CNAME em.domain_name
dig CNAME s1._domainkey.domain_name
dig CNAME s2._domainkey.domain_name
```

## Soglia e-mail transazionale

La soglia delle e-mail transazionali si riferisce al numero di messaggi e-mail transazionali che puoi inviare dagli ambienti Pro entro un periodo di tempo specifico, ad esempio 12.000 e-mail al mese da ambienti non di produzione. La soglia è progettata per proteggere dall’invio di spam e potenzialmente danneggiare la reputazione delle e-mail.

Non vi sono limiti rigidi al numero di e-mail che possono essere inviate nell’ambiente di produzione, purché il punteggio di reputazione dell’invio dell’e-mail sia pari o superiore al 95%. Il numero di e-mail non recapitate o rifiutate e se i registri di posta indesiderata basati su DNS hanno contrassegnato il dominio come potenziale origine di posta indesiderata influiscono sul punteggio. Vedere [Messaggi e-mail non inviati quando i crediti SendGrid sono stati superati in Adobe Commerce](https://experienceleague.adobe.com/it/docs/experience-cloud-kcs/kbarticles/ka-25701) nella _Knowledge Base di supporto di Commerce_.

Ogni nodo Web scrive solo le e-mail inviate da tale nodo nel proprio file `/var/log/mail.log`. Il file non è aggregato tra nodi e non può essere esportato in New Relic. È quindi necessario controllare il file `mail.log` direttamente su ciascun nodo Web.

**Per verificare se il numero massimo di crediti è stato superato**:

1. Sulla workstation locale, passa alla directory del progetto.

1. Utilizza SSH per connettersi a ogni nodo web nell’ambiente.

   Utilizza il comando seguente per elencare l’URL SSH per ogni nodo, quindi connettiti a ogni nodo. È inoltre possibile utilizzare l&#39;opzione `--instance` per selezionare un nodo specifico. Vedere [`environment:ssh`](https://experienceleague.adobe.com/it/docs/commerce-on-cloud/user-guide/dev-tools/cloud-cli/cloud-cli-reference#environmentssh) nel riferimento a Cloud CLI.

   ```bash
   magento-cloud ssh --all
   ```

1. Su ogni nodo Web, controllare il file `/var/log/mail.log` per `authentication failed : Maximum credits exceeded` voci.

   Se sono presenti `authentication failed` voci di registro e il punteggio di reputazione per l&#39;invio dell&#39;e-mail è pari o superiore al 95%, [invia un ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) per richiedere un aumento dell&#39;allocazione del credito.

>[!IMPORTANT]
>
>Il file `/var/log/mail.log` è un *registro in esecuzione* che non contiene le ultime 24 ore di attività e-mail. Quando vengono aggiunte nuove voci, le voci precedenti vengono rimosse dal file e non vengono archiviate né mantenute. Controllare il file `mail.log` su ciascun nodo Web non appena qualcuno segnala un messaggio e-mail mancante o non consegnato. Impossibile esportare il file `mail.log` in New Relic.

### Reputazione dell’invio e-mail

La reputazione di invio di un’e-mail è un punteggio assegnato da un provider di servizi Internet (ISP) a una società che invia messaggi e-mail. Più alto è il punteggio, più alta è la probabilità che un ISP distribuisca messaggi alla casella in entrata di un destinatario. Se il punteggio scende al di sotto di un certo livello, l’ISP può indirizzare i messaggi alla cartella di posta indesiderata dei destinatari o rifiutare completamente i messaggi. Diversi fattori, come una media di 30 giorni dei tuoi indirizzi IP rispetto ad altri indirizzi IP e il tasso di reclami per spam, determinano il punteggio di reputazione. Consulta [8 Modi per controllare la reputazione di invio delle e-mail](https://www.twilio.com/en-us/blog/insights/5-ways-check-sending-reputation).

### Elenchi di soppressione delle e-mail

Un elenco di soppressione delle e-mail blocca la consegna agli indirizzi elencati, aiutando a proteggere la reputazione del mittente e il recapito dei messaggi. SendGrid applica l’elenco durante l’invio di e-mail in uscita, ma non convalida o limita i domini dei destinatari durante la registrazione del cliente. Adobe Commerce non dispone di una funzione incorporata che impedisce ai clienti di creare account con indirizzi e-mail da domini specifici, pertanto nel processo di registrazione è necessaria una convalida personalizzata.

Per evitare che le e-mail vengano inviate alla cartella di posta indesiderata, segui l&#39;articolo sulle best practice di Sendgrid, [Why Are My Email Going to Spam?](https://www.twilio.com/en-us/blog/insights/10-tips-to-keep-email-out-of-the-spam-folder) (Perché le e-mail verranno inviate allo spam).

Se alcuni destinatari non ricevono le e-mail, puoi [Inviare un ticket di supporto Adobe Commerce](https://experienceleague.adobe.com/it/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) per richiedere una revisione degli elenchi di soppressione e rimuovere i destinatari, se necessario.

Per ulteriori dettagli, fare riferimento a [Cos&#39;è un elenco di soppressione?](https://www.twilio.com/en-us/blog/insights/what-is-a-suppression-list)
