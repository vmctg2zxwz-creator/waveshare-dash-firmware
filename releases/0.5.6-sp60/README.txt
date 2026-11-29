# KIT-B10.1 /0.5.6-sp60 — μεταφορά της βάσης LAFVIN

Για **ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x,32MB** και το ξεχωριστό
**10.1-DSI-TOUCH-A**. Όχι LAFVIN, όχι S3/7″ και όχι all-in-one10.1.

## Συνδέσεις ίδιου CAN module

Με όλες τις τροφοδοσίες κλειστές, αποσύνδεσε τη LAFVIN και σύνδεσε το
**TJA1051T/3 module με3–5V Vin/logic w/5V boost** στην P4:

| Module | P4 KIT-B |
| --- | --- |
| VCC | **3V3** |
| GND | **GND**, κοινό με το CAN του οχήματος |
| TX | **GPIO2 / IO2** |
| RX | **GPIO3 / IO3** |
| SLNT | **GND** |
| CANH | ίδιο επιβεβαιωμένο powertrainCANH |
| CANL | ίδιο επιβεβαιωμένο powertrainCANL |

**TerminationOFF** στο ήδη τερματισμένο δίκτυο. Δεν προσθέτουμε120Ω στο όχημα.
Δεν κρατάμε τις συνδέσεις GPIO25/26 της LAFVIN. Δεν συνδέουμε TX/RX στα UART
TX/RX της P4. Τα2/3 είναι GPIO, όχι αριθμοί φυσικών θέσεων header.
Το mapping2/3 έχει ήδη αντιστοιχιστεί με τη φωτογραφία/επίσημο pinout της
συγκεκριμένης P4 στην προηγούμενη εγκατάσταση· δεν χρησιμοποιείται BSP της S3.

## Εγκατάσταση

1. CANH/CANL αποσυνδεδεμένα κατά το flash. Χρησιμοποίησε την USB UART τηςP4.
2. Chrome/Edge: https://espressif.github.io/esptool-js/.
3. **dash-kitb-usb.bin**, διεύθυνση **0x2000**, **Erase AllOFF**.
4. Με όλες τις τροφοδοσίες κλειστές σύνδεσε ξανά το module όπως παραπάνω.
5. Άνοιξε την οθόνη και τον διακόπτη αυτοκινήτου. Αρχικά θα είναι listen-only.
6. Έλεγξε ότι αυξάνεται τοRX και βλέπεις τις διαθέσιμεςRPM/νερό/IAT/ταχύτητα.
7. Στη δεύτερη σελίδα ENGINE DIAGNOSTICS πάτησε **READ ECUON**, χωρίς Autel συνδεδεμένο.

Το συγχωνευμένο USB αρχείο έχει offset0x2000· **το0x0 της LAFVIN δεν ισχύει**.
Το app-only dash-kitb-ota.bin δεν γράφεται στη θέση του συγχωνευμένου USB image.
Η εφαρμογή έχει offset0x20000 και διατηρεί την υπάρχουσα διάταξηOTA32MB.
Η εγκατάσταση διατηρεί τοNVS. Το συνηθισμένο σταθερό OTA κανάλι παραμένει0.5.1-passive65.

## Συμπεριφορά και χρονισμός

- Πρώτη σελίδα: μόνο παθητική λήψη. Χωρίς αυτόματες ερωτήσεις boost/ECU.
- Δεύτερη σελίδα: επίσκεψη μεREAD OFF. Μόνο χειροκίνητοON ενεργοποιεί τη συνεδρία.
- Διαβάζονται μόνο115.4(boost barABS),106.1(υψηλή),103.1(χαμηλή),004.2(V),031.1(λ).
- Μέγιστο5 block requests/s συνολικά, ένα block κάθε200ms. TP2ACK/keepalive
  προστίθενται όταν απαιτούνται από τη χειροκίνητη ενεργή συνεδρία.
- OFF, έξοδος, settings/OTA σταματούν τις αναγνώσεις. Επιστροφή δεν τις επανεκκινεί.
- Missing/stale τιμές παραμένουν παύλες· κανένα simulated reading.
- Δεν περιλαμβάνονται GPIObench, ECC/RMT traces, CAN/AUTEL σελίδα ή νέα γραφικά.

Η επιτυχημένη πηγή του χρήστη είχε80MHz/BRP10,16TQ, SP56.25%,SJW4
και NORMAL mode χωρίςsingle-shot. Έστελνε μόνο channel setup0x200 κάθε2s,
όχι πλήρεις αναγνώσεις τωνblocks. Η0.5.6 κρατά το ίδιο setup και τον υφιστάμενο
Autel-επιβεβαιωμένο TP2/KWP reader με διαπραγματευόμενο TXID.

