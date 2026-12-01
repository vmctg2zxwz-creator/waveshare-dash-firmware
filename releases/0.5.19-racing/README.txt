# KIT-B 0.5.19-racing

Εγκεκριμένες αλλαγές εμφάνισης/λειτουργίας στις σελίδες 1–3, με βάση την 0.5.18-fault-buttons. Ίδια πλακέτα ESP32-P4 rev3.x 32MB, οθόνη 10.1-DSI-TOUCH-A, GPIO TX22/RX23 και ADC20. Ίδιο CAN 500k, XTAL40MHz/BRP4, TSEG1=11/TSEG2=8, SP60%, SJW4, single sampling. Ίδια βαθμονόμηση φλοτέρ 0–47L, φωτογραφία εκκίνησης, Wi-Fi και προστασίες worker. Δεν προστίθεται ομάδα 091.

## Σελίδα 1

Διατηρείται το αρχικό φόντο, οι δύο στρογγυλοί δείκτες και το ύψος της επάνω μαύρης λωρίδας. Αφαιρούνται IBIZA/TRACK και CAN TEST. Δέκα μεγαλύτερα shift lights: τέσσερα πράσινα εξωτερικά, τέσσερα πορτοκαλί ενδιάμεσα, δύο κόκκινα στο κέντρο. Ανάβουν ανά συμμετρικό ζευγάρι στα 6000/6250/6500/6750/7000rpm. Στα 7150+ αναβοσβήνουν όλα μαζί. Παλιές/μη έγκυρες στροφές σβήνουν τις λυχνίες.

Η αρχική σελίδα ξεκινά αυτόματα request **μόνο ομάδων 115 και 004**, μετά από φρέσκο CAN. Το CAN REQUEST OFF σταματά αυτά τα αιτήματα χωρίς να σταματά την παθητική λήψη. Παραμένει OFF όταν πηγαίνεις σε άλλες σελίδες και επιστρέφεις, έως CAN REQUEST ON. Με επανεκκίνηση προεπιλογή ON. Οι σελίδες 2 και 3 διατηρούν τα δικά τους προφίλ. Μετά από σφάλμα/παύση/ρυθμίσεις δεν γίνεται ατέρμονη επανάληψη.

Boost = **115.4 − σταθερό 1,00bar**, όπως ζητήθηκε. Δεν γίνεται επιπλέον request BARO. Η μπάρα 0–2bar γεμίζει λευκά κουτάκια προς τα επάνω. Λεπτή κόκκινη γραμμή και αριθμός MAX κρατούν το ίδιο μέγιστο για 3s· νέο μεγαλύτερο μέγιστο επανεκκινεί τον χρόνο, μετά τα 3s ακολουθεί την τρέχουσα μέτρηση. Μόνο το MAX γράφεται αριθμητικά. Αρνητικές ή >2bar πραγματικές τιμές παραμένουν στον αριθμό, η μπάρα περιορίζεται στο εύρος της. Το MAX σβήνει σε μη έγκυρα/παλιά δεδομένα, OFF και έξοδο σελίδας.

Βενζίνη σε λίτρα, μπάρα ως ποσοστό των **47L** και διακριτικές γραμμές στο 1/4, 1/2, 3/4. Μπάρες πάχους 16px, κανονικά λευκές. Βενζίνη <8L κόκκινη. Νερό <80°C μπλε μπάρα και λευκό ENGINE COLD, >100°C κόκκινοι αριθμός/μπάρα, >108°C αναβόσβημα αριθμού και HIGH COOLANT TEMPERATURE. Εισαγωγή >65°C κόκκινοι αριθμός/μπάρα και HIGH INTAKE TEMPERATURE. Τα δύο μηνύματα μπορούν να εμφανίζονται μαζί. Τάση <13V κόκκινη.

Τιμόνι, κινητήρας και EPC μεταφέρονται κάτω. **Δεν έχει επιβεβαιωθεί η αντιστοίχιση των εργοστασιακών σημάτων στο συγκεκριμένο CAN**. Παραμένουν αχνά με WAITING FOR LAMP DATA, χωρίς να δηλώνεται ψευδώς «καμία βλάβη». Η υποδομή υποστηρίζει τιμόνι OFF/κίτρινο/κόκκινο και κινητήρα/EPC OFF/κίτρινο όταν επιβεβαιωθούν τα σήματα.

## Σελίδα 2

Racing κεφαλίδα/υποσέλιδο με διακριτική υφή carbon, πλάγια έντονη γραμματοσειρά, κόκκινες λεπτομέρειες και **KYRIAZIDIS 129 TEAM**. Τίτλος μετακινημένος λίγο δεξιά, AUTO READ λίγο αριστερά για το πλαστικό. CAN 500k / κατάσταση σύνδεσης πάνω από το υποσέλιδο.

Μεγάλο wideband λ αριστερά, κλίμακα **0,60–1,40**, 49 λυχνίες με αχνές ανενεργές σκιές. Σωρευτικό άναμμα: 0,85 όλα πράσινα και πρώτο κίτρινο· 1,00 όλα πράσινα/κίτρινα· πάνω από 1 σταδιακά κόκκινα. Πραγματικός αριθμός τριών δεκαδικών, χωρίς ψεύτικο μηδέν όταν λείπουν δεδομένα.

Τέσσερις κάρτες δεξιά: υψηλή, χαμηλή πίεση, boost **bar ABS** και τάση. Χαμηλή <4,5bar και τάση <13V κοκκινίζουν αριθμό/μπάρα. Τα εύρη των γραφικών είναι 0–150bar υψηλή, 0–8bar χαμηλή, 0–3bar ABS boost, 0–16V τάση: είναι όρια απεικόνισης, όχι εργοστασιακά όρια λειτουργίας. Οι αριθμοί δεν περικόπτονται.

