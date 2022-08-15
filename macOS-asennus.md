# Kipan asennus macOS 12.0 (Monterey)
_Toimivaksi todettu Montereylla, luultavasti toimii myös uudemmilla käyttöjärjestelmillä. _
_Huom! Tämä ohje asentaa Kipan kehityspalvelimen (development server). _

macOS sisältää valmiiksi kaiken muun, paitsi itse Djangon. Sen asennus on hyvin yksinkertainen ja onnistuu keneltä tahansa pääkäyttäjän oikeuksilla.

1. Avaa Terminal klikkaamalla oikeasta yläkulmasta suurennuslasia ja kirjoittamalla hakukenttään Terminal 
2. Asenna Django kirjoittamalla terminaaliin  
  `sudo easy_install django==1.3.1`  
  Anna salasanasi, jos terminaali sitä kysyy. Tämä asentaa Djangon uusimman saatavilla olevan version.
3. Hae Kipa GitHubista kirjoittamalla  
  `git clone https://github.com/partio-scout/kipa.git`  
  Jos et ole aiemmin käyttänyt Gittiä, tulee näytölle varmistus Command Line Developer Toolsin asentamisesta. Hyväksy asennus ja aja käsky uudelleen. 
4. Hyväksy terminaalin mahdollinen kysymys palvelimen sertifikaatista.
5. Siirry Kipan web-hakemistoon kirjoittamalla  
  `cd kipa/web`
6. Käynnistä Django ja Kipa  
  `sudo python manage.py runserver`
7. Jos saat ilmoitukseksi “Development server is running at...”, voit avata selaimen (esim. Safari) ja kirjoittaa osoitteeksi
127.0.0.1:8000/kipa/

Kun lopetat Kipan käytön, siirry terminaaliin ja paina Ctrl+C, joka pysäyttää Djangon