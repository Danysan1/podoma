Arriviamo in un posto nuovo: dove lasciamo la bici, la moto o l'auto? Le rastrelliere spuntano ormai anche nei paesi più piccoli, spesso davanti a bar e panetterie, ma su OSM ne mancano ancora molte. Lo stesso vale per gli stalli per moto e scooter e per tanti parcheggi auto lungo le strade. Questo mese li mappiamo tutti, uscendo a fare due passi o da casa.

Cosa mappare:

* Parcheggi per biciclette: [`amenity=bicycle_parking`](https://wiki.openstreetmap.org/wiki/IT:Tag:amenity%3Dbicycle_parking)
* Parcheggi per moto e scooter: [`amenity=motorcycle_parking`](https://wiki.openstreetmap.org/wiki/Tag:amenity%3Dmotorcycle_parking)
* Parcheggi per auto: [`amenity=parking`](https://wiki.openstreetmap.org/wiki/IT:Tag:amenity%3Dparking)

Un parcheggio piccolo può essere un punto, uno grande va disegnato come area. Usate un solo elemento per parcheggio: se trasformate un punto in area, spostate i tag sull'area ed eliminate il doppione.

Dettagli utili per tutti i parcheggi:

* [`capacity=*`](https://wiki.openstreetmap.org/wiki/IT:Key:capacity): numero di posti. Attenzione: a molti archetti per bici se ne possono legare due, una per lato
* [`access=*`](https://wiki.openstreetmap.org/wiki/IT:Key:access): `yes` se pubblico, `customers` se riservato ai clienti, `private` se privato
* [`fee=yes/no`](https://wiki.openstreetmap.org/wiki/IT:Key:fee): se è a pagamento
* [`covered=yes/no`](https://wiki.openstreetmap.org/wiki/IT:Key:covered): se è coperto
* [`maxstay=*`](https://wiki.openstreetmap.org/wiki/IT:Key:maxstay): sosta massima consentita, per esempio con disco orario

Dettagli specifici:

* Biciclette: [`bicycle_parking=*`](https://wiki.openstreetmap.org/wiki/IT:Key:bicycle_parking) indica il tipo di supporto, per esempio `stands` (archetti a cui legare il telaio) o `wall_loops` (blocca solo la ruota)
* Auto: [`parking=*`](https://wiki.openstreetmap.org/wiki/IT:Key:parking) indica il tipo di parcheggio, per esempio `surface` (a raso), `street_side` (a lato della carreggiata), `underground` (sotterraneo) o `multi-storey` (multipiano)
* Auto: [`capacity:disabled=*`](https://wiki.openstreetmap.org/wiki/Key:capacity:disabled) indica il numero di posti riservati alle persone con disabilità

Come trovarli:

* Sul posto: è il modo migliore per bici e moto, difficili da riconoscere dall'alto. Guardate vicino a stazioni, scuole, negozi, uffici pubblici e impianti sportivi
* Da casa: i parcheggi auto si riconoscono bene dalle immagini aeree. Per gli altri aiutano le foto stradali di [Panoramax](https://explore.panoramax.fr/) e [Mapillary](https://www.mapillary.com/). Non usate Google Maps: la licenza è incompatibile con OSM
