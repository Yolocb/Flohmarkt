# URL-Health-Report (2026-12-01T23:27:16)

Geprueft: **1112 Clubs**

## Zusammenfassung

| Status | Anzahl |
|--------|-------:|
| ok | 1022 |
| tot | 90 |
| http_fehler | 0 |
| keine_url | 0 |

## Automatisch deaktiviert (>=3 tote Laeufe, kein Nachfolger) — 73

`enabled:false` gesetzt - diese Clubs belasten den Termin-Scan nicht mehr. Bleiben im Seed und koennen bei neuer URL reaktiviert werden.

- aachen-dreilaendereck
- aischgrund
- altenburg
- augsburg-raetia
- bad-arolsen
- bad-duerkheim
- bad-neustadt
- bayreuth-thiergarten
- beckum-ahlen
- berlin-europa-center
- berlin-next
- berlin-wuhletal
- bielefeld-leineweber
- braunschweig-dankwarderode
- bremen-unterweser
- bremen-wuemme
- buende
- burgdorf-isernhagen
- dillenburg
- dorsten-wulfen
- dortmund-reinoldus
- dueren
- essen-sententia
- essen-stadtwald
- flensburg-schiffbruecke
- frankfurt-eschenheimer-turm
- freital
- fuessen-allgaeu
- giengen-heidenheim
- goslar-unitas-mundi
- greiz
- hanau
- hattersheim-kriftel
- heidelberg-campus
- heidelberg-palatina
- herford-radewiga
- herzogenaurach
- hofheim-rhein-main
- koeln-vitellius
- krefeld-niederrhein
- langeoog
- leipzig-leipziger-ring
- leverkusen-rhenania
- limbach-oberfrohna-johann-esche
- luebeck-trave
- lueneburg-ilmenau
- mainz-schoenborn
- ms-deutschland
- muenchen
- muenchen-cuvilli-s
- muenchen-isartal
- muenchen-marienplatz
- muenchen-opera
- murnau-staffelsee
- nuernberg-kaiserburg
- oberhausen
- oldenburg-willa-thorade
- querfurt
- rimbach-weschnitztal
- saarbruecken-st-johann
- schwerin
- seesen-osterode-roswitha-von-gandersheim
- starnberg
- stormarn
- sulzbach-am-taunus
- tuttlingen
- vallendar
- verl
- villingen-schwenningen-mitte
- voreifel
- wandlitz-barnimerland
- warendorf
- zetel-friesische-wehde

## Umzugs-Vorschlaege (lions.de erreichbar) — 11

Manuell pruefen, bevor die clubUrl geaendert wird.

| Slug | alte URL | Vorschlag |
|------|----------|-----------|
| bensberg-koenigsforst | https://www.lc-bensberg.de | https://bensberg-koenigsforst.lions.de |
| bremerhaven-carlsburg | http://lionsclub-bremerhaven.de | https://bremerhaven-carlsburg.lions.de |
| ennepe-ruhr | https://www.lions-en.de | https://ennepe-ruhr.lions.de |
| frankfurt-rhein-main | http://lions-ffm.de | https://frankfurt-rhein-main.lions.de |
| kassel | https://www.lc-kassel.de | https://kassel.lions.de |
| koeln-claudia-ara | http://www.lc-claudia-ara.de | https://koeln-claudia-ara.lions.de |
| kronach | https://www.lions-club-kronach.de | https://kronach.lions.de |
| lueneburg | https://www.lionsclub-lueneburg.de | https://lueneburg.lions.de |
| ostalb-ipf | https://www.lions-ostalb-ipf.de | https://ostalb-ipf.lions.de |
| ratingen | http://www.lions-club-ratingen.de | https://ratingen.lions.de |
| solitude-leonberg-ditzingen-gerlingen | https://www.lions-club-solitude.de | https://solitude-leonberg-ditzingen-gerlingen.lions.de |

## Tote Hosts (DNS/Verbindung) — 90

