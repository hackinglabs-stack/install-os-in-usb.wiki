Welcome to the install-os-in-usb wiki!

<h1 dir="ltr">Install OS in USB</h1>

<p dir="ltr">Install a complete operating system — Windows or Linux — onto an external USB drive, starting from an ISO file, with a graphical interface. Runs on Ubuntu/Debian and Windows 11.</p>

<blockquote dir="ltr">
<h2 dir="ltr">⚠ BETA — v0.2.0, under development and testing</h2>

<p dir="ltr"><strong>This program erases the drive you point it at, and it has not yet been run on real hardware by anyone.</strong></p>

<p dir="ltr">Use it only with drives and data you can afford to lose, and keep a backup. Every run is a test. If you try it, <a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/1">tell us what happened</a> — a report from a real machine is worth more to this project right now than almost any patch.</p>

</blockquote>

<hr>
<h2 dir="ltr">The two modes</h2>

<p dir="ltr">The program can write a drive in two different ways. Both end with a drive that boots on any UEFI machine; they differ in how they get there.</p>

<div dir="ltr">
  | VM mode | Offline mode
-- | -- | --
Works with | Any ISO | Debian/Ubuntu live images (Windows in v0.3)
Runs on | Linux and Windows 11 | Linux only, as root
How | The operating system's own installer runs inside QEMU, with the USB drive handed to it as a raw physical disk. You complete the installation in the virtual machine's window, exactly as on a normal PC. | The live system inside the ISO is written straight onto the drive. Nothing is emulated, so it is considerably faster, and the program fills in the account and locale settings for you.
You are asked for | Nothing — the installer asks its own questions | Name, user name, password, computer name, system language, time zone

</div>

<p dir="ltr">The full, per-entry history with credits is in <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CHANGELOG.md">CHANGELOG.md</a>.</p>

<h3 dir="ltr">What is in v0.2.0</h3>

<ul dir="ltr">
<li><strong>Offline Debian/Ubuntu mode</strong> — the engine behind this release, contributed in full by <a href="https://github.com/flaviomartil">@flaviomartil</a> in <a href="https://github.com/hackinglabs-stack/install-os-in-usb/pull/7">#7</a>.</li>
<li><strong>Reachable from the interface</strong> — choosing the offline mode shows the account form, and <strong>Controlla requisiti</strong> reports the tools of whichever mode is selected.</li>
<li><strong>Secure Boot in VM mode</strong> — the other half of the Windows 11 requirement, after the TPM.</li>
<li><strong>Two fixes</strong> — the ESP is now mounted <em>after</em> the system is extracted (mounting it first could make the extraction fail at around 70%, with the drive already wiped), and the Windows CI job is green again.</li>
</ul>

