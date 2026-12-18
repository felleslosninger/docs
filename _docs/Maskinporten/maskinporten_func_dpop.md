---
title: DPoP
description: Maskinporten funksjonalitet for DPoP - Demonstration of Proof of Possession
summary: "DPoP gir beskyttelse mot stjeling og misbruk av tokens ved å binde dem til klienten"
sidebar: maskinporten_sidebar
product: Maskinporten
redirect_from: /maskinporten_func_dpop
---

## Om funksjonaliteten

DPoP - Demonstration of Proof of Possession - er en mekanisme som beskytter mot misbruk av tokens ved å binde dem kryptografisk til klienten som hentet dem.

Metoden gjør det vanskeligere for en angriper å bruke tokens som er blitt stjålet, for eksempel via man-in-the-middle-angrep. Et vanlig token kan brukes av hvem som helst som får tak i det via lekkasje eller lignende, før det går ut på tid.

DPoP er definert i [RFC9449](https://datatracker.ietf.org/doc/html/rfc9449), og vi henviser til denne for detaljert dokumentasjon.

DPoP brukes slik:

1. Klienten lager et DPoP-bevis, en kortlevd JWT som er bundet til http-metode og url, og signerer det med en privat nøkkel. Det lages et nytt bevis for hvert kall.
2. JWT-en sendes i `DPoP` http header sammen med kall mot /token.
3. Maskinporten validerer at DPoP-headeren er korrekt signert og samsvarer med forespørselen.
4. Tilgangstokenet som returneres blir bundet til klientens offentlige nøkkel, og kan bare brukes sammen med gyldig DPoP-header.

DPoP er valgfritt for klienten. Med et gyldig DPoP-bevis i token-forespørselen utsteder Maskinporten et DPoP-bundet token (`token_type` `DPoP`). Uten bevis får klienten et vanlig Bearer-token, som før.

DPoP krever ingen endring i klientregistreringen. Det finnes ingen innstilling i selvbetjening, og ingen scope-egenskap, som gjør DPoP påkrevd.

{% include important.html content="Maskinporten håndhever ikke DPoP. Et API som vil ha DPoP-beskyttelse, må selv avvise Bearer-tokens og tokens uten gyldig DPoP-bevis. Se [API-støtte for DPoP](#api-støtte-for-dpop)." %}

<div class="mermaid">
sequenceDiagram
  participant Klient
  participant Maskinporten
  participant API
  note over Klient: Generer nøkkelpar for DPoP
  note over Klient: Lag JWT-grant (signert med virksomhetssertifikat)<br/>og DPoP-bevis med htm=POST, htu=.../token<br/>(signert med DPoP-nøkkelen)
  Klient ->> Maskinporten: POST /token<br/>DPoP: [DPoP-bevis]
  note over Maskinporten: Valider JWT-grant og DPoP-bevis<br/>(typ, alg, jwk, signatur, htm, htu, iat, jti)
  alt DPoP-beviset er gyldig
    Maskinporten ->> Klient: 200 OK, token_type=DPoP<br/>access_token med cnf.jkt
  else DPoP-beviset er ugyldig
    Maskinporten ->> Klient: 400 invalid_dpop_proof (MP-500 – MP-506)
  end
  note over Klient: Lag nytt DPoP-bevis med htm, htu for API-et<br/>og ath = hash av access_token
  Klient ->> API: Authorization: DPoP [access_token]<br/>DPoP: [DPoP-bevis]
  note over API: Valider token og DPoP-bevis<br/>JWK-thumbprint må være lik cnf.jkt
  alt Gyldig
    API ->> Klient: Resultat av API-kall
  else Ugyldig
    API ->> Klient: 401 WWW-Authenticate: DPoP error="invalid_token"
  end
</div>

DPoP krever at klienten har støtte for:

- Generering og håndtering av nøkkelpar (public/private). Nøkkelen kan autogeneres eller ligge på et trygt område avhengig av klienttype
- Signering av JWT-er
- Inkludering av `jwk`-felt i `DPoP` header

Tilgangstokenet man får i retur skal inneholde `cnf` med en `jkt` som er en "thumbprint" av den offentlige nøkkelen brukt tidligere.

Forespørsler mot API som støtter DPoP må bruke Authorization type DPoP og inkludere DPoP-proof i header.

### API-støtte for DPoP

For at DPoP skal gi full sikkerhet, må også API-ene som tilgangstokenet brukes mot, støtte og validere DPoP-tokenbindingen.

Det er API-et som bestemmer om DPoP er påkrevd. Maskinporten utsteder fortsatt Bearer-tokens for de samme scopene til klienter som ikke sender DPoP-bevis. Et API som godtar Bearer-tokens i tillegg, får ikke beskyttelsen DPoP gir, fordi et stjålet Bearer-token fortsatt kan brukes.

Dette innebærer:

- **Access tokens må være DPoP-bundet**: API-et må avvise tokens uten `cnf.jkt` og forespørsler med `Authorization: Bearer`, og kreve en gyldig `DPoP`-header i hver forespørsel.
- **Validering av DPoP-header**: API-et bør verifisere at:
    - JWT-en i `DPoP`-headeren er korrekt signert
    - `htm` og `htu`-feltene stemmer med HTTP-metoden og URL-en til API-kallet
    - JWT-en ikke er gjenbrukt (replay protection)
- **Bekreftelse av token-binding**: `cnf`-feltet i access token må inneholde en JWK thumbprint (`jkt`), som skal matche JWK i `DPoP`-headeren.
- **Respons ved feil**: Ved feil i DPoP-validering skal API-et returnere `401 Unauthorized` med `WWW-Authenticate` header som beskriver feilen, f.eks.:
  `WWW-Authenticate: DPoP error="invalid_token", error_description="DPoP proof is missing or invalid"`


API-leverandører må derfor sørge for:

- Biblioteker/verktøy som støtter DPoP-verifisering
- Mulighet til å hente `cnf`-feltet fra token
- Robust validering og feilhåndtering

### Støttede signeringsalgoritmer

Maskinporten publiserer hvilke algoritmer som kan brukes til å signere DPoP-beviset i `dpop_signing_alg_values_supported` i [metadata-endepunktet](https://maskinporten.dev/.well-known/oauth-authorization-server) (også i `/.well-known/openid-configuration`):

```
"dpop_signing_alg_values_supported": [
  "ES256", "ES384", "ES512",
  "RS256", "RS384", "RS512",
  "PS256", "PS384", "PS512",
  "ML-DSA-44", "ML-DSA-65"
]
```

* RSA-nøkler må være minst 2048 bit.
* `ML-DSA-44` og `ML-DSA-65` er post-kvante-algoritmer ([FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)). Den offentlige nøkkelen sendes da som en JWK med `kty` `AKP`, se [eksempel under](#eksempel-med-ml-dsa).
* `iat` kan avvike maksimalt 60 sekunder fra Maskinportens klokke, og samme `jti` kan ikke gjenbrukes med samme nøkkel.
* Maskinporten bruker ikke `DPoP-Nonce`.

### Eksempel
Eksemplene under er hentet fra Maskinportens testmiljø (`https://maskinporten.dev`).

Et DPoP-bevis skal inkluderes i http-headeren `DPoP` i kallet til token-endepunktet, og i alle kall til API-er som krever DPoP.
Innholdet i headeren er DPoP-beviset, en signert JWT:
```
POST /token HTTP/1.1
Host: maskinporten.dev
Content-Type: application/x-www-form-urlencoded
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6IkVDIi\
 wiY3J2IjoiUC0yNTYiLCJ4IjoieEhmNGdSWWlwa0M0cmZ4Mkw0U3VocUdhRzRUTVpJ\
 T2xNdlVPTmU0NUR4dyIsInkiOiJuWGhhWmlDVDNINkI1cm5IUlU0RWZ3VWVleGMyMm\
 cta0FHUU5XXzM0MmNzIn19.eyJqdGkiOiJjMzcwMTMwMi1mNWNlLTQwYTctYThiNi1\
 hODBmNTEyZWIzMzIiLCJodG0iOiJQT1NUIiwiaHR1IjoiaHR0cHM6Ly9tYXNraW5wb\
 3J0ZW4uZGV2L3Rva2VuIiwiaWF0IjoxNzk3MzQzNjY5fQ.8PflsDrQNgvDn6UuzonT\
 FatuQbK0ejr89k2Y1dwmY7i66iGcWW2NUbf8NLc0ZVFyIGmYfYH7sBYhN_j5mltkpQ

grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer&assertion=eyJraWQiOi...
```
Når man dekoder DPoP-beviset ser det slik ut:
```
{
  "typ": "dpop+jwt",
  "alg": "ES256",
  "jwk": {
    "kty": "EC",
    "crv": "P-256",
    "x": "xHf4gRYipkC4rfx2L4SuhqGaG4TMZIOlMvUONe45Dxw",
    "y": "nXhaZiCT3H6B5rnHRU4EfwUeexc22g-kAGQNW_342cs"
  }
}.
{
  "jti": "c3701302-f5ce-40a7-a8b6-a80f512eb332",
  "htm": "POST",
  "htu": "https://maskinporten.dev/token",
  "iat": 1797343669
}.
{
[Signatur]
}

```
* `typ`: skal alltid være `dpop+jwt`
* `alg`: viser hvilken signeringsalgoritme som ble brukt
* `jwk`: inneholder den offentlige nøkkelen på JSON Web Key-format. Den må ikke inneholde private nøkkeldeler
* `jti`: en unik id for beviset. Et bevis kan bare brukes én gang
* `htm`: er http-metoden, må være `POST` mot token-endepunktet
* `htu`: er url-en til ressursen man kaller, for Maskinporten token-endepunktet (`https://maskinporten.dev/token` i testmiljøet, `https://maskinporten.no/token` i produksjon). Query og fragment er ikke med i sammenligningen, og en avsluttende `/` godtas
* `iat`: er en Unix timestamp som forteller når JWT-en ble opprettet

JWT-en signeres med privatnøkkelen som hører til den offentlige nøkkelen. Man må ta vare på den private nøkkelen på en trygg måte.

Responsen vil se slik ut:
```
{
  "access_token": "eyJraWQiOiJDejM5QnllTkR0R0VPbjNxZlQwaF9mcGpPQTZOVlplR3dyZTBLWHRRZmRBIiwiYWxnIjoiUlMyNTYifQ...",
  "token_type": "DPoP",
  "expires_in": 119,
  "scope": "idporten:cloud.read"
}
```
Og i tilgangstokenet vil det være en thumbprint ([RFC7638](https://datatracker.ietf.org/doc/html/rfc7638)) av den offentlige nøkkelen i `cnf.jkt`, og `token_type` er `DPoP`:
```
{
  "scope": "idporten:cloud.read",
  "iss": "https://maskinporten.dev/",
  "client_amr": "private_key_jwt",
  "cnf": {
    "jkt": "OeefUqWpmW6-chNNm-iGiQpwa_IJVEzLhmcbSTVdvNs"
  },
  "token_type": "DPoP",
  "exp": 1797343789,
  "iat": 1797343669,
  "client_id": "c4892ae6-9807-424d-8d50-ce715e70a090",
  "jti": "q6OH3t4mhjYCfYCyp76jpnKxE4jZ8tkUdK9kAXvhG64",
  "consumer": {
    "authority": "iso6523-actorid-upis",
    "ID": "0192:991825827"
  }
}
```
Sendes det ikke en `DPoP`-header, får man et vanlig tilgangstoken med `token_type` `Bearer`.

### Eksempel med ML-DSA
Med ML-DSA er den offentlige nøkkelen en JWK med `kty` `AKP`, `alg` lik algoritmen i headeren, og nøkkelen i `pub`. Et ML-DSA-44-bevis er ca. 6 KB og et ML-DSA-65-bevis ca. 8 KB, så klienten må kunne sende store http-headere. Dekodet DPoP-bevis fra testmiljøet:
```
{
  "typ": "dpop+jwt",
  "alg": "ML-DSA-44",
  "jwk": {
    "kty": "AKP",
    "alg": "ML-DSA-44",
    "pub": "Bm28zYsQvPYUSzcv_L5sKBAFUEBFvSyuDVqxsqeb...(1750 tegn)"
  }
}.
{
  "jti": "d99b952b-71bf-4054-889c-1b649daa506b",
  "htm": "POST",
  "htu": "https://maskinporten.dev/token",
  "iat": 1797343669
}.
{
[Signatur]
}
```
Tilgangstokenet får `cnf.jkt` beregnet over `alg`, `kty` og `pub`:
```
"cnf": {
  "jkt": "-Rce25PgdEzVWXAR2mmGY3i5lb9RYrrUKavF3A4cHUE"
}
```

### Feilmeldinger
Et ugyldig DPoP-bevis gir `400 Bad Request` med feilkoden `invalid_dpop_proof`, f.eks.:
```
{
  "error": "invalid_dpop_proof",
  "error_description": "Invalid DPoP proof. The htm claim must be POST. (trace_id: fcb7016316cd4ecc82f5a42b5e31d599)",
  "error_uri": "https://maskinporten.dev/errors/MP-503"
}
```

| Feil-id | Betydning |
|---------|-----------|
| MP-500 | Ugyldig DPoP-bevis, f.eks. ikke en signert JWT, feil `typ`, `crit`-header, flere `DPoP`-headere eller tom header |
| MP-501 | Algoritmen støttes ikke |
| MP-502 | Ugyldig nøkkel eller signatur, f.eks. manglende `jwk`, privat nøkkel i `jwk`, RSA-nøkkel under 2048 bit, eller ML-DSA-nøkkel med feil `kty`, `alg` eller lengde på `pub` |
| MP-503 | Feil `htm` eller `htu` |
| MP-504 | `iat` mangler eller er utenfor tillatt tidsvindu |
| MP-505 | `jti` mangler |
| MP-506 | `jti` er brukt før |

### Bruk av DPoP-bundet token mot API
Etter token response:
* `ath`: Når man så skal bruke det DPoP-bundne tokenet, må DPoP-beviset inneholde claimet `ath`, som er SHA-256-hashen av tilgangstokenet, base64url-kodet
* `nonce`: Dersom API-et returnerer en `DPoP-Nonce`, må DPoP-beviset også inneholde den.

Eksempel på API-forespørsel (fra [RFC9449](https://datatracker.ietf.org/doc/html/rfc9449#section-7.1)):
```
GET /protectedresource HTTP/1.1
Host: resource.example.org
Authorization: DPoP Kz~8mXK1EalYznwH-LC-1fBAo.4Ljp~zsPE_NeO.gxU
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2IiwiandrIjp7Imt0eSI6Ik\
 VDIiwieCI6Imw4dEZyaHgtMzR0VjNoUklDUkRZOXpDa0RscEJoRjQyVVFVZldWQVdCR\
 nMiLCJ5IjoiOVZFNGpmX09rX282NHpiVFRsY3VOSmFqSG10NnY5VERWclUwQ2R2R1JE\
 QSIsImNydiI6IlAtMjU2In19.eyJqdGkiOiJlMWozVl9iS2ljOC1MQUVCIiwiaHRtIj\
 oiR0VUIiwiaHR1IjoiaHR0cHM6Ly9yZXNvdXJjZS5leGFtcGxlLm9yZy9wcm90ZWN0Z\
 WRyZXNvdXJjZSIsImlhdCI6MTU2MjI2MjYxOCwiYXRoIjoiZlVIeU8ycjJaM0RaNTNF\
 c05yV0JiMHhXWG9hTnk1OUlpS0NBcWtzbVFFbyJ9.2oW9RP35yRqzhrtNP86L-Ey71E\
 OptxRimPPToA1plemAgR6pxHF8y6-yqyVnmcw6Fy1dqd-jfxSYoMxhAJpLjA
```
der DPoP-beviset ser slik ut når man dekoder det:
```
{
  "typ":"dpop+jwt",
  "alg":"ES256",
  "jwk": {
    "kty":"EC",
    "x":"l8tFrhx-34tV3hRICRDY9zCkDlpBhF42UQUfWVAWBFs",
    "y":"9VE4jf_Ok_o64zbTTlcuNJajHmt6v9TDVrU0CdvGRDA",
    "crv":"P-256"
  }
}
.
{
  "jti":"e1j3V_bKic8-LAEB",
  "htm":"GET",
  "htu":"https://resource.example.org/protectedresource",
  "iat":1562262618,
  "ath":"fUHyO2r2Z3DZ53EsNrWBb0xWXoaNy59IiKCAqksmQEo"
}
```



Vi anbefaler å bruke et bibliotek. Se eksempler i java [her](https://connect2id.com/products/nimbus-oauth-openid-connect-sdk/examples/oauth/dpop)

---

For hjelp eller spørsmål, ta kontakt via Digdirs supportkanaler. 