| Slug | URL | Fehler |
|------|-----|--------|
| aachen-dreilaendereck | https://www.lions-dreilaendereck.de | ConnectionError: HTTPSConnectionPool(host='www.lions-dreilaendereck.de', port=443): Max retries exceeded with url: / (Caused by NewConnectionError("HTTPSConnection(host='www.lions-dreilaendereck.de', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable")) |
| aischgrund | https://www.lc-aischgrund.de | SSL-Fallback: SSLError |
| altenburg | https://www.lions-altenburg.de | HTTP 403 |
| augsburg-raetia | https://www.lions-raetia.de | SSL-Fallback: SSLError |
| bad-arolsen | https://www.lions-club-bad-arolsen.de | SSL-Fallback: SSLError |
| bad-duerkheim | https://www.lionsclub-badduerkheim.de | TooManyRedirects: Exceeded 30 redirects. |
| bad-neustadt | https://www.lions-bad-neustadt.de | ConnectionError: HTTPSConnectionPool(host='www.lions-bad-neustadt.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-bad-neustadt.de', port=443): Failed to resolve 'www.lions-bad-neustadt.de' ([Errno -2] Name or service not known)")) |
| bayreuth-thiergarten | https://www.bayreuth-thiergarten.lions.de | ConnectionError: HTTPSConnectionPool(host='www.bayreuth-thiergarten.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.bayreuth-thiergarten.lions.de', port=443): Failed to resolve 'www.bayreuth-thiergarten.lions.de' ([Errno -2] Name or service not known)")) |
| beckum-ahlen | https://www.lc-beckum-ahlen.de | SSL-Fallback: SSLError |
| bensberg-koenigsforst | https://www.lc-bensberg.de | ConnectTimeout: HTTPSConnectionPool(host='www.lc-bensberg.de', port=443): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPSConnection(host='www.lc-bensberg.de', port=443) at 0x7bec80324b90>, 'Connection to www.lc-bensberg.de timed out. (connect timeout=8)')) |
| berlin-europa-center | https://www.lions-europacenter.de | ConnectionError: HTTPSConnectionPool(host='www.lions-europacenter.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-europacenter.de', port=443): Failed to resolve 'www.lions-europacenter.de' ([Errno -2] Name or service not known)")) |
| berlin-next | https://www.lcbn.de | ConnectTimeout: HTTPSConnectionPool(host='www.lcbn.de', port=443): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPSConnection(host='www.lcbn.de', port=443) at 0x7bec801660f0>, 'Connection to www.lcbn.de timed out. (connect timeout=8)')) |
| berlin-wuhletal | https://www.berlin-wuhletal.lions.de | ConnectionError: HTTPSConnectionPool(host='www.berlin-wuhletal.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.berlin-wuhletal.lions.de', port=443): Failed to resolve 'www.berlin-wuhletal.lions.de' ([Errno -2] Name or service not known)")) |
| bielefeld-leineweber | https://www.lions-leineweber.de | HTTP 403 |
| braunschweig-dankwarderode | https://www.lionsclub-dankwarderode.de | HTTP 403 |
| bremen-unterweser | https://www.lionsclub-bremen-unterweser.de | HTTP 503 |
| bremen-wuemme | https://www.bremen-wuemme.lions.de | ConnectionError: HTTPSConnectionPool(host='www.bremen-wuemme.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.bremen-wuemme.lions.de', port=443): Failed to resolve 'www.bremen-wuemme.lions.de' ([Errno -2] Name or service not known)")) |
| bremerhaven-carlsburg | http://lionsclub-bremerhaven.de | HTTP 500 |
| buende | https://www.buende.lions.de | ConnectionError: HTTPSConnectionPool(host='www.buende.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.buende.lions.de', port=443): Failed to resolve 'www.buende.lions.de' ([Errno -2] Name or service not known)")) |
| burgdorf-isernhagen | https://www.burgdorf-isernhagen.lions.de | ConnectionError: HTTPSConnectionPool(host='www.burgdorf-isernhagen.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.burgdorf-isernhagen.lions.de', port=443): Failed to resolve 'www.burgdorf-isernhagen.lions.de' ([Errno -2] Name or service not known)")) |
| chemnitz-rabenstein | https://www.lions-rabenstein.de | ConnectionError: HTTPSConnectionPool(host='www.lions-rabenstein.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-rabenstein.de', port=443): Failed to resolve 'www.lions-rabenstein.de' ([Errno -2] Name or service not known)")) |
| chiemsee-westufer | https://Lions-club-chiemsee.de | SSL-Fallback: SSLError |
| dillenburg | https://www.lions-dillenburg.de | SSL-Fallback: SSLError |
| dorsten-wulfen | https://www.lions-dorsten-wulfen.de | HTTP 404 |
| dortmund-reinoldus | https://lions-dortmund-reinoldus.de | HTTP 403 |
| dueren | https://www.dueren.lions.de | ConnectionError: HTTPSConnectionPool(host='www.dueren.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.dueren.lions.de', port=443): Failed to resolve 'www.dueren.lions.de' ([Errno -2] Name or service not known)")) |
| ennepe-ruhr | https://www.lions-en.de | SSL-Fallback: ConnectionError |
| essen-sententia | https://www.essen-sententia.lions.de | ConnectionError: HTTPSConnectionPool(host='www.essen-sententia.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.essen-sententia.lions.de', port=443): Failed to resolve 'www.essen-sententia.lions.de' ([Errno -2] Name or service not known)")) |
| essen-stadtwald | https://www.lions-stadtwald.de | HTTP 403 |
| flensburg-schiffbruecke | http://www.flensburg-schiffbruecke.lions.de | ConnectionError: HTTPConnectionPool(host='www.flensburg-schiffbruecke.lions.de', port=80): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPConnection(host='www.flensburg-schiffbruecke.lions.de', port=80): Failed to resolve 'www.flensburg-schiffbruecke.lions.de' ([Errno -2] Name or service not known)")) |
| frankfurt-eschenheimer-turm | https://www.eschenheimer-turm.de | ConnectionError: HTTPSConnectionPool(host='www.eschenheimer-turm.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.eschenheimer-turm.de', port=443): Failed to resolve 'www.eschenheimer-turm.de' ([Errno -2] Name or service not known)")) |
| frankfurt-rhein-main | http://lions-ffm.de | ConnectionError: HTTPConnectionPool(host='lions-ffm.de', port=80): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPConnection(host='lions-ffm.de', port=80): Failed to resolve 'lions-ffm.de' ([Errno -2] Name or service not known)")) |
| freital | https://www.lc-freital.de | SSL-Fallback: SSLError |
| fuessen-allgaeu | https://www.lions-fuessen.de | SSL-Fallback: SSLError |
| giengen-heidenheim | https://www.lions-clubs.de/giengen-heidenheim | ConnectionError: HTTPSConnectionPool(host='www.lions-clubs.de', port=443): Max retries exceeded with url: /giengen-heidenheim (Caused by NewConnectionError("HTTPSConnection(host='www.lions-clubs.de', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable")) |
| goslar-unitas-mundi | https://www.unitas-mundi.org | ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) |
| greiz | https://www.lionsclub-greiz.de | SSL-Fallback: SSLError |
| hanau | https://www.lions-hanau.de | ConnectionError: HTTPSConnectionPool(host='www.lions-hanau.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-hanau.de', port=443): Failed to resolve 'www.lions-hanau.de' ([Errno -2] Name or service not known)")) |
| hattersheim-kriftel | https://www.hattersheim-kriftel.lions.de | ConnectionError: HTTPSConnectionPool(host='www.hattersheim-kriftel.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.hattersheim-kriftel.lions.de', port=443): Failed to resolve 'www.hattersheim-kriftel.lions.de' ([Errno -2] Name or service not known)")) |
| heidelberg-campus | https://www.lions-campus.de | SSL-Fallback: SSLError |
| heidelberg-palatina | https://www.lc-hdp.de | SSL-Fallback: SSLError |
| herford-radewiga | https://www.herford-radewiga.lions.de | ConnectionError: HTTPSConnectionPool(host='www.herford-radewiga.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.herford-radewiga.lions.de', port=443): Failed to resolve 'www.herford-radewiga.lions.de' ([Errno -2] Name or service not known)")) |
| herzogenaurach | https://www.Lions-Club-Herzogenaurach.de | ConnectionError: HTTPSConnectionPool(host='www.lions-club-herzogenaurach.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-club-herzogenaurach.de', port=443): Failed to resolve 'www.lions-club-herzogenaurach.de' ([Errno -2] Name or service not known)")) |
| hofheim-rhein-main | https://www.lionsclub-hofheim-rhein-main.de | HTTP 403 |
| kassel | https://www.lc-kassel.de | ReadTimeout: HTTPSConnectionPool(host='www.lc-kassel.de', port=443): Read timed out. (read timeout=8) |
| koeln-claudia-ara | http://www.lc-claudia-ara.de | ConnectTimeout: HTTPConnectionPool(host='www.lc-claudia-ara.de', port=80): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPConnection(host='www.lc-claudia-ara.de', port=80) at 0x7bec803c51f0>, 'Connection to www.lc-claudia-ara.de timed out. (connect timeout=8)')) |
| koeln-vitellius | https://www.Koeln-Vitellius.de | SSL-Fallback: SSLError |
| krefeld-niederrhein | https://www.krefeld-niederrhein.lions.de | ConnectionError: HTTPSConnectionPool(host='www.krefeld-niederrhein.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.krefeld-niederrhein.lions.de', port=443): Failed to resolve 'www.krefeld-niederrhein.lions.de' ([Errno -2] Name or service not known)")) |
| kronach | https://www.lions-club-kronach.de | ConnectionError: HTTPSConnectionPool(host='www.lions-club-kronach.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lions-club-kronach.de', port=443): Failed to resolve 'www.lions-club-kronach.de' ([Errno -2] Name or service not known)")) |
| langeoog | https://www.lions-club-langeoog.de | SSL-Fallback: SSLError |
| leipzig-leipziger-ring | http://www.lions-leipziger-ring.de | ConnectionError: HTTPConnectionPool(host='www.lions-leipziger-ring.de', port=80): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPConnection(host='www.lions-leipziger-ring.de', port=80): Failed to resolve 'www.lions-leipziger-ring.de' ([Errno -2] Name or service not known)")) |
| leverkusen-rhenania | https://www.lc-rhenania.de | SSL-Fallback: ConnectionError |
| limbach-oberfrohna-johann-esche | https://www.lions-johannesche.de | HTTP 503 |
| luebeck-trave | https://www.lionsclub-luebeck-trave.de | SSL-Fallback: SSLError |
| lueneburg | https://www.lionsclub-lueneburg.de | ConnectionError: HTTPSConnectionPool(host='www.lionsclub-lueneburg.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lionsclub-lueneburg.de', port=443): Failed to resolve 'www.lionsclub-lueneburg.de' ([Errno -3] Temporary failure in name resolution)")) |
| lueneburg-ilmenau | https://www.lionsclub-lueneburg-ilmenau.de | SSL-Fallback: SSLError |
| mainz-schoenborn | https://http.//www.lc-mainz-schoenborn.de | ConnectionError: HTTPSConnectionPool(host='http.', port=443): Max retries exceeded with url: //www.lc-mainz-schoenborn.de (Caused by NameResolutionError("HTTPSConnection(host='http', port=443): Failed to resolve 'http' ([Errno -3] Temporary failure in name resolution)")) |
| ms-deutschland | https://www.lc-ms-deutschland.de | ConnectionError: HTTPSConnectionPool(host='www.lc-ms-deutschland.de', port=443): Max retries exceeded with url: / (Caused by NewConnectionError("HTTPSConnection(host='www.lc-ms-deutschland.de', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable")) |
| muenchen | https://www.lions-club-münchen.de | SSL-Fallback: SSLError |
| muenchen-bergblick | https://www.instagram.com/lionsclubmuenchenbergblick?igsh=dDEzdWM3dnhzZmJ4 | HTTP 429 |
| muenchen-cuvilli-s | https://www.lc-cuvillies.org | HTTP 404 |
| muenchen-isartal | https://www.lc-muenchen-isartal.de | SSL-Fallback: SSLError |
| muenchen-marienplatz | https://www.LCMuenchen-Marienplatz.de | HTTP 403 |
| muenchen-opera | https://www.muenchen-opera.lions.de | ConnectionError: HTTPSConnectionPool(host='www.muenchen-opera.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.muenchen-opera.lions.de', port=443): Failed to resolve 'www.muenchen-opera.lions.de' ([Errno -2] Name or service not known)")) |
| muenster-westphalia | http://www.lc-westphalia.de | HTTP 404 |
| murnau-staffelsee | https://www.lionsclub-murnau.de | SSL-Fallback: SSLError |
| nuernberg-kaiserburg | https://www.LCKaiserburg.de | SSL-Fallback: SSLError |
| oberhausen | https://www.oberhausen.lions.de | ConnectionError: HTTPSConnectionPool(host='www.oberhausen.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.oberhausen.lions.de', port=443): Failed to resolve 'www.oberhausen.lions.de' ([Errno -2] Name or service not known)")) |
| oldenburg-willa-thorade | https://www.lc-oldenburg-willathorade.de | ConnectionError: HTTPSConnectionPool(host='www.lc-oldenburg-willathorade.de', port=443): Max retries exceeded with url: / (Caused by NewConnectionError("HTTPSConnection(host='www.lc-oldenburg-willathorade.de', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable")) |
| ostalb-ipf | https://www.lions-ostalb-ipf.de | ReadTimeout: HTTPSConnectionPool(host='www.lions-ostalb-ipf.de', port=443): Read timed out. (read timeout=8) |
| peine | http://www.lions-club-peine.de | ConnectTimeout: HTTPConnectionPool(host='www.lions-club-peine.de', port=80): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPConnection(host='www.lions-club-peine.de', port=80) at 0x7bec80165c40>, 'Connection to www.lions-club-peine.de timed out. (connect timeout=8)')) |
| querfurt | https://www.Lionsclub-Querfurt.de | ConnectionError: HTTPSConnectionPool(host='www.lionsclub-querfurt.de', port=443): Max retries exceeded with url: / (Caused by NewConnectionError("HTTPSConnection(host='www.lionsclub-querfurt.de', port=443): Failed to establish a new connection: [Errno 101] Network is unreachable")) |
| ratingen | http://www.lions-club-ratingen.de | ReadTimeout: HTTPConnectionPool(host='www.lions-club-ratingen.de', port=80): Read timed out. (read timeout=8) |
| rimbach-weschnitztal | https://www.lionsclub-rimbach-weschnitztal.de | HTTP 403 |
| saarbruecken-st-johann | https://www.lions-saarbruecken.de | SSL-Fallback: SSLError |
| sangerhausen-rosenstadt | https://www.lions-sangerhausen.de | ReadTimeout: HTTPSConnectionPool(host='www.lions-sangerhausen.de', port=443): Read timed out. (read timeout=8) |
| schwerin | https://www.lions-schwerin.de | HTTP 403 |
| seesen-osterode-roswitha-von-gandersheim | https://www.seesen-osterode-roswitha-von-gandersheim.lions.de | ConnectionError: HTTPSConnectionPool(host='www.seesen-osterode-roswitha-von-gandersheim.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.seesen-osterode-roswitha-von-gandersheim.lions.de', port=443): Failed to resolve 'www.seesen-osterode-roswitha-von-gandersheim.lions.de' ([Errno -2] Name or service not known)")) |
| solitude-leonberg-ditzingen-gerlingen | https://www.lions-club-solitude.de | HTTP 404 |
| starnberg | https://www.starnberg.lions.de | ConnectionError: HTTPSConnectionPool(host='www.starnberg.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.starnberg.lions.de', port=443): Failed to resolve 'www.starnberg.lions.de' ([Errno -2] Name or service not known)")) |
| stormarn | https://www.stormarn.lions.de | ConnectionError: HTTPSConnectionPool(host='www.stormarn.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.stormarn.lions.de', port=443): Failed to resolve 'www.stormarn.lions.de' ([Errno -2] Name or service not known)")) |
| sulzbach-am-taunus | https://www.lions-club-sulzbach.de | SSL-Fallback: SSLError |
| tuttlingen | https://www.tuttlingen.lions.de | ConnectionError: HTTPSConnectionPool(host='www.tuttlingen.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.tuttlingen.lions.de', port=443): Failed to resolve 'www.tuttlingen.lions.de' ([Errno -2] Name or service not known)")) |
| vallendar | https://www.lions-vallendar.de | SSL-Fallback: SSLError |
| verl | https://www.lc-verl.de | ConnectionError: HTTPSConnectionPool(host='www.lc-verl.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.lc-verl.de', port=443): Failed to resolve 'www.lc-verl.de' ([Errno -5] No address associated with hostname)")) |
| villingen-schwenningen-mitte | https://www.lc-vs-mitte.de | ConnectionError: HTTPSConnectionPool(host='www.lc-vs-mitte.de', port=443): Max retries exceeded with url: / (Caused by NewConnectionError("HTTPSConnection(host='www.lc-vs-mitte.de', port=443): Failed to establish a new connection: [Errno 111] Connection refused")) |
| voreifel | https://www.voreifel.lions.de | ConnectionError: HTTPSConnectionPool(host='www.voreifel.lions.de', port=443): Max retries exceeded with url: / (Caused by NameResolutionError("HTTPSConnection(host='www.voreifel.lions.de', port=443): Failed to resolve 'www.voreifel.lions.de' ([Errno -2] Name or service not known)")) |
| wandlitz-barnimerland | https://www.lionsclub-wandlitz.de | HTTP 403 |
| warendorf | https://www.lions-warendorf.de | SSL-Fallback: SSLError |
| zetel-friesische-wehde | https://www.lions-zetel.de | HTTP 403 |
