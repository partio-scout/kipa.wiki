1. Luo itsellesi GitHubin personal access token [täältä](https://github.com/settings/apps) ja kirjaudu Docker-clientillä sisään GitHubin pakettivarantoon esimerkiksi komennolla `docker login ghcr.io`
2. Aja komento `docker run -d -p 3000:3000 --name kipa -d ghcr.io/partio-scout/kipa:latest`
3. Mene selaimella osoitteeseen http://localhost:3000/kipa/ – voilá!

Yllä opastettu ajotapa käyttää Docker-kontin sisällä olevaa SQLite-kantaa, joka tuhoutuu kun kontti tuhotaan. Älä siis käytä em. tapaa tuotantokäytössä, vaan hoida tällöin SQLite-kanta erilliselle volumelle tai käytä MySQL-kantaa.