Το αρχικό αρχείο του χρήστη διατηρείται αμετάβλητο ως
`firmware/kitb/reference/lafvin-v3-sp56-original.c`, SHA256
`8b368d1588b12b0424f8bfbb580e02c912da2bf1cf22573a371fbb5faaca7007`.
Δεν μεταγλωττίζεται στο P4 project. ΤοZIP του χρήστη είχε ταυτόσημοmain.c.

**Ο χρονισμός δεν αντιγράφεται αριθμητικά από διαφορετικό chip.** Ο P4 TWAI
στοESP-IDF5.5.3 υποστηρίζει XTAL40MHz, άρτιοBRP και TSEG2≤8.
Το56.25% απαιτεί16TQ και BRP5, που είναι μη έγκυρο. Το55% με20TQ θα απαιτούσε
TSEG2=9, επίσης μη έγκυρο. Επιλέγεται το πλησιέστερο επιτρεπτό **SP60%,SJW4**:
40MHz/BRP4=10MHz, TSEG1=11/TSEG2=8,20TQ,500kbit/s.
TQ100ns και SJW400ns, αντί125ns και500ns στηLAFVIN.
Το60%/SJW4 είχε μηδενικά errors στο σύντομο sweep του χρήστη.

Πηγή περιορισμών:
ESP-IDF5.5.3 `soc/esp32p4/include/soc/clk_tree_defs.h`,
`hal/esp32p4/include/hal/twai_ll.h` και
`soc/esp32p4/register/hw_ver3/soc/twai_reg.h`.

## Εκπομπή και πραγματικό σταμάτημα

Η χειροκίνητη ενεργή συνεδρία χρησιμοποιεί NORMAL CAN επαναμεταδόσεις,
όπως η λειτουργική βάση τηςLAFVIN. Ο worker παρακολουθεί κάθε pending frame:
αν δεν ολοκληρωθεί σε50ms ή TEC≥96, καταγράφει τοσφάλμα και κάνει
**twai_stop/uninstall**, ακυρώνοντας την εκκρεμή εκπομπή. Μετά επιστρέφει
σε listen-only χωρίς νέα ενεργή προσπάθεια μέχρι χειροκίνητοREAD ON.
Το όριο είναι όριο συνεργατικού worker, όχι εγγύηση ακριβούς hardware deadline
σε αυθαίρετη ISR υπερφόρτωση. WireTX failure/bus-off/υπερβολικά errors επίσης
σταματούν τη συνεδρία. Δεν μπαίνει disconnect frame πίσω από εκκρεμή/αποτυχημένηεκπομπή.
Όταν η συνεδρία μπορεί να κλείσει καθαρά, χρησιμοποιείται bounded best-effortA8.

Ταbus errors προέρχονται από το πραγματικό `twai_get_status_info().bus_error_count`,
όχι από πλήθος ξυπνημάτων τουalert task όπως στο αρχείο του χρήστη.
Οι μετρητές διατηρούνται αθροιστικά κατά τις αλλαγές passive/normal mode.

## Επαλήθευση και όρια

Η λειτουργική LAFVIN παρέχει σημείο σύγκρισης για module/καλωδίωση και αρχικόsetup.
Δεν αποδεικνύει ότι το P4 έχει ήδη ελεγχθεί με ενεργά γραφικά ή πλήρες KWP.
Η γνωστή αναλαμπή κατά την ενεργοποίησηWi-Fi παραμένει ανεπίλυτη.
Στο πρώτο φυσικό τεστ εξετάζονταιCAN/RX/READ ECU μεWi-Fi κλειστό.

Host tests του πραγματικού worker ελέγχουν επιτυχημένη πλήρη συνεδρία με
τις καταγεγραμμένες τιμέςAutel, manual gating, page exit, αρνητικές απαντήσεις,
timeout, wirefailure, υπερβολικάerrors, pause/OTA και φυσικό stop pendingTX
σε50ms/TEC96/OFF. Ελέγχεται επίσης επιτυχής αποκατάσταση μετά από προσωρινό
σφάλμα χωρίς άμεσο τερματισμό της συνεδρίας. Δεν υποκαθιστούν φυσική δοκιμή.

Build μεESP-IDF5.5.3, επίσημοBSP waveshare/esp32_p4_platform2.0.1,
LVGL9.6.0~1 και υπάρχονJD9365/GT911 landscape1280×800:

```sh
DASH_FIRMWARE_VERSION=0.5.6-sp60 idf.py -B ../../build/kitb-ota \
  -DSDKCONFIG="$PWD/../../build/kitb-lafvin-sdkconfig" \
  '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.lafvin_transfer' build
```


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

