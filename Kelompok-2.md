## Kelompok 2

### Testing program

Server | Client1 | Client2
--- | --- | ---
Server siap digunakan... | |
 | albert |
albert | |
INSERT NEW USER albert | |
BROADCAST TO 1 USERS | |
 | | bernard
bernard | |
INSERT NEW USER bernard | |
BROADCAST TO 2 USERS | |
 | send bernard assalamualaikum |
albert | |
 send bernard assalamualaikum | |
albert | |
 KE bernard: recv albert | |
 assalamualaikum | |
 | | send albert waalaikumsalam
bernard | |
 send albert waalaikumsalam | |
bernard | |
 KE albert: recv bernard | |
 waalaikumsala | |
 | sout bernard |
albert | |
 sout bernard | |
ssalamualaikum | |
BROADCAST TO 1 USERS | |
 | kok masih terkoneksi sama server? |

Client tidak pernah mendapatkan pesan apapun dari server. Chat masih belum berfungsi sempurna. Saat sudah logout, koneksi belum diputus. Tidak bisa dicari celahnya.
