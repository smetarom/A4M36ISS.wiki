Apiman se nastartuje ze scriptu /root/scripts/startApiman.sh

docela trva, nez to nabehne. Je mozne to kontrolovat v logu v /root/logs/apiman.log

Pak je mozne se prihlasit s udaji

jmeno:admin

heslo:admin123!

na adrese localhost:8080

Pak treba Go to my organization.
pro otestovani nejake aplikace je treba zjistit endpoint a api key. Je to v zalozce API dane aplikace pod tlacitkem "get JSON neco".

z toho vytahnete adresu a pridejte za ni api key => localhost:8443/neco/neco/neco?apikey=asdads772JASHDKJASH

## Endpointy
High volume
`https://localhost:8443/apiman-gateway/iss/objednavky/1.5?apikey=2103ea83-1324-4163-a9f9-d69f23b91adf`

Low volume
`https://localhost:8443/apiman-gateway/iss/objednavky/1.5?apikey=f8b44478-98b7-4a12-bad2-6e7074722f86`

Premium
`https://localhost:8443/apiman-gateway/iss/objednavky/1.5?apikey=0679a1c0-a458-4628-adae-62b083ef8779`
