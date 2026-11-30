# KIT-B 0.5.16-fan0 — συνεχές αίτημα 0%, κουμπιά 50/80

Βάση η 0.5.15-diagnostics, από το ακριβές ZIP0.5.14 του χρήστη. Διατηρούνται οι διορθώσεις READ/CLEAR/misfire/knock από τα logs, η φωτογραφία εκκίνησης, η βαθμονόμηση βενζίνης ADC20 και οι κεφαλίδες πιο μέσα από το πλαστικό. Δεν προστίθεται ομάδα091.

## Εγκατάσταση

**dash-kitb-usb.bin → 0x2000, Erase All OFF, Program και RESET.**

Πλήρες merged image για Waveshare ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x 32MB και ξεχωριστή 10.1-DSI-TOUCH-A. Δεν είναι LAFVIN/S3 ούτε appslots BIN. Το πλήρες image επαναφέρει NVS μέσα στο εύρος εγγραφής, οπότε μπορεί να απαιτηθεί νέα καταχώριση Wi-Fi/φωτεινότητας. Για επιστροφή χρησιμοποίησε το πλήρες USB BIN0.5.15 με τον ίδιο τρόπο.

Ίδια καλωδίωση: CAN TX22/RX23, 500kbit/s, SP60%/SJW4, XTAL40MHz/BRP4, TSEG1=11/TSEG2=8, single sampling. Ίδια πλακέτα TJA1051 με termination OFF.

## Τι αλλάζει

- Μετά την πρώτη έγκυρη λήψη CAN ξεκινά περιοδικό Klima_1 **0x5E0 κάθε200ms**. Το0% είναι πλέον πραγματικά σταλμένη τιμή, αντί να σημαίνει διακοπή αποστολής.
- Στη σελίδα3 FAN50/FAN80 επιλέγουν αίτημα50%/80%. Δεύτερο πάτημα του ίδιου κουμπιού, έξοδος από τη σελίδα, άνοιγμα ρυθμίσεων ή παρέλευση2λεπτών επιστρέφουν στο περιοδικό0%.
- Το0% συνεχίζεται στις άλλες σελίδες και μαζί με χειροκίνητο READ ECU. Δεν προστίθεται αυτόματο διαγνωστικό polling. READ ON μηδενίζει το θετικό αίτημα FAN. FAN50/80 σταματούν το READ.
- PAUSE CAN και OTA σταματούν όλες τις εκπομπές. Resume ξεκινά από0%, μετά από νέα λήψη. Χωρίς λήψη για πάνω από1s επιστρέφει σε listen-only μέχρι να εμφανιστεί ξανά CAN.
- Σφάλμα API/TX, bus-off ή εκκρεμής μετάδοση πάνω από50ms/TEC96 σταματά και απεγκαθιστά τον ελεγκτή για να ακυρωθούν οι επαναμεταδόσεις. Η παύση παραμένει μέχρι χειροκίνητο START CAN. Διατηρείται επίσης η προστασία υπερβολικού ρυθμού CAN errors.

Ίδιο αρχικό payload της0.5.14: `00 8C 28 00 00 XX 00 8C`, DLC8. Το byte5 γίνεται00/7D/C8 για0/50/80%, κλίμακα0,4% ανά μονάδα. Δεν άλλαξαν τα υπόλοιπα πεδία: συνθετική εξωτερική20°C, πίεση ψυκτικού8bar, συμπιεστής/αίτημα A/C off. Πρόκειται για δοκιμή προσομοίωσης μηνύματος κλιματισμού, όχι καταγεγραμμένη εντολή ελέγχου από Autel.

## Τι σημαίνουν οι ενδείξεις

`TX0% / TX50% / TX80%` είναι το αίτημα που στέλνει η οθόνη. `ECU n%` είναι το σήμα0x480/byte4 που αναφέρει η ECU, όχι μέτρηση στροφών βεντιλατέρ. `sN/fN` μετρά ολοκληρώσεις CAN/αποτυχίες μετάδοσης. Ολοκλήρωση CAN δεν αποδεικνύει αποδοχή της λειτουργίας από ECU. `TX WAIT` σημαίνει ότι περιμένει CAN, `TX PAUSED` ότι η εκπομπή έχει σταματήσει.

**Η πραγματική αποδοχή/λειτουργία FAN χρειάζεται δοκιμή στο αυτοκίνητο.** Με ECU κωδικοποιημένη χωρίς A/C μπορεί να αγνοείται το Klima_1. Η έκδοση δεν αλλάζει κωδικοποίηση, δεν επιβεβαιώνει το σωστό μήνυμα για αυτή την ECU και το0% δεν τεκμηριώνεται ως εντολή που καταργεί θερμική/διαγνωστική απαίτηση βεντιλατέρ. Αν παραμένει ίδιο το ECU%/βεντιλατέρ ενώ αλλάζει το TX%, χρειάζεται διερεύνηση αποδοχής, όχι αυθαίρετη αύξηση συχνότητας ή αλλαγή CAN IDs.

## Build / έλεγχοι

ESP-IDF5.5.3, BSP2.0.1, LVGL9.6.0~1, defaults `sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23`. Περιβάλλον `DASH_FIRMWARE_VERSION=0.5.16-fan0`, CMake `-DDASH_CLIMATE_EMULATION=ON`. Η επιλογή είναι private στον main component και defaultOFF για προηγούμενα profiles. Packager `scripts/package_kitb_fan16.py` ελέγχει ότι ο κώδικας μεταγλωττίστηκε με την επιλογή ενεργή και διατηρεί τους ελέγχους board/pins/partitions/εκδόσεων/εικόνων/checksums της0.5.15.

Actual-worker tests: απομονωμένος πάγκος χωρίς TX, επαναλαμβανόμενο0% στον καθορισμένο ρυθμό,50/80/0, έξοδος σελίδας, ταυτόχρονο χειροκίνητο READ, timeout2λεπτών, απώλεια λήψης, OTA/PAUSE, API/wire/retry/TEC/bus-off failures και επανεκκίνηση μόνο με START. Native LVGL tests ελέγχουν πραγματικά κουμπιά και ξεχωριστές ενδείξεις ECU/TX, μαζί με τα captures της0.5.15. Δεν υπάρχει νέα φυσική δοκιμή hardware/CAN και το γνωστό ζήτημα Wi-Fi δεν δηλώνεται λυμένο.

Ξεχωριστή immutable διανομή `releases/0.5.16-fan0`. Το stable OTA παραμένει αμετάβλητο.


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

