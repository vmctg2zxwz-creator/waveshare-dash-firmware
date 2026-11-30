# KIT-B 0.5.15-diagnostics — διορθώσεις από πραγματικές καταγραφές Autel

Βάση είναι ακριβώς το ZIP0.5.14-clear-boot-source του χρήστη. Για Waveshare ESP32-P4-WIFI6-KIT-B / ESP32-P4-WIFI6-M rev3.x,32 MB, με ξεχωριστή 10.1-DSI-TOUCH-A. Δεν είναι αρχείο LAFVIN ή S3.

## Εγκατάσταση

**dash-kitb-usb.bin → 0x2000, Erase All OFF, Program και RESET.**

Είναι πλήρες merged αρχείο με bootloader/partitions/αρχική επιλογή OTA/app. Δεν χρησιμοποιούμε το προηγούμενο appslots αρχείο του sniffer. Το πλήρες image επαναφέρει NVS μέσα στο εύρος εγγραφής, οπότε μπορεί να απαιτηθεί νέα καταχώριση Wi-Fi/φωτεινότητας. Η βαθμονόμηση βενζίνης της 0.5.14 είναι σταθερά μέσα στον κώδικα και διατηρείται. Φύλαξε το προηγούμενο USB BIN0.5.14 για επιστροφή.

Δεν αλλάζει καλωδίωση. CAN TX22/RX23,500 kbit/s, SP60%/SJW4, XTAL40 MHz/BRP4, TSEG1=11/TSEG2=8, single sampling. Ίδια φυσική βάση TJA1051 και termination OFF. Ίδιος πίνακας φλοτέρ ADC20 (0 L=744 mV έως 47 L=2856 mV), ίδιες είσοδοι/φίλτρα, ίδια φωτογραφία εκκίνησης και βασικά γραφικά.

## READ FAULT / σελίδα 4

Πραγματικό αίτημα Autel **18 00 FF 00**, αντί 18 02 FF 00 που απέρριπτε η ECU με NRC12. Απάντηση 58/count/εγγραφές 3 bytes. Οι κωδικοί αποκωδικοποιούνται ως SAE P/C/B/U και εμφανίζεται το πραγματικό status byte. Δεν μετατρέπονται αυθαίρετα σε πενταψήφιους αριθμούς VAG.

Το πραγματικό log είχε 4 ίδιες απαντήσεις με P2127, P0238, U0151, U0155, U0164, ταυτοποιημένους και στο Autel από τον χρήστη. Ο αριθμός εγγραφών πρέπει να συμφωνεί ακριβώς με το μήκος. Ελλιπής απάντηση εμφανίζεται ως σφάλμα και σταματά την ανάγνωση, όχι ως «καμία βλάβη».

## CLEAR

Δύο πατήματα CLEAR εντός 4 s, με ενεργό READ στη σελίδα βλαβών. Μία εντολή 14 FF00 ανά ρητό αίτημα. Η ECU μπορεί πρώτα να απαντήσει 7F1478 (σε εξέλιξη) με το πραγματικά καταγεγραμμένο ειδικό TP2 header80 03. Ο κώδικας αναγνωρίζει μόνο αυτό το περιορισμένο σχήμα, κρατά ACK/sequence και περιμένει έως συνολικά 3 s από την αίτηση για 54 FF00. Δεν αυξάνεται το buffer και δεν παρακάμπτονται αυθαίρετα υψηλά bits άλλων headers.

Στο Autel η τελική επιβεβαίωση ήρθε σε 819 ms και ακολούθησε αυτόματα READ. Το νέο firmware κάνει επίσης επανέλεγχο μετά τη θετική επιβεβαίωση. Δεν επαναλαμβάνει αυτόματα CLEAR σε timeout ή άρνηση. Έξοδος σελίδας/READ OFF ακυρώνει μελλοντικό ή οπλισμένο αίτημα, χωρίς να ανακαλεί διαγραφή που έχει ήδη σταλεί στην ECU.

## Σελίδα 3 / misfire και knock

