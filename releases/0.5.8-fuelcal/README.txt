# KIT-B 10.1 / 0.5.8-fuelcal — φλοτέρ και βαθμονόμηση λίτρων

Για ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x, 32 MB, με το ξεχωριστό 10.1-DSI-TOUCH-A. Διατηρεί τη λειτουργία της 0.5.7: CAN TX22/RX23, 500 kbit/s, SP60%/SJW4 και χειροκίνητο READ ECU. Δεν προστίθενται CAN requests για τη βενζίνη.

## Μετρήσεις του χρήστη

Τα καλώδια έχουν αντικατασταθεί: χρησιμοποιούμε μόνο αριθμούς της φίσας J538/T10.

| Ζεύγος | Αντίσταση |
| --- | --- |
| T10/8–T10/4 | 349,2 Ω |
| T10/8–T10/5 | 114,8 Ω |
| T10/4–T10/5 | 237,8 Ω |

Και τα τρία προς σασί έδειξαν OL στις συνθήκες της μέτρησης. Οι τιμές συμφωνούν με ποτενσιόμετρο περίπου 350 Ω: 4/8 άκρα, 5 κινητή επαφή. Με 3V3 → 988 Ω → T10/4 και T10/8 στο κοινό GND, μετρήθηκαν T10/4 = 0,872 V και T10/5 = 0,2826 V, ως προς T10/8. Αυτή η ένδειξη δεν αποδεικνύει συγκεκριμένα λίτρα ή ποσοστό βενζίνης.

## Υλικά και συνδέσεις

Διατηρείται η υπάρχουσα αντίσταση 988 Ω. Πρόσθεσε **2 × 1 kΩ, 2 × 1 MΩ και 2 × 100 nF (104)**, με τους πυκνωτές κεραμικούς χωρίς πολικότητα. Αντιστάσεις 1/4 W επαρκούν.

Με την οθόνη σβηστή, σύνδεσε:

```text
P4 3V3 ---- 988 Ω ---- J538 T10/4 ---- 1 kΩ ---- GPIO21 (αναφορά)
P4 GND -------------- J538 T10/8
                      J538 T10/5 ---- 1 kΩ ---- GPIO20 (σήμα)

Σε ΚΑΘΕ είσοδο GPIO20 και GPIO21, μετά την αντίσταση 1 kΩ:
  GPIO ---- 100 nF ---- GND
  GPIO ---- 1 MΩ ----- 3V3
```

Η κοινή γείωση P4/TJA/σασί παραμένει, όπως και η κοινή γραμμή 3V3. Η 988 Ω παραμένει στη διαδρομή 3V3 → T10/4. Οι δύο νέες 1 kΩ μπαίνουν σε σειρά με τις εισόδους. Οι 1 MΩ πολώνουν κάθε είσοδο προς 3V3 ώστε η αποσύνδεση να μην αφήνει τυχαία ή παλιά τιμή. Οι 100 nF συνδέονται κοντά στην P4.

Το κύκλωμα αφορά μόνο το μετρημένο παθητικό σήμα 0–περίπου 1 V. Δεν είναι είσοδος 12 V και δεν πιστοποιεί προστασία από κάθε automotive παλμό ή ανίχνευση κάθε βραχυκυκλώματος.

Το GPIO20 είναι ADC1/channel4 και το GPIO21 ADC1/channel5, σύμφωνα με το επίσημο ESP-IDF 5.5.3, `soc/esp32p4/include/soc/adc_channel.h`. Ο BSP 2.0.1, το C6 SDIO και η εφαρμογή δεν χρησιμοποιούν 20/21. Το CAN παραμένει στα 22/23.

## Εγκατάσταση και πρώτος έλεγχος

1. Στο https://espressif.github.io/esptool-js/ διάλεξε την COM της P4.
2. Γράψε **dash-kitb-usb.bin στο 0x2000**, με **Erase All OFF** και CANH/CANL αποσυνδεδεμένα κατά το flash.
3. Το NVS και η διάταξη OTA 32 MB διατηρούνται. Το app-only OTA BIN δεν αντικαθιστά το merged USB image.
4. Άνοιξε το συρόμενο **SETTINGS → FUEL CALIBRATION**. Δεν χρειάζεται Wi-Fi. Το άνοιγμα των ρυθμίσεων σταματά το READ ECU.
5. Περίμενε ένδειξη περίπου **Sender 0,28 V / Reference 0,87 V** και μετά **STABLE**. Μικρή διαφορά από το πολύμετρο είναι αναμενόμενη λόγω της νέας φόρτισης εισόδου και της ADC βαθμονόμησης. Αισθητή διαφορά χρειάζεται έλεγχο σύνδεσης πριν αποθηκεύσουμε λίτρα.

Η αναφορά ελέγχεται στα 500–1300 mV και το σήμα εντός της αναφοράς, με μικρό περιθώριο. Αποτυχία ADC, κορεσμός ή άκυρη αναφορά ακυρώνουν την ένδειξη. Χρησιμοποιούνται εργοστασιακή ADC βαθμονόμηση, 16 δείγματα ανά είσοδο κάθε 100 ms και κυλιόμενο παράθυρο 30 μετρήσεων. Το STABLE απαιτεί περίπου 3 δευτερόλεπτα μικρής μεταβολής. Η αναλογία σήματος/αναφοράς μειώνει την επίδραση μικρών μεταβολών της τροφοδοσίας· δεν είναι ποσοστό ρεζερβουάρ.

