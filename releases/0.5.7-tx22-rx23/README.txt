# KIT-B10.1 /0.5.7-tx22-rx23 — μεταφορά CAN στην προσβάσιμη πλευρά

Μόνο για **ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x,32MB** με το
ξεχωριστό10.1-DSI-TOUCH-A. Δεν είναι αρχείο για LAFVIN ή S3/7″.

Η έκδοση αυτή διαφέρει από την0.5.6-sp60 μόνο ως προς το CAN pin mapping,
την αντίστοιχη εκτύπωσηGPIO και την έκδοση/οδηγίες. Κρατά τα ίδια γραφικά,
τον χρονισμό60%/SJW4 και τον ίδιο χειροκίνητο TP2/KWP reader.

## Ακριβείς συνδέσεις

Με όλες τις τροφοδοσίες κλειστές, αποσύνδεσε τηLAFVIN και χρησιμοποίησε το
ίδιο **TJA1051T/3 module με3–5V Vin/logic w/5V boost**:

| CAN module | P4 KIT-B |
| --- | --- |
| TX | **GPIO22**, επαφή με σήμανση22 |
| RX | **GPIO23**, επαφή με σήμανση23 |
| VCC | **3V3**, κοντά στα κουμπιά στη φωτογραφία |
| GND | **GND**, κοινή γείωση με τοCAN του οχήματος |
| SLNT | **GND** |

Οι22/23 είναι οι δύο διαδοχικές επαφές κοντά στην υποδοχήDISPLAY, στην
προσβάσιμη πλευρά που φωτογράφισε ο χρήστης στις29/11/2026.
Είναι σημάνσειςGPIO, όχι αριθμοί θέσεωνheader. Μην τις μπερδέψεις με
GPIO32/33 που επίσης φαίνονται χαμηλότερα στη φωτογραφία.
Μη χρησιμοποιήσεις5V/VBUS ήEN αντί3V3/GND. Δεν ενώνονταιTX καιRX μεταξύτους.

CANH/CANL παραμένουν στο ίδιο επιβεβαιωμένο powertrainCAN. **TerminationOFF**
στο ήδη τερματισμένο δίκτυο. Δεν προσθέτουμε120Ω στο αυτοκίνητο.
Η0.5.6 χρησιμοποιείTX2/RX3· για22/23 χρειάζεται **αυτό το νέο0.5.7 BIN**.

## Έλεγχος διαθεσιμότητας των pins

Ο επίσημος BSP `waveshare/esp32_p4_platform2.0.1` χρησιμοποιείI2C7/8 για
οθόνη/αφή, audio9–13/53 και προαιρετικόSD39–44. Η ενεργή διαμόρφωσηC6 SDIO
χρησιμοποιεί14–19 καιreset54. ΗUART κονσόλα τηςP4 χρησιμοποιεί37/38.
Στον BSP και τη συγκεκριμένη εφαρμογή/SDK configuration δεν υπάρχει χρήση22/23.
Το επίσημο ESP-IDF5.5.3 `soc/esp32p4/include/soc/gpio_num.h` ορίζει και τις
δύο ως input/output. Η προαιρετική λειτουργίαEMAC του23 δεν ενεργοποιείται
από αυτή την εφαρμογή. Η φυσική έκθεση των22/23 επιβεβαιώνεται από τη φωτογραφία.

## Flash και πρώτη δοκιμή

1. CANH/CANL αποσυνδεδεμένα κατά τοflash.
2. https://espressif.github.io/esptool-js/ σεChrome/Edge, COM τηςP4.
3. **dash-kitb-usb.bin**, διεύθυνση **0x2000**, **Erase AllOFF**.
4. Με κλειστές τροφοδοσίες, σύνδεσε ξανά όπως στον παραπάνω πίνακα.
5. Άνοιξε οθόνη και διακόπτη αυτοκινήτου. Το καντράν ξεκινά μόνο σεlisten-only.
6. Έλεγξε ότι αυξάνεται τοRX. ΠροαιρετικάUSB115200, με γραμμή
   `SP=60% TSEG1=11 TSEG2=8 SJW=4 ... TX=22 RX=23 mode=LISTEN ONLY`.
