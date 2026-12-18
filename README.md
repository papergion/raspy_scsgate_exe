# RASPY_SCSGATE_EXE

Eseguibili precompilati, firmware e documentazione tecnica per l'interfacciamento hardware del bus domotico **BTicino MyHome SCS** con **Raspberry Pi** (tramite GPIO) o **PC** (via USB).

> 💻 **Cerchi il codice sorgente?** I sorgenti in C/C++ e le istruzioni di compilazione sono disponibili nel repository dedicato: **[papergion/raspy_scsgate_cpp](https://github.com/papergion/raspy_scsgate_cpp)**

---

## 🤖 Assistente AI per Documentazione e Supporto

Hai dubbi sull'installazione, sui collegamenti hardware sul bus SCS o sulla configurazione dei file? 
Puoi interrogare direttamente tutta la documentazione tecnica (manuali PDF, schemi e sorgenti) tramite l'assistente AI dedicato:

👉 **[Apri l'Assistente AI SCS (Gemini Notebook)](https://notebook.google.com/notebook/6e64f579-f1e7-462e-867e-3958dc81ecd4)**

*(Nota: l'assistente risponde basandosi esclusivamente sui documenti ufficiali del progetto. È richiesto un account Google gratuito per l'accesso).*

---

## ✨ Caratteristiche Principali

* **Multi-Architettura:** Binari già compilati disponibili sia per **Raspberry Pi** (`bin64` e root) sia per **PC Linux** (`x86_64`), inclusa la libreria `libpaho-mqtt3c.so.1`.
* **Integrazione Smart Home:** Supporto nativo per protocollo **MQTT** (con Auto-Discovery per Home Assistant / Domoticz), comunicazione **TCP/UDP** ed emulazione bridge **Philips Hue** per il controllo vocale con Amazon Alexa.
* **Gestione Completa Bus SCS:** Controllo luci, tapparelle, scenari, termoregolazione e esecuzione comandi batch.

---

## 🛠️ Programmi, Utility e Firmware Inclusi

* `scsgate_x` / `scsgate_y` / `scsgate_z`: Demoni principali di comunicazione e instradamento messaggi tra il bus SCS e la rete.
* `scsdiscover`: Utility per la scansione e l'individuazione automatica dei dispositivi sul bus SCS.
* `scsmonitor`: Strumento di diagnostica e sniffing del traffico dati sul bus in tempo reale.
* `scslog`: Gestione e registrazione dei log di sistema ed eventi.
* `scstcp`: Server/bridge per comunicazione diretta su socket TCP.
* `gatexbatch` / `gatexbatchquery` / `gatexbatchend`: Strumenti per l'invio e l'interrogazione di comandi batch.
* `scsfirmware` & `scsgate_RASPY_8.bin`: Utility e file binario per l'aggiornamento firmware della scheda.

---

## 📂 Documentazione (`/doc`)

Nella cartella [`/doc`](./doc) sono disponibili tutti i manuali dettagliati con gli schemi di cablaggio, la piedinatura GPIO/USB e le guide alla configurazione dei dispositivi SCS.