**Η ζητούμενη υψηλή πίεση δεν έχει ταυτοποιηθεί.** Δεν μαντεύεται ομάδα ή τύπος. TARGET/DELTA μένουν `--`, χωρίς συναγερμό σύγκρισης. Υπάρχει διαδρομή εμφάνισης target/διαφοράς/δείκτη και κόκκινο όταν actual < target−10bar, έτοιμη για επιβεβαιωμένο producer. Η 106.1 παραμένει η επιβεβαιωμένη πραγματική πίεση. Τα υπόλοιπα προφίλ/τύποι διατηρούνται.

## Σελίδα 3 / βλάβες / FAN

Η τρίτη σελίδα κρατά τις οκτώ κάρτες και τις επιβεβαιωμένες ομάδες 014/015/016/020. Αφαιρείται ο επάνω τίτλος MISFIRE/KNOCK. Οι χειρισμοί FAN/0%/AUTO READ συγκεντρώνονται προς το κέντρο. Επάνω κόκκινες γραμμές/λοξές λεπτομέρειες ξεκινούν περίπου 140px από κάθε άκρη. Ίδιο υποσέλιδο με τη σελίδα 2. Τα raw/debug στοιχεία κρύβονται από την κύρια ροή.

Η τέταρτη σελίδα κρατά τα **ξεχωριστά READ και CLEAR** της 0.5.18: μία ανάγνωση ανά πάτημα, CLEAR με δύο πατήματα εντός4s και επανέλεγχος μόνο μετά από θετική απάντηση διαγραφής. Δεν ξεκινά αυτόματη ανάγνωση βλαβών κατά την είσοδο. Οι έλεγχοι σφαλμάτων, ACK, ορίων και ακύρωσης παραμένουν.

Ο FAN κρατά την περιοδική εντολή 0%, τον slider0–100%, ανώτατο ρυθμό5frames/s και την επιστροφή0% σε έξοδο/ρυθμίσεις/όριο2min. Η αποδοχή της εντολής από ECU και το γνωστό ζήτημα Wi-Fi δεν δηλώνονται λυμένα.

## Update και έλεγχοι

Wi-Fi/hotspot με internet → **CHECK UPDATE → 0.5.19-racing → UPDATE**. Εναλλακτικά OTA αρχείο `dash-kitb-ota.bin` στο `http://192.168.4.1`. Για πλήρες USB image: `dash-kitb-usb.bin` στη **0x2000, Erase All OFF**, μετά RESET. Το USB image επαναφέρει NVS στο εύρος εγγραφής· OTA κρατά τις αποθηκευμένες ρυθμίσεις.

Native LVGL απόδοση πραγματικού UI, έλεγχοι ορίων/χρωμάτων/λυχνιών/απουσίας target, MAX3s/αναδίπλωσης χρόνου/παλιών δεδομένων, φλοτέρ47L και πραγματικός CAN worker με request μόνο115/004, OFF και συνύπαρξη0% FAN. Επαναλαμβάνονται οι υπάρχοντες έλεγχοι READ/CLEAR, FAN, protocol captures, pause/OTA και πλοήγησης. **Δεν έγινε νέα φυσική δοκιμή στην ECU ή στην οθόνη.**

Build: ESP-IDF5.5.3, BSP2.0.1, LVGL9.6.0~1, defaults `sdkconfig.defaults;sdkconfig.lafvin_transfer;sdkconfig.gpio22_23`, `DASH_FIRMWARE_VERSION=0.5.19-racing`, `-DDASH_CLIMATE_EMULATION=ON`. Packager `scripts/package_kitb_racing19.py`. Οι νέες racing γραμματοσειρές παράγονται με lv_font_conv από OpenSans-ExtraBoldItalic· άδεια `firmware/components/dash/assets/RACING-FONT-LICENSE.txt`.

Επαλήθευση έκδοσης: **128/128 host tests και 14/14 native LVGL tests επιτυχώς**, με 100 κύκλους πλοήγησης/ρυθμίσεων και έλεγχο σταθερής χρήσης μνήμης. ESP32-P4 app 5.981.616 bytes, 29% ελεύθερο slot. Το manifest είναι 6.820 bytes, κάτω από το όριο OTA8KiB. SHA256 OTA: `4283afb37ea205cc61f5c1c7addc4f94df0b5df8f854b003c95f629af87d871e`. Πηγές στο tag `0.5.19-racing`.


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



Format: https://www.debian.org/doc/packaging-manuals/copyright-format/1.0/
Upstream-Name: Open Sans
Source: https://www.opensans.com/

Files: *
Copyright:
 Digitized data copyright (c) 2010-2011, Google Corporation.
License: Apache-2.0

Files: debian/*
Copyright:
 Copyright (c) 2017, Gregor Riepl <onitake@gmail.com>
License: Apache-2.0

License: Apache-2.0
 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at
 .
       http://www.apache.org/licenses/LICENSE-2.0
 .
 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
 .
 On Debian systems, the complete text of the Apache License Version 2.0
 can be found in `/usr/share/common-licenses/Apache-2.0'.



                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.


Copyright 2018 The Chakra Petch Project Authors (https://github.com/m4rc1e/Chakra-Petch.git)

This Font Software is licensed under the SIL Open Font License, Version 1.1.
This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL


-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded, 
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
