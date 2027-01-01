# OSINT: Missing Person Geolocation and Entity Resolution

**Devanshu Kumar Ranjan · June–July 2026 · [TryHackMe training room](https://tryhackme.com/room/missingperson)**

The challenge was to reconstruct a travel timeline from photos and public information. The dates above refer to the investigation, not the events shown in the photos.

| Question | Evidence and reasoning |
| --- | --- |
| Where was the race photo taken? | Reverse image search suggested the Mandalika circuit on Lombok, Indonesia. I compared visible track landmarks against public images of the circuit. |
| When was the event? | I extracted the photo timestamps with exifmeta and compared them with the 3–5 October 2025 MotoGP calendar. The match supports the event window; camera settings can affect the exact time. |
| How did the locations connect? | Public event listings and social media videos linked the race weekend to a venue in Kuta, Lombok. Local excursion records provided a second geographic lead at Gua Sumur. |
| How did I check identities? | I compared names and appearances in event footage with public listings and business records rather than relying on a single profile. |

**Result:** The location and calendar checks supported a consistent sequence of stops in Lombok. The exercise combined EXIF analysis, GEOINT, SOCMINT and entity resolution. Personal contact details, challenge answers and private images are omitted.

[Portfolio case study](https://devanshukranjan.github.io/AI-Cybersecurity-Portfolio/projects.html#osint-missing-person)