## Βαθμονόμηση ανά 5 λίτρα

Κάνουμε τη βαθμονόμηση με το αυτοκίνητο ακίνητο σε επίπεδο έδαφος και τον κινητήρα σβηστό, ώστε η ποσότητα να μην αλλάζει κατά την αποθήκευση.

1. Ξεκίνα από **πραγματικά γνωστό άδειο ρεζερβουάρ, 0 L**. Τα 0,2826 V δεν αποδεικνύουν ότι είναι άδειο. Χωρίς γνωστό μηδέν κάνουμε μόνο έλεγχο σήματος.
2. Περίμενε STABLE, επίλεξε την επιβεβαίωση EMPTY και πάτησε **START: SAVE EMPTY (0 L)**. Αντικαθιστά την προηγούμενη βαθμονόμηση μόνο μετά τη ρητή επιβεβαίωση.
3. Πρόσθεσε μετρημένα 5 L, περίμενε να σταθεροποιηθούν καύσιμο και ένδειξη, έλεγξε ότι το Target είναι 5 L και πάτησε **CAPTURE TARGET LITRES**.
4. Περίμενε να τελειώσει το Saving. Συνέχισε στα 10, 15, 20… L. Με επιτυχημένη αποθήκευση, το Target αυξάνεται αυτόματα κατά 5 L. Τα ±5 L και ±0,5 L επιτρέπουν διόρθωση της γνωστής συνολικής ποσότητας.
5. Το **UNDO LAST POINT** αφαιρεί το τελευταίο σημείο ημιτελούς πίνακα.
6. Όταν το πραγματικό γεμάτο έχει καταγραφεί ως τελευταίο σημείο, επίλεξε FULL και πάτησε **FINISH / USE TABLE**. Η χωρητικότητα προκύπτει από αυτό το σημείο, χωρίς υπόθεση για 55 L ή άλλη ποσότητα.

Κάθε σημείο αποθηκεύεται στο NVS. Μετά από επανεκκίνηση συνεχίζεις από το τελευταίο αποθηκευμένο σημείο, χωρίς νέο START EMPTY. Η ολοκλήρωση απαιτεί τουλάχιστον δύο σημεία, επιβεβαίωση FULL και σήμα κοντά στο τελευταίο αποθηκευμένο. Μέχρι τότε ο δείκτης FUEL μένει **--%**.

Δεν γίνονται δεκτά ίδια/φθίνοντα λίτρα, ανεπαρκής μεταβολή ή αντιστροφή φοράς σήματος κατά την προσθήκη καυσίμου. Αν το φλοτέρ δεν κινηθεί στα πρώτα 5 L, πρόσθεσε γνωστή ποσότητα και διόρθωσε το Target πριν δοκιμάσεις ξανά. Στη νεκρή περιοχή του φλοτέρ δεν υπάρχει μοναδική αντιστοίχιση και δεν υποσχόμαστε ακρίβεια λίτρων.

Ο τελικός δείκτης χρησιμοποιεί τμηματική γραμμική παρεμβολή ανάμεσα στα πραγματικά σημεία και υποστηρίζει και τις δύο φορές του φλοτέρ. Δεν υποθέτει γραμμικό ρεζερβουάρ. Παλιά/άκυρα σήματα και ελλιπής ή χαλασμένη βαθμονόμηση εμφανίζουν παύλες.

## Έλεγχοι και όρια

Οι αντιστάσεις και οι αρχικές τάσεις επιβεβαιώθηκαν με πολύμετρο από τον χρήστη. Η νέα ADC ανάγνωση και η βαθμονόμηση λίτρων χρειάζονται φυσική δοκιμή στην P4. Χρονισμός CAN, READ ECU και τα πέντε διαγνωστικά blocks παραμένουν όπως στην 0.5.7. Το γνωστό πρόβλημα Wi-Fi παραμένει ανοικτό· η νέα σελίδα δεν ξεκινά Wi-Fi.

Οι έλεγχοι λογισμικού καλύπτουν μη γραμμική/αντίστροφη καμπύλη, εγκυρότητα/σταθεροποίηση ADC, επαναφορά ημιτελούς πίνακα, αλλοιωμένα δεδομένα, αστοχίες ADC/NVS, διατήρηση της προηγούμενης καμπύλης σε αποτυχία αποθήκευσης και τις επιβεβαιώσεις EMPTY/FULL στη native LVGL σελίδα.

Build με ESP-IDF 5.5.3 από `firmware/kitb`:

```sh
DASH_FIRMWARE_VERSION=0.5.8-fuelcal idf.py -B ../../build/kitb-ota \
  -DSDKCONFIG="$PWD/../../build/kitb-fuel-sdkconfig" \
  '-DSDKCONFIG_DEFAULTS=sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23;sdkconfig.fuel' build
```

Ξεχωριστό immutable πακέτο. Το σταθερό OTA και όλα τα προηγούμενα BIN παραμένουν διαθέσιμα.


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

