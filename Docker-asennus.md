1. Luo itsellesi GitHubin personal access token [täältä](https://github.com/settings/tokens) ja kirjaudu Docker-clientillä sisään GitHubin pakettivarantoon esimerkiksi komennolla `docker login ghcr.io`
2. Aja komento `docker run -d -p 3000:3000 -v kipa_db:/app/db --name kipa -d ghcr.io/partio-scout/kipa:latest`
   * Halutessasi voit myös käyttää kehitysversiota vaihtamalla `latest`-tagin sijaan `develop`in.
3. Mene selaimella osoitteeseen http://localhost:3000/kipa/ – voilá!

Yllä opastettu ajotapa käyttää kipa_db-nimisessä Docker-volumessa olevaa SQLite-kantaa. Sen sijaan voit käyttää esimerkiksi MySQL-kantaa mounttaamalla erillisen local.py-tiedoston tähän tapaan: `-v /home/user/kipa/local.py:/app/web/settings/local.py`. Voit myös yliajaa muita settings/__init__.py:ssä olevia määrityksiä em. tavalla, esimerkiksi ottaa käyttöön välimuistituksen.