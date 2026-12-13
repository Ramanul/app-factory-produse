# Inventar Casă (01-productivitate) — aplicație complexă

Inventar complet al bunurilor: obiecte CRUD (denumire, categorie, cameră, cantitate, dată cumpărare, garanție în luni, valoare, serie/model), editare din formular, **alerte automate de garanție** (expiră în ≤30 zile sau expirate, calculate din data cumpărării + luni de garanție, cu clamp corect la sfârșit de lună), valoare totală și valoare defalcată pe camere, căutare + filtre pe categorie/cameră + 4 sortări, export/import JSON. Demo: 8 obiecte, inclusiv un laptop cu garanția care expiră în ~15 zile și o mașină de găurit cu garanție expirată.


## Rulare

Deschide `index.html` in browser (dublu-clic). Aplicatia este autonoma si functioneaza offline, fara server. Versiune catalog: v2.0.0.
