---
# Date of the portfolio entry
date: 2026-12-15
title: "Automated Parking System with RFID & Qt"
weight: 110
featured: false
category: "Engineering Projects"
area: "Mechatronics"
status: "Team course project"
summary: "Our team combined RFID access control and servo gates with a Qt application that tracks vehicle entry, exit and parking availability."
alt: "RFID and infrared inputs connect to Arduino, servo gates, LCD and Qt"
caption: "Functional diagram reconstructed from the firmware and Qt source tree."
sources: [{"label":"Code","url":"https://github.com/LongPhamBa/Auto_Parking_System_Programming-for-Mechatronic-Systems_20242_Hust"},{"label":"Report","url":"https://github.com/LongPhamBa/Auto_Parking_System_Programming-for-Mechatronic-Systems_20242_Hust/blob/main/docs/B%C3%A1o%20c%C3%A1o%20m%C3%B4n%20K%E1%BB%B9%20thu%E1%BA%ADt%20l%E1%BA%ADp%20tr%C3%ACnh%20trong%20C%C6%A1%20%C4%90i%E1%BB%87n%20t%E1%BB%AD.pdf"}]
---

{{< evidence >}}

## From a card scan to a gate movement

The system distinguishes a valid card scan from a vehicle actually passing through the gate. After an RC522 reader reads an authorized card, a servo opens the barrier. An infrared sensor indicates when the vehicle has passed.

The Arduino sketch assigns separate reader and servo pins to each lane and drives a local LCD. On the desktop, the Qt C++ application handles card management, manual control and occupancy charts. The team’s June 2025 ME3300 report documents the design.
