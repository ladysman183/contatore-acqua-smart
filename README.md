<p align="center"><img src="contatore_acqua.gif" width="380" alt="Costruzione del contatore acqua smart"></p>

# 💧 Contatore Acqua Smart per Home Assistant (ESP32-C3 + ESPHome)

**Misura quanta acqua consumi in casa, litro per litro, e vedila in Home Assistant.** Si costruisce con un ESP32-C3 Super Mini da pochi euro e un flussimetro a impulsi, senza saldare circuiti complicati.

[![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ladysman183)
![ESPHome](https://img.shields.io/badge/ESPHome-ESP32--C3-000?logo=esphome)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Energia%20%E2%86%92%20Acqua-41BDF5?logo=homeassistant&logoColor=white)
![Licenza MIT](https://img.shields.io/badge/licenza-MIT-green)

> 🇬🇧 *English summary at the bottom.*

---

## ✨ Cosa ottieni in Home Assistant

| Entità | Cosa misura |
|---|---|
| **Contatore acqua** (L/min) | Quanta acqua sta scorrendo in questo momento |
| **Acqua in litri** (L) | I litri totali consumati: da usare nella dashboard **Energia → Acqua** |
| **Acqua in m³** | Gli stessi consumi in metri cubi, come sulla bolletta |
| **Indirizzo IP WiFi** | L'indirizzo della schedina in rete |

Con questi dati puoi fare grafici giornalieri, scoprire perdite (acqua che scorre di notte), ricevere avvisi o calcolare il costo dell'acqua.

---

## 📋 Indice
1. [Materiale](#-materiale)
2. [Costruzione](#-costruzione)
3. [Collegamenti](#-collegamenti)
4. [Parte 1: primo caricamento via USB](#-parte-1-primo-caricamento-via-usb)
5. [Parte 2: codice definitivo](#%EF%B8%8F-parte-2-codice-definitivo)
6. [Parte 3: aggiungerlo a Home Assistant](#-parte-3-aggiungerlo-a-home-assistant)
7. [Taratura](#-taratura-importante)
8. [Dashboard Energia → Acqua](#-dashboard-energia--acqua)
9. [Problemi frequenti](#-problemi-frequenti)

---

## 🛒 Materiale

| Componente | Note |
|---|---|
| **ESP32-C3 Super Mini** | Qualsiasi ESP32-C3 va bene |
| **Flussimetro G3/4"** a effetto Hall, 1–30 L/min | Io uso il **YF-B5** in ottone (es. SWAWIS su Amazon), alimentazione 5–15V |
| **Pin header** (inclusi con la scheda) | Da saldare sull'ESP32-C3 |
| **3 cavetti Dupont femmina** | Per collegare il connettore del sensore ai pin, senza saldare i fili |
| **Saldatore + stagno + flussante** | Solo per i pin header |
| Cavo **USB-C** con dati | Per il primo caricamento (alcuni cavi caricano soltanto) |
| Alimentatore **USB 5V** | Per l'uso di tutti i giorni |
| Raccordi idraulici 3/4" | Il sensore va montato sul tubo dopo il contatore dell'acqua |
| *(Consigliato)* resistenze **10 kΩ + 20 kΩ** | Partitore per il segnale, vedi sotto |

> ⚠️ Il sensore va montato **in orizzontale** e rispettando la freccia del flusso stampata sopra. Per il lavoro idraulico, se non sei pratico, chiedi a un idraulico.

---

## 🔧 Costruzione

| | | |
|:---:|:---:|:---:|
| <img src="img/passo1.jpg" width="230"><br>1 · Materiale | <img src="img/passo2.jpg" width="230"><br>2 · Saldatura pin | <img src="img/passo3.jpg" width="230"><br>3 · Pin saldati |
| <img src="img/passo4.jpg" width="230"><br>4 · Sensore YF-B5 | <img src="img/passo5.jpg" width="230"><br>5 · 5V · GND · GPIO2 | <img src="img/passo6.jpg" width="230"><br>6 · Funziona! |

1. **Prepara il materiale:** l'ESP32-C3 Super Mini con i suoi pin e il flussimetro.
2. **Salda i pin header** sulla scheda. Un po' di flussante sulle piazzole aiuta lo stagno a scorrere e rende le saldature pulite.
3. **Controlla le saldature:** devono essere lucide e senza ponti di stagno tra un pin e l'altro.
4. Il sensore esce con un **connettore a 3 fili** (rosso, nero, giallo). Collega ogni filo a un cavetto Dupont femmina, oppure tagli il connettore e usi direttamente i Dupont.
5. **Inserisci i cavetti sui pin:** rosso su **5V**, nero su **GND**, giallo su **GPIO2** (segnato "2" sulla scheda).
6. **Accendi con il cavo USB-C** e segui la parte software qui sotto. Soffiando dentro il sensore o aprendo un rubinetto vedrai salire i litri in Home Assistant.

---

## 🔌 Collegamenti

![Schema collegamenti](img/collegamenti.svg)

| Filo del sensore | Pin ESP32-C3 |
|---|---|
| 🔴 Rosso (+) | **5V** |
| ⚫ Nero (−) | **GND** |
| 🟡 Giallo (segnale) | **GPIO2** |

> 💡 **Partitore consigliato.** Alimentato a 5V, il sensore manda sul filo giallo impulsi a circa 5V, mentre i pin dell'ESP32-C3 lavorano a 3,3V. Molti lo collegano direttamente e funziona, ma per farlo durare di più metti una resistenza da **10 kΩ** tra filo giallo e GPIO2 e una da **20 kΩ** tra GPIO2 e GND.
>
> 💡 Il **GPIO2** viene letto anche all'accensione della scheda. Se ogni tanto non si avvia mentre scorre acqua, sposta il filo su **GPIO3** o **GPIO4** e cambia `number: GPIO2` nel codice.

---

## 📥 Parte 1: primo caricamento via USB

**Prima di iniziare:** usa **Google Chrome** (gestisce meglio la porta USB) e collega l'ESP32-C3 al computer.

1. In Home Assistant apri **ESPHome Builder**.
2. Clicca **+ Nuovo dispositivo** → **Crea nuovo progetto**.
3. Scegli la famiglia **ESP32-C3** → **ESP32-C3 SUPER MINI** → **Seleziona**.
4. Dai un nome al dispositivo, ad esempio `contatore-acqua`.
5. Clicca **Salva** e poi **Installa** → **Collega a questo computer**.
6. Aspetta la fine della compilazione, poi **Apri programmatore USB** → **Connetti** → scegli la porta USB → **Installa**.

> 🔑 Prima di sostituire il codice nella Parte 2, apri il file appena creato e **copia la riga `key:` sotto `api: encryption:`**. Ti servirà alla fine per collegarlo a Home Assistant.

> ⚠️ **Non mollare!** Con queste schedine capita spesso che il primo caricamento via USB dia errore. È normale: stacca il cavo, aspetta 5–10 secondi, ricollegalo e riprova. Di solito al secondo o terzo tentativo va.

---

## ⚙️ Parte 2: codice definitivo

### 2.1 Inserisci il Wi-Fi nei "secrets"
In ESPHome Builder clicca **SECRETS** in alto a destra e controlla che ci siano queste righe con i tuoi dati:

```yaml
wifi_ssid: "NomeDellaTuaWiFi"
wifi_password: "PasswordDellaTuaWiFi"
ap_password: "unaPasswordDiEmergenza"
```

Così la password del Wi-Fi non sta mai dentro il codice, e puoi condividerlo senza rischi.

### 2.2 Incolla il codice
1. Sul dispositivo appena creato clicca **Modifica**.
2. Sostituisci tutto con il contenuto di **[contatore-acqua.yaml](./contatore-acqua.yaml)**.
3. Rimetti la chiave API che avevi copiato:
   ```yaml
   api:
     encryption:
       key: "LA-TUA-CHIAVE"
   ```
4. Clicca **Salva** → **Installa** → **In modalità wireless**.

---

## 🏠 Parte 3: aggiungerlo a Home Assistant
1. **Impostazioni → Dispositivi e servizi**.
2. Il contatore compare da solo sotto **Rilevati**: clicca **Configura**.
3. Incolla la **chiave API** → **Invia** → **Fine**.

---

## 🎯 Taratura (importante)
Ogni impianto è diverso (pressione, diametro dei tubi, modello del sensore). I numeri nel codice sono **tarati sul mio impianto**: sul tuo potrebbero sbagliare di qualche litro. Si sistema in 5 minuti.

In cima a `contatore-acqua.yaml` ci sono **gli unici due valori da toccare**:

```yaml
substitutions:
  divisore_portata: "800.0"   # portata istantanea L/min (valore di fabbrica ~396)
  fattore_litri: "2.7"        # correzione dei litri totali
```

**Prova del secchio:**
1. Annota il valore di **Acqua in litri**.
2. Riempi un secchio da **10 litri** (o una tanica di misura nota).
3. Guarda di quanto è salito **Acqua in litri**.
4. Calcola il nuovo fattore:

   `nuovo fattore_litri = fattore_litri attuale × litri reali ÷ litri segnati`

   *Esempio:* segna 8 litri invece di 10 → `2.7 × 10 ÷ 8 = 3.375`
5. Scrivi il nuovo valore, **Salva → Installa**, e ripeti la prova finché torna.

I m³ usano lo stesso fattore, quindi si sistemano da soli.

---

## ⚡ Dashboard Energia → Acqua
1. **Impostazioni → Dashboard → Energia**.
2. Nella sezione **Consumo d'acqua** clicca **Aggiungi fonte d'acqua**.
3. Scegli **Acqua in litri** (oppure **Acqua in m³**) e, se vuoi, inserisci il prezzo al m³ della tua bolletta.

Dopo un'ora o due compaiono i primi grafici.

---

## ❓ Problemi frequenti

**Non trovo la scheda nella porta USB.** Prova un altro cavo, perché molti cavi USB-C caricano soltanto. Usa Chrome. Tieni premuto il tasto **BOOT** mentre colleghi il cavo.

**Il contatore resta a zero.** Controlla il filo giallo sul GPIO2 e la freccia del flusso sul sensore. Con poca acqua (sotto 1 L/min) il sensore non gira.

**I litri non coincidono con il contatore dell'acqua.** Fai la [taratura](#-taratura-importante).

**Dopo un riavvio il totale riparte da zero.** In Home Assistant non è un problema, perché le statistiche continuano a sommarsi. Il codice salva comunque il totale (`restore: true`).

---

## 🔗 Altri progetti
- ⏰ **[Ulanzi TC001 / AWTRIX NG + Home Assistant](https://github.com/ladysman183/ulanzi-awtrix-ng-home-assistant)**: fotovoltaico, YouTube, TikTok, meteo e altro sull'orologio LED
- 🗑️ **[Card Raccolta Differenziata](https://github.com/ladysman183/ha-card-spazzatura)**: cosa buttare domani, con notifica serale
- 🌡️ **[Card temperature di casa](https://github.com/ladysman183/ha-card-temperature)**: tutte le temperature di casa in un pulsante animato, 4 stili
- 📬 **[Cassetta della posta smart](https://github.com/ladysman183/ha-card-posta)**: sai subito quando arriva la posta

---

## 🇬🇧 English summary
DIY smart water meter for Home Assistant: an ESP32-C3 Super Mini running ESPHome reads a G3/4" hall-effect flow sensor (YF-B5 type, 5V) on GPIO2. It gives instant flow (L/min), total litres and m³, ready for the Energy dashboard → Water. Wi-Fi credentials live in ESPHome `secrets`. Calibrate with the bucket test by changing `fattore_litri` (and `divisore_portata`) at the top of the YAML. A 10k/20k voltage divider on the signal wire is recommended.

---

💬 **Domande?** Apri una [Issue](https://github.com/ladysman183/contatore-acqua-smart/issues) oppure scrivimi su [TikTok](https://www.tiktok.com/@ladysman183) · [YouTube](https://www.youtube.com/@ladysman183) · [Tutti i link](https://linktr.ee/ladysman183)

📄 Licenza [MIT](./LICENSE): puoi usarlo, modificarlo e condividerlo liberamente.
