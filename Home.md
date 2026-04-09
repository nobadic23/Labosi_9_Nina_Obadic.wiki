## 3.1. Scenarij 1: Instalacija aplikacije AgroTrack

<table width="100%">
<tr><td width="25%"><b>Naslov</b></td><td>TS-FZ00-01 - Instalacija aplikacije AgroTrack</td></tr>
<tr><td><b>Svrha</b></td><td>Osigurati da se aplikacija može ispravno instalirati i pokrenuti.</td></tr>
<tr><td><b>Preduvjeti</b></td><td>
- Korisnik ima instaliran Windows 10 ili 11<br>
- Korisnik ima prava za instalaciju<br>
- Dostupna instalacijska mapa
</td></tr>
<tr><td><b>Testni slučajevi</b></td><td>
- TC-FZ00-01 - Nedovoljno prostora na disku<br>
- TC-FZ00-02 - Uspješna instalacija<br>
- TC-FZ00-03 - Pokretanje aplikacije
</td></tr>
</table>

---

### 3.1.1. Testni slučaj 1

<table width="100%">
<tr><td width="25%"><b>Identifikator</b></td><td>TC-FZ00-01</td></tr>
<tr><td><b>Opis</b></td><td>Pokušaj instalacije kada nema dovoljno prostora</td></tr>
<tr><td><b>Preduvjeti</b></td><td>- Nema dovoljno prostora na disku</td></tr>
<tr><td><b>Testni koraci</b></td><td>
1. Otvoriti mapu<br>
2. Pokrenuti setup.exe<br>
3. Kliknuti Yes<br>
4. Pokrenuti instalaciju
</td></tr>
<tr><td><b>Očekivani rezultat</b></td><td>Greška zbog nedostatka prostora</td></tr>
<tr><td><b>Stvarni rezultat</b></td><td>Jednak očekivanom</td></tr>
<tr><td><b>Status</b></td><td>Prošao</td></tr>
</table>