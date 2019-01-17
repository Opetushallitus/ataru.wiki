Rajapinnan kutsuminen vaatii session muodostamista seuraavalla protokollalla:

1. Jos ei olemassa, hae ticket granting ticket (TGT) CAS palvelimelta
2. Hae service ticket (ST) CAS palvelimelta palvelu URL:lla `https://virkailija.testiopintopolku.fi/lomake-editori/auth/cas` (QA ympäristössä)
3. Muodosta sessio tekemällä GET pyyntö `https://virkailija.testiopintopolku.fi/lomake-editori/auth/cas?ticket=<ST>`. Ota talteen keksi `ring-session`
4. Välitä `ring-session` keksi API kutsuissa

Swagger kuvaus [https://virkailija.testiopintopolku.fi/lomake-editori/api-docs/index.html#!/external-api/post_lomake_editori_api_external_siirto](https://virkailija.testiopintopolku.fi/lomake-editori/api-docs/index.html#!/external-api/post_lomake_editori_api_external_siirto)

Suppea CAS REST API ohje [https://apereo.github.io/cas/4.2.x/protocol/REST-Protocol.html](https://apereo.github.io/cas/4.2.x/protocol/REST-Protocol.html)