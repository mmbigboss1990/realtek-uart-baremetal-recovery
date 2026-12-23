# Bare-Metal Recovery & Hardware Hacking su Embedded Realtek (via UART)

Analisi forense e ripristino a basso livello di una Smart TV **Akai AKTV5836 NS** (58" UHD, Android TV 9) bloccata in bootloop irreversibile da corruzione logica, eseguito sfruttando l'interfaccia seriale UART esposta sulla scheda madre.

## Target & Setup Hardware
* **Dispositivo:** Smart TV Akai `AKTV5836 NS` (58" UHD)
* **Mainboard OEM:** `HK.T.RT2851P839` (pannello `CC575PU3L`)
* **SoC:** Realtek `rtd285x` (famiglia `RT2851`)
* **Adattatore USB-TTL:** DSD TECH `SH-U09C2` (chip FTDI `FT232RL`) impostato a **3.3V**
* **Collegamento:** 3 pin (`GND`, `TX ↔ RX` incrociati, nessun `VCC`)
* **Terminale seriale:** PuTTY (`115200` baud, `8N1`)

![Collegamento UART FTDI](images/ftdi_ft232rl_collegamento.jpg)

## Sintesi Tecnica dell'Intervento

### 1. Diagnostica Bootloader ed eMMC
Intercettando l'output seriale di **U-Boot** e del kernel all'accensione sono emersi errori persistenti di inizializzazione `libc` (`error code: 0x18`) e il flag bloccante `boot-recovery` scritto nel **Boot Control Block (BCB)**, che forzava un riavvio ciclico verso la recovery.

### 2. Boot Interrupt e Vulnerabilità IoT
Inviando input seriale continuo (`Esc`/`Invio`) nella finestra di pre-boot è stato interrotto il ciclo di avvio con accesso diretto a una **root shell (`/#`) priva di autenticazione**. L'analisi ha evidenziato la presenza in produzione di firmware compilati con flag `userdebug` e chiavi `test-keys`, esponendo l'intera eMMC a chiunque disponga di accesso fisico alla porta UART.

### 3. Wipe Chirurgico delle Partizioni Target
Mappati i device a blocchi via `/proc/partitions` e `ls -al /dev/block/by-name/`, sono state azzerate le partizioni corrotte per forzare la routine di fallback USB:

```sh
# Azzeramento BCB / flag boot-recovery (misc)
dd if=/dev/zero of=/dev/block/mmcblk0p7 bs=1024 count=1024

# Pulizia partizione cache
dd if=/dev/zero of=/dev/block/mmcblk0p2 bs=1048576 count=512

# Reset struttura dati corrotta (data)
dd if=/dev/zero of=/dev/block/mmcblk0p3 bs=1048576 count=100
```

### 4. OSINT Firmware & Bypass HID
* **Firmware OEM:** recuperato tramite ricerca OSINT un dump compatibile per identica mainboard/pannello (**Telefunken `TF-LED58S85T2SU`**, `HK.T.RT2851P839`) da archivio tecnico di settore (`televid-sib.org`). *(Il binario proprietario non è incluso in questa repository).*
* **Controllo dispositivo:** il disallineamento dei codici IR del telecomando originale è stato aggirato tramite un Air Mouse RF 2.4GHz riconosciuto nativamente dal kernel come periferica HID.

## Contenuto della Repository

| File | Descrizione |
| :--- | :--- |
| `docs/Analisi_Forense_Ripristino_UART.pdf` | Report tecnico-forense completo dell'intervento |
| `logs/log_bootloop_akai.txt` | Cattura seriale del bootloop e degli errori `libc` / BCB |
| `logs/log_boot_ok.txt` | Output seriale completo con mappatura eMMC e `/dev/block/by-name/` |
| `images/` | Foto del pinout UART, cablaggio FT232RL e fasi di ripristino |

> **Nota:** Tutte le operazioni sono state eseguite esclusivamente su hardware di proprietà personale a scopo di ricerca, diagnostica e ripristino funzionale.
>
> Post e video walkthrough completo: https://lnkd.in/p/dy8b6gGF