<p dir="ltr"><strong>Honest limits:</strong> nothing in this release has been run on real hardware. The command lines and the orchestration are covered by 229 tests, none of which needs a real drive, root or a network — but a test is not a boot. The ISO reader handles plain ISO9660 names only, not Rock Ridge or Joliet (<a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/21">#21</a>), and the extraction progress bar does not yet track the real work (<a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/19">#19</a>).</p>

Install OS in USB

Install a complete operating system — Windows or Linux — onto an external USB drive, starting from an ISO file, with a graphical interface. Runs on Ubuntu/Debian and Windows 11.

⚠ BETA — v0.2.0, under development and testing

This program erases the drive you point it at, and it has not yet been run on real hardware by anyone.

Use it only with drives and data you can afford to lose, and keep a backup. Every run is a test. If you try it, [tell us what happened](https://github.com/hackinglabs-stack/install-os-in-usb/issues/1) — a report from a real machine is worth more to this project right now than almost any patch.

The two modes

The program can write a drive in two different ways. Both end with a drive that boots on any UEFI machine; they differ in how they get there.

	VM mode	Offline mode
Works with	Any ISO	Debian/Ubuntu live images (Windows in v0.3)
Runs on	Linux and Windows 11	Linux only, as root
How	The operating system's own installer runs inside QEMU, with the USB drive handed to it as a raw physical disk. You complete the installation in the virtual machine's window, exactly as on a normal PC.	The live system inside the ISO is written straight onto the drive. Nothing is emulated, so it is considerably faster, and the program fills in the account and locale settings for you.
You are asked for	Nothing — the installer asks its own questions	Name, user name, password, computer name, system language, time zone

Both modes share the same core: drive detection, privilege elevation, releasing and restoring the drive, GPT partitioning with an ESP, progress reporting and cancellation. Only the engine differs.

Requirements

Linux host (Ubuntu 22.04+ / Debian 12+) — Python 3.11+, plus:

sudo apt install qemu-system-x86 ovmf parted dosfstools e2fsprogs \
                 squashfs-tools util-linux udev polkit wimtools

Optional but recommended for Windows 11: sudo apt install swtpm

Windows 11 host — Python 3.11+, QEMU for Windows, wimlib binaries. Administrator privileges are required.

The Controlla requisiti button in the program checks all of this for the mode you have selected and tells you exactly what is missing.

Using VM mode

Works with any ISO, on either host.

Start the program and press Controlla requisiti.
Pick the ISO and the target drive.
Press Avvia installazione and type the confirmation word. Everything on that drive is about to be destroyed.
The installer opens in a QEMU window. Complete it as you would on a normal PC.
Close the virtual machine when it finishes. The drive now boots on other UEFI machines.
Windows 11 ISOs

Windows 11 checks for TPM 2.0 and Secure Boot. The program can provide both:

TPM — install swtpm and the virtual machine provides an emulated one automatically.
Secure Boot — tick Secure Boot in the advanced options. The virtual machine then uses a Secure-Boot-capable UEFI firmware (sudo apt install ovmf).

With both, Windows 11 installs without the Shift+F10 registry bypass. Without them, the bypass still works.

If you tick Secure Boot and the firmware is not installed, the run stops immediately and names the package to install — rather than starting, running for half an hour and then failing the check.

Known risk: with a TPM present, Windows 11 setup may turn on automatic device encryption and seal the BitLocker key to the emulated TPM. On the first boot on a real PC the TPM is different, and Windows asks for the recovery key. See [issue #11](https://github.com/hackinglabs-stack/install-os-in-usb/issues/11).

Using offline Debian/Ubuntu mode

Faster, because nothing is emulated. Linux host only, and it needs root.

Pick Offline Debian/Ubuntu (senza macchina virtuale) in the mode box. The account form replaces the virtual machine options.
Fill in name, user name, password, computer name, system language and time zone. These are what the installed system will have — nothing asks again later, because there is no installer to ask.
Pick the ISO. It must be a Debian or Ubuntu live image: one containing casper/filesystem.squashfs or live/filesystem.squashfs.
Pick the drive, press Avvia installazione, type the confirmation word.

A password is required. Without one the account is created locked, and the drive would boot to a login nobody can get through.

What happens then: the drive is partitioned as GPT with a FAT32 ESP and an ext4 root, the free space is checked before anything is touched, the squashfs is extracted, the live layer is removed so the drive boots as a real system rather than a live session, fstab is written by UUID, and a removable UEFI GRUB is installed so the drive boots on machines it has never seen.

Releases
Version	Date	What it brought
v0.2.0 (beta)	14 Dec 2026	Offline Debian/Ubuntu mode, reachable from the interface. Secure Boot in VM mode.
v0.1.0	13 Dec 2026	First pre-release: VM mode, drive detection, privilege handling, emulated TPM 2.0.

The full, per-entry history with credits is in [CHANGELOG.md](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CHANGELOG.md).

What is in v0.2.0
Offline Debian/Ubuntu mode — the engine behind this release, contributed in full by [@flaviomartil](https://github.com/flaviomartil) in [#7](https://github.com/hackinglabs-stack/install-os-in-usb/pull/7).
Reachable from the interface — choosing the offline mode shows the account form, and Controlla requisiti reports the tools of whichever mode is selected.
Secure Boot in VM mode — the other half of the Windows 11 requirement, after the TPM.
Two fixes — the ESP is now mounted after the system is extracted (mounting it first could make the extraction fail at around 70%, with the drive already wiped), and the Windows CI job is green again.

Honest limits: nothing in this release has been run on real hardware. The command lines and the orchestration are covered by 229 tests, none of which needs a real drive, root or a network — but a test is not a boot. The ISO reader handles plain ISO9660 names only, not Rock Ridge or Joliet ([#21](https://github.com/hackinglabs-stack/install-os-in-usb/issues/21)), and the extraction progress bar does not yet track the real work ([#19](https://github.com/hackinglabs-stack/install-os-in-usb/issues/19)).

--------------------

<h1 dir="ltr">Install OS in USB</h1>

<p dir="ltr">Installa un sistema operativo completo — Windows o Linux — su un disco esterno USB partendo da un file ISO, con interfaccia grafica. Funziona su Ubuntu/Debian e su Windows 11.</p>

<blockquote dir="ltr">
<h2 dir="ltr">⚠ BETA — v0.2.0, software in sviluppo e in prova</h2>

<p dir="ltr"><strong>Il programma cancella il disco che gli indichi e non è ancora stato provato da nessuno su hardware reale.</strong></p>

<p dir="ltr">Usalo solo con dischi e dati che puoi permetterti di perdere, e tieni una copia di sicurezza. Ogni esecuzione è una prova. Se lo provi, <a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/1">raccontaci com'è andata</a>: in questo momento una segnalazione da una macchina vera vale più di quasi qualsiasi contributo di codice.</p>

</blockquote>

<hr>
<h2 dir="ltr">Le due modalità</h2>

<p dir="ltr">Il programma può scrivere il disco in due modi diversi. Entrambi arrivano a un disco avviabile su qualsiasi macchina UEFI; cambia la strada per arrivarci.</p>

<div dir="ltr">
  | Modalità macchina virtuale | Modalità offline
-- | -- | --
Funziona con | Qualsiasi ISO | Immagini live Debian/Ubuntu (Windows nella v0.3)
Gira su | Linux e Windows 11 | Solo Linux, con privilegi di root
Come | L'installatore del sistema operativo gira dentro QEMU, con il disco USB passato come disco fisico. Completi l'installazione nella finestra della macchina virtuale, esattamente come su un PC normale. | Il sistema live contenuto nella ISO viene scritto direttamente sul disco. Non si emula niente, quindi è parecchio più veloce, e il programma compila da sé i dati dell'account e della lingua.
Ti vengono chiesti | Niente: li chiede l'installatore | Nome, nome utente, password, nome del computer, lingua, fuso orario

</div>

<p dir="ltr">La cronologia completa, voce per voce e con i riconoscimenti, è in <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CHANGELOG.md">CHANGELOG.md</a>.</p>

<h3 dir="ltr">Che cosa c'è nella v0.2.0</h3>

<ul dir="ltr">
<li><strong>Modalità offline Debian/Ubuntu</strong> — il motore di questa versione, scritto interamente da <a href="https://github.com/flaviomartil">@flaviomartil</a> nella <a href="https://github.com/hackinglabs-stack/install-os-in-usb/pull/7">#7</a>.</li>
<li><strong>Raggiungibile dall'interfaccia</strong> — scegliendo la modalità offline compare il modulo dell'account, e <strong>Controlla requisiti</strong> mostra gli strumenti della modalità selezionata.</li>
<li><strong>Secure Boot nella modalità macchina virtuale</strong> — l'altra metà del requisito di Windows 11, dopo il TPM.</li>
<li><strong>Due correzioni</strong> — la ESP viene montata <em>dopo</em> l'estrazione del sistema (montarla prima poteva far fallire l'estrazione intorno al 70%, a disco già cancellato) e i controlli automatici su Windows sono tornati verdi.</li>
</ul>

<p dir="ltr"><strong>Limiti dichiarati:</strong> niente di questa versione è stato provato su hardware reale. Le righe di comando e l'orchestrazione sono coperte da 229 prove automatiche, nessuna delle quali ha bisogno di un disco vero, dei privilegi di root o della rete — ma una prova automatica non è un avvio. Il lettore ISO legge solo i nomi ISO9660 semplici, non Rock Ridge o Joliet (<a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/21">#21</a>), e la barra di avanzamento dell'estrazione non segue ancora il lavoro reale (<a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/19">#19</a>).</p>

<hr>
<h2 dir="ltr">Tabella di marcia</h2>

<ul dir="ltr">
<li>✅ <strong>v0.1</strong> — Interfaccia, rilevazione dischi, scelta della ISO, installazione tramite QEMU, TPM 2.0 e Secure Boot facoltativi</li>
<li>✅ <strong>v0.2</strong> — Modalità offline Debian/Ubuntu con creazione dell'account, raggiungibile dall'interfaccia</li>
<li>⏳ <strong>v0.3</strong> — Modalità offline per Windows 11: wimlib, file di avvio EFI e BCD, <code dir="ltr">unattend.xml</code> (<a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/15">#15</a>)</li>
<li><strong>v0.4</strong> — Pacchetti: AppImage/<code dir="ltr">.deb</code> per Linux, installer per Windows</li>
<li><strong>v0.5</strong> — Internazionalizzazione dell'interfaccia (italiano e inglese) e revisione grafica</li>
<li><strong>v1.0</strong> — Prima versione stabile</li>
</ul>

<p dir="ltr">Le scritte dell'interfaccia restano in italiano fino alla v0.5. Tutto il resto del repository — codice, commenti, messaggi di commit, issue, documentazione — è in inglese.</p>

<hr>
<h2 dir="ltr">Come collaborare</h2>

<p dir="ltr">I contributi sono benvenuti, da una correzione di una riga a un motore intero. La <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CONTRIBUTING.it.md">guida per contribuire</a> spiega come preparare l'ambiente e, cosa importante, <strong>come fare le prove in sicurezza su un file invece che su un disco vero</strong>.</p>

<ul dir="ltr">
<li><strong><a href="https://github.com/hackinglabs-stack/install-os-in-usb/labels/good%20first%20issue">good first issue</a></strong> — ne sono aperte nove, tutte libere</li>
<li><strong><a href="https://github.com/hackinglabs-stack/install-os-in-usb/labels/help%20wanted">help wanted</a></strong> — i pezzi più grossi</li>
<li><strong><a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues/new?template=hardware_report.yml">Segnalazioni da hardware reale</a></strong> — valgono quanto il codice, e in questo momento di più</li>
</ul>

<p dir="ltr">Ogni pull request riceve una prima risposta entro due giorni, e ogni contributo unito viene riconosciuto nel README, nel registro delle modifiche e nella cronologia del progetto. Le issue sono scritte in inglese, ma se scrivi in italiano ti si risponde in italiano.</p>

<p dir="ltr">Chi partecipa è tenuto a rispettare il <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CODE_OF_CONDUCT.it.md">Codice di condotta</a>.</p>

<p dir="ltr">Sul progetto si usa l'assistenza dell'intelligenza artificiale, <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CONTRIBUTING.it.md">dichiarata apertamente nella guida per contribuire</a>.</p>

<hr>
<h2 dir="ltr">Avvertenze</h2>

<ul dir="ltr">
<li><strong>Il programma cancella completamente il disco di destinazione.</strong> Controlla sempre di aver selezionato quello giusto.</li>
<li>La ISO di Windows va ottenuta legalmente da Microsoft. Questo progetto non distribuisce nessun sistema operativo.</li>
<li>L'esecuzione di Windows da un disco USB (un tempo "Windows To Go") non è più ufficialmente supportata da Microsoft. Può funzionare, senza garanzie.</li>
</ul>

<hr>
<h2 dir="ltr">Riconoscimenti e licenza</h2>

<p dir="ltr">Progetto curato da <a href="https://github.com/hackinglabs-stack">Hacking Labs APS</a>.</p>

<p dir="ltr">Grazie a <a href="https://github.com/flaviomartil">@flaviomartil</a>, primo contributore esterno del progetto, che ha scritto il supporto al TPM emulato e l'intero motore offline Debian/Ubuntu.</p>

<p dir="ltr">Distribuito sotto licenza <strong>GNU General Public License v3.0</strong>.</p>

<ul dir="ltr">
<li><a href="https://github.com/hackinglabs-stack/install-os-in-usb">Repository</a> · <a href="https://github.com/hackinglabs-stack/install-os-in-usb/issues">Issue</a> · <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/docs/architettura.md">Architettura</a> · <a href="https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/SECURITY.it.md">Politica di sicurezza</a></li></ul>Install OS in USB

Installa un sistema operativo completo — Windows o Linux — su un disco esterno USB partendo da un file ISO, con interfaccia grafica. Funziona su Ubuntu/Debian e su Windows 11.

⚠ BETA — v0.2.0, software in sviluppo e in prova

Il programma cancella il disco che gli indichi e non è ancora stato provato da nessuno su hardware reale.

Usalo solo con dischi e dati che puoi permetterti di perdere, e tieni una copia di sicurezza. Ogni esecuzione è una prova. Se lo provi, [raccontaci com'è andata](https://github.com/hackinglabs-stack/install-os-in-usb/issues/1): in questo momento una segnalazione da una macchina vera vale più di quasi qualsiasi contributo di codice.

Le due modalità

Il programma può scrivere il disco in due modi diversi. Entrambi arrivano a un disco avviabile su qualsiasi macchina UEFI; cambia la strada per arrivarci.

	Modalità macchina virtuale	Modalità offline
Funziona con	Qualsiasi ISO	Immagini live Debian/Ubuntu (Windows nella v0.3)
Gira su	Linux e Windows 11	Solo Linux, con privilegi di root
Come	L'installatore del sistema operativo gira dentro QEMU, con il disco USB passato come disco fisico. Completi l'installazione nella finestra della macchina virtuale, esattamente come su un PC normale.	Il sistema live contenuto nella ISO viene scritto direttamente sul disco. Non si emula niente, quindi è parecchio più veloce, e il programma compila da sé i dati dell'account e della lingua.
Ti vengono chiesti	Niente: li chiede l'installatore	Nome, nome utente, password, nome del computer, lingua, fuso orario

Le due modalità condividono lo stesso nucleo: rilevazione dei dischi, elevazione dei privilegi, liberazione e ripristino del disco, partizionamento GPT con ESP, avanzamento e annullamento. Cambia solo il motore.

Requisiti

Host Linux (Ubuntu 22.04+ / Debian 12+) — Python 3.11+, più:

sudo apt install qemu-system-x86 ovmf parted dosfstools e2fsprogs \
                 squashfs-tools util-linux udev polkit wimtools

Facoltativo ma consigliato per Windows 11: sudo apt install swtpm

Host Windows 11 — Python 3.11+, QEMU per Windows, i binari di wimlib. Servono i privilegi di amministratore.

Il pulsante Controlla requisiti dentro il programma verifica tutto questo per la modalità selezionata e dice esattamente che cosa manca.

Usare la modalità macchina virtuale

Funziona con qualsiasi ISO, su entrambi i sistemi.

Avvia il programma e premi Controlla requisiti.
Scegli la ISO e il disco di destinazione.
Premi Avvia installazione e scrivi la parola di conferma. Tutto quello che c'è su quel disco sta per essere distrutto.
L'installatore si apre in una finestra di QEMU. Completalo come faresti su un PC normale.
Chiudi la macchina virtuale quando ha finito. Il disco adesso si avvia su altre macchine UEFI.
Con le ISO di Windows 11

Windows 11 pretende TPM 2.0 e Secure Boot. Il programma può fornirli entrambi:

TPM — installa swtpm e la macchina virtuale ne fornisce uno emulato in automatico.
Secure Boot — metti la spunta a Secure Boot nelle opzioni avanzate. La macchina virtuale userà un firmware UEFI con Secure Boot (sudo apt install ovmf).

Con entrambi, Windows 11 si installa senza la modifica al registro con Maiusc+F10. Senza, quella modifica resta valida.

Se metti la spunta a Secure Boot e il firmware non è installato, l'esecuzione si ferma subito dicendo quale pacchetto installare — invece di partire, lavorare mezz'ora e poi fallire il controllo.

Rischio noto: con un TPM presente, l'installazione di Windows 11 può attivare la cifratura automatica del dispositivo e legare la chiave di BitLocker al TPM emulato. Al primo avvio su un PC vero il TPM è diverso e Windows chiede la chiave di ripristino. Vedi la [issue #11](https://github.com/hackinglabs-stack/install-os-in-usb/issues/11).

Usare la modalità offline Debian/Ubuntu

Più veloce, perché non si emula niente. Solo da Linux, e servono i privilegi di root.

Scegli Offline Debian/Ubuntu (senza macchina virtuale) nella casella della modalità. Al posto delle opzioni della macchina virtuale compaiono i dati dell'account.
Compila nome, nome utente, password, nome del computer, lingua e fuso orario. Sono quelli che avrà il sistema installato: nessuno li chiederà più dopo, perché non c'è nessun installatore che li chieda.
Scegli la ISO. Deve essere un'immagine live di Debian o Ubuntu, cioè una che contiene casper/filesystem.squashfs oppure live/filesystem.squashfs.
Scegli il disco, premi Avvia installazione e scrivi la parola di conferma.

La password è obbligatoria. Senza, l'account verrebbe creato bloccato e il disco si avvierebbe su un accesso che nessuno può superare.

Che cosa succede poi: il disco viene partizionato in GPT con una ESP in FAT32 e una radice ext4, lo spazio libero viene controllato prima di toccare qualsiasi cosa, la squashfs viene estratta, il livello live viene rimosso così il disco si avvia come sistema vero e non come sessione live, fstab viene scritto per UUID e viene installato un GRUB UEFI rimovibile, così il disco si avvia anche su computer che non ha mai visto.

Versioni pubblicate
Versione	Data	Che cosa ha portato
v0.2.0 (beta)	14 dic 2026	Modalità offline Debian/Ubuntu, raggiungibile dall'interfaccia. Secure Boot nella modalità macchina virtuale.
v0.1.0	13 dic 2026	Prima pubblicazione preliminare: modalità macchina virtuale, rilevazione dischi, gestione dei privilegi, TPM 2.0 emulato.

La cronologia completa, voce per voce e con i riconoscimenti, è in [CHANGELOG.md](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CHANGELOG.md).

Che cosa c'è nella v0.2.0
Modalità offline Debian/Ubuntu — il motore di questa versione, scritto interamente da [@flaviomartil](https://github.com/flaviomartil) nella [#7](https://github.com/hackinglabs-stack/install-os-in-usb/pull/7).
Raggiungibile dall'interfaccia — scegliendo la modalità offline compare il modulo dell'account, e Controlla requisiti mostra gli strumenti della modalità selezionata.
Secure Boot nella modalità macchina virtuale — l'altra metà del requisito di Windows 11, dopo il TPM.
Due correzioni — la ESP viene montata dopo l'estrazione del sistema (montarla prima poteva far fallire l'estrazione intorno al 70%, a disco già cancellato) e i controlli automatici su Windows sono tornati verdi.

Limiti dichiarati: niente di questa versione è stato provato su hardware reale. Le righe di comando e l'orchestrazione sono coperte da 229 prove automatiche, nessuna delle quali ha bisogno di un disco vero, dei privilegi di root o della rete — ma una prova automatica non è un avvio. Il lettore ISO legge solo i nomi ISO9660 semplici, non Rock Ridge o Joliet ([#21](https://github.com/hackinglabs-stack/install-os-in-usb/issues/21)), e la barra di avanzamento dell'estrazione non segue ancora il lavoro reale ([#19](https://github.com/hackinglabs-stack/install-os-in-usb/issues/19)).

Tabella di marcia
✅ v0.1 — Interfaccia, rilevazione dischi, scelta della ISO, installazione tramite QEMU, TPM 2.0 e Secure Boot facoltativi
✅ v0.2 — Modalità offline Debian/Ubuntu con creazione dell'account, raggiungibile dall'interfaccia
⏳ v0.3 — Modalità offline per Windows 11: wimlib, file di avvio EFI e BCD, unattend.xml ([#15](https://github.com/hackinglabs-stack/install-os-in-usb/issues/15))
v0.4 — Pacchetti: AppImage/.deb per Linux, installer per Windows
v0.5 — Internazionalizzazione dell'interfaccia (italiano e inglese) e revisione grafica
v1.0 — Prima versione stabile

Le scritte dell'interfaccia restano in italiano fino alla v0.5. Tutto il resto del repository — codice, commenti, messaggi di commit, issue, documentazione — è in inglese.

Come collaborare

I contributi sono benvenuti, da una correzione di una riga a un motore intero. La [guida per contribuire](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CONTRIBUTING.it.md) spiega come preparare l'ambiente e, cosa importante, come fare le prove in sicurezza su un file invece che su un disco vero.

[good first issue](https://github.com/hackinglabs-stack/install-os-in-usb/labels/good%20first%20issue) — ne sono aperte nove, tutte libere
[help wanted](https://github.com/hackinglabs-stack/install-os-in-usb/labels/help%20wanted) — i pezzi più grossi
[Segnalazioni da hardware reale](https://github.com/hackinglabs-stack/install-os-in-usb/issues/new?template=hardware_report.yml) — valgono quanto il codice, e in questo momento di più

Ogni pull request riceve una prima risposta entro due giorni, e ogni contributo unito viene riconosciuto nel README, nel registro delle modifiche e nella cronologia del progetto. Le issue sono scritte in inglese, ma se scrivi in italiano ti si risponde in italiano.

Chi partecipa è tenuto a rispettare il [Codice di condotta](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CODE_OF_CONDUCT.it.md).

Sul progetto si usa l'assistenza dell'intelligenza artificiale, [dichiarata apertamente nella guida per contribuire](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/CONTRIBUTING.it.md).

Avvertenze
Il programma cancella completamente il disco di destinazione. Controlla sempre di aver selezionato quello giusto.
La ISO di Windows va ottenuta legalmente da Microsoft. Questo progetto non distribuisce nessun sistema operativo.
L'esecuzione di Windows da un disco USB (un tempo "Windows To Go") non è più ufficialmente supportata da Microsoft. Può funzionare, senza garanzie.
Riconoscimenti e licenza

Progetto curato da [Hacking Labs APS](https://github.com/hackinglabs-stack).

Grazie a [@flaviomartil](https://github.com/flaviomartil), primo contributore esterno del progetto, che ha scritto il supporto al TPM emulato e l'intero motore offline Debian/Ubuntu.

Distribuito sotto licenza GNU General Public License v3.0.

[Repository](https://github.com/hackinglabs-stack/install-os-in-usb) · [Issue](https://github.com/hackinglabs-stack/install-os-in-usb/issues) · [Architettura](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/docs/architettura.md) · [Politica di sicurezza](https://github.com/hackinglabs-stack/install-os-in-usb/blob/main/SECURITY.it.md)