7. Στη δεύτερη σελίδαENGINE DIAGNOSTICS πάτησεREAD ECUON, χωρίςAutel συνδεδεμένο.

Το merged USBimage γράφεται στο0x2000, όχι στο0x0 τηςLAFVIN.
Το dash-kitb-ota.bin είναι app-only και δεν αντικαθιστά το mergedimage στοflash.
Η εφαρμογή παραμένει στο0x20000 και διατηρείται η υπάρχουσα διάταξηOTA32MB/NVS.

## Λειτουργία

-500kbit/s, **SP60%/SJW4**, XTAL40MHz/BRP4, TSEG1=11/TSEG2=8, single sampling.
- Πρώτη σελίδα παθητική, χωρίςrequestsECU/boost στο παρασκήνιο.
- Στη δεύτερη σελίδα μόνο χειροκίνητοREAD ECUON ενεργοποιεί αναγνώσεις.
- Οι πέντε μετρήσεις παραμένουν115.4(boost barABS),106.1(υψηλήπίεση),
  103.1(χαμηλήπίεση),004.2(V) και031.1(λάμδα).
- Μέγιστο5block requests/s συνολικά, συν τα απαιτούμεναTP2ACK/keepalive
  μόνο κατά τη χειροκίνητη ενεργή συνεδρία.
- OFF, swipeέξω, settings/OTA σταματούν τις αναγνώσεις. Επιστροφή δεν τις ξαναρχίζει.
- Missing/stale τιμές παύλες. Κανέναsimulatedreading.
- Ίδια κανονικήCAN επαναμετάδοση με workerόριο50ms/TEC96 και πραγματικό
  stop/uninstall σε αποτυχία, χωρίς αυτόματη επανεκκίνησηECU.
- Ταbuserrors προέρχονται από`twai_get_status_info`, όχι απόalertwakeups.

Η P4δεν μπορεί να αναπαραστήσει ακριβώς το56.25% τηςLAFVIN, λόγω40MHz,
άρτιουBRP καιTSEG2≤8. Το60%/SJW4 είναι το πλησιέστερο έγκυρο και ήταν
επίσης καθαρό στον σύντομοLAFVIN sweep. Χρειάζεται φυσικός έλεγχος στηνP4.
Η γνωστή αναλαμπήWi-Fi παραμένει ανεπίλυτη· το πρώτο τεστ αφοράCAN/READ μεWi-Fiκλειστό.

## Build

ΜεESP-IDF5.5.3 από`firmware/kitb`:

```sh
DASH_FIRMWARE_VERSION=0.5.7-tx22-rx23 idf.py -B ../../build/kitb-ota \
  -DSDKCONFIG="$PWD/../../build/kitb-gpio22-sdkconfig" \
  '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23' build
```

Ξεχωριστό immutableUSBtrial. Δεν αλλάζει το σταθερόOTA κανάλι ή τα προηγούμεναBIN.


Copyright (c) 2020, Comma.ai, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


Protocol and numeric formula references. The bounded C++ implementation is written for this project.

Reference: https://github.com/I-CAN-hack/pq-flasher/tree/95d283075714c9476cacc6ef041fd810abc86f8a

MIT License

Copyright (c) 2021 Willem Melching

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


Reference: https://github.com/gmenounos/kw1281test/tree/6b3567f68db5aa8ce205d43694ad5decf3db787d

MIT License

Copyright © 2021 Greg Menounos

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Reference: https://github.com/fazyamir/KLineScan/tree/251490c6ac425055eb323c2446c4722b00ecc184

MIT License

Copyright (c) 2026 fazyamir

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