-014.3: σύνολο misfire. 014.4: αναγνώριση·25 00 68 σημαίνει Disabled, επιβεβαιωμένο από τον χρήστη στο Autel. Άλλοι μη επιβεβαιωμένοι αριθμητικοί κωδικοί παραμένουν raw/unknown.
-015.1/2/3: μετρητές κυλίνδρων 1/2/3. 016.1: κύλινδρος 4.
-020.1/2/3/4: καθυστέρηση ανάφλεξης. Προστέθηκε η πραγματική φόρμουλα 0x22: (B−128)×A×0,01. Στα logs τα 22 4B80 δίνουν 0,0° και στους 4 κυλίνδρους.
-Οι counters δέχονται μόνο μονάδα count και το knock μόνο γωνία. Μη συμβατή τιμή εμφανίζεται ως --, με raw φόρμουλα στη γραμμή ελέγχου.
-Οι πλήρεις πραγματικές απαντήσεις 26 bytes/8 slots διατηρούνται. Απαντήσεις πάνω από 32 bytes απορρίπτονται με σαφές σφάλμα, χωρίς ανάγνωση έξω από το buffer.

**Η ομάδα 091 δεν προστίθεται**, σύμφωνα με την τελευταία οδηγία του χρήστη. Οι υπάρχουσες λειτουργίες FAN50/80, ψυκτικού και λαδιού παραμένουν όπως στην 0.5.14· δεν επαναπιστοποιούνται από αυτή την αλλαγή.

## Πάνω γωνίες / ορατότητα

Τίτλοι σελίδων 2/3/4 στοx112/y64 και READ στοx1088/y70, με κεφαλίδες/χειριστήρια μακριά από τις πάνω γωνίες που κρύβει το πλαστικό. Οι κάρτες μετακινήθηκαν ελαφρά ώστε να μη συμπίπτουν με τις κεφαλίδες. Στο καντράν οι πάνω ετικέτες επανατοποθετούνται προς τα μέσα· οι βελόνες, οι τιμές και η γεωμετρία των οργάνων παραμένουν ίδια. Μετακινήθηκαν επίσης τα πάνω CLOSE/BACK των ρυθμίσεων και του Wi-Fi. Η πραγματική ορατότητα κάτω από το πλαστικό χρειάζεται επιβεβαίωση στην τοποθετημένη οθόνη.

## Χειροκίνητη λειτουργία / όρια

Αρχικά μόνο ακρόαση CAN. READ μόνο στη σελίδα που το ενεργοποιεί ο χρήστης. Η σελίδα 2 ζητά τις ίδιες 5 ομάδες, η σελίδα 3 μόνο 014/015/016/020, η σελίδα 4 μόνο μνήμη βλαβών. Έξοδος/ρυθμίσεις/παύση σταματούν το READ και δεν το ξανανοίγουν αυτόματα. Δεν υπάρχει background polling από το καντράν ή αυτόματη διαγραφή.

Τα logs των ομάδων είχαν 0 RPM: τεκμηριώνουν μορφή μηνυμάτων και στατικές ενδείξεις, όχι δυναμική λειτουργία misfire/knock με τον κινητήρα σε λειτουργία. Το νέο BIN δεν έχει ακόμη δοκιμαστεί φυσικά στο αυτοκίνητο. Το γνωστό πρόβλημα Wi-Fi δεν δηλώνεται λυμένο.

## Build / έλεγχοι

ESP-IDF5.5.3, BSP2.0.1, LVGL9.6.0~1. Defaults: sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23. DASH_FIRMWARE_VERSION=0.5.15-diagnostics. Συσκευασία: scripts/package_kitb_diagnostics15.py.

Host έλεγχοι πραγματικών captures για READ/CLEAR, tagged pending, τελική επιβεβαίωση, προθεσμίες, καμία αυτόματη επανάληψη CLEAR, απόρριψη malformed/oversized δεδομένων, SAE κωδικούς και σωστές ομάδες. Regression έλεγχοι worker GPIO22/23 και native LVGL έλεγχοι για πραγματικές τιμές, χειροκίνητα κουμπιά, disarm και περιθώρια οθόνης. Η διανομή γίνεται σε ξεχωριστό immutable releases/0.5.15-diagnostics· το stable OTA δεν αλλάζει.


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

