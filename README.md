# Promozioni Orizzonti Viaggi

Dati pubblici letti da `https://www.orizzontiviaggi.it/promozioni.php`.

- JSON: `https://raw.githubusercontent.com/gipacu83/orizzonti-viaggi-promozioni/main/promozioni.json`
- Immagini: `https://raw.githubusercontent.com/gipacu83/orizzonti-viaggi-promozioni/main/immagini/`

## Aggiornamento quotidiano

Aggiornare `promozioni.json` ogni giorno alle 13:00 Europe/Rome:

1. aggiungere solo promozioni pubbliche confermate da fonte ufficiale;
2. rimuovere le promozioni scadute e quelle non più pubblicabili;
3. non inserire codici personali, link privati delle newsletter, pixel di tracciamento o credenziali;
4. usare sempre il link affiliato esatto di Orizzonti Viaggi, mai il link originale della newsletter;
5. aggiornare `updated_at`, `verified_at` generale e `verified_at` di ogni promozione controllata; `inserted_at` va scritto solo alla prima inserzione e non cambia mai nelle riverifiche;
6. non inventare scadenze, spese minime o condizioni: usare `null` quando non sono dichiarate.

La pagina nasconde comunque automaticamente le promozioni non ancora iniziate o scadute, usando il fuso `Europe/Rome`, e ordina inizialmente per `inserted_at` più recente; il pulsante Promozioni in scadenza riordina per scadenza più vicina.

## Schema

```json
{
  "updated_at": "2026-12-24T13:00:00+01:00",
  "verified_at": "2026-12-24T13:00:00+01:00",
  "promotions": [
    {
      "id": "partner-offerta-2026",
      "partner": "Nome partner",
      "category": "Categoria",
      "title": "Titolo breve",
      "description": "Descrizione chiara, senza HTML",
      "discount_label": "-10%",
      "codes": [
        { "code": "CODICE10", "label": "Web e app" }
      ],
      "starts_at": null,
      "expires_at": "2027-01-31T23:59:59+01:00",
      "min_spend": null,
      "booking_period": null,
      "travel_period": null,
      "terms": ["Condizione essenziale"],
      "affiliate_url": "https://link-affiliato-esatto.example/",
      "image_url": "https://raw.githubusercontent.com/gipacu83/orizzonti-viaggi-promozioni/main/immagini/partner.svg",
      "image_alt": "Nome partner",
      "source_label": "Pagina ufficiale del partner",
      "verified_at": "2026-12-24T13:00:00+01:00",
      "inserted_at": "2026-12-24T13:00:00+01:00",
      "featured": false
    }
  ]
}
```

Regole dei campi:

- `id`: stabile, minuscolo, con trattini; non cambiarlo a ogni aggiornamento.
- date: ISO 8601 con timezone quando nota, altrimenti `null`.
- `codes`: array vuoto per sconti automatici o senza codice.
- `min_spend`, `booking_period`, `travel_period`: testo breve oppure `null`.
- `terms`: massimo 8 punti brevi, senza HTML.
- `affiliate_url`: solo HTTPS e solo link affiliato di Orizzonti Viaggi.
- `image_url`: solo HTTPS sotto la cartella `immagini/` raw di questo repository.
- tutti i testi sono trattati come testo semplice e vengono escapati dalla pagina.

## Immagini SVG con JPG/PNG incorporato

Il connettore GitHub usato per gli aggiornamenti accetta file UTF-8. Per questo le immagini raster non vengono caricate come `.jpg` o `.png` binari: ogni file in `immagini/` è un SVG UTF-8 valido che incorpora il JPG ottimizzato in base64 dentro un elemento `<image>`.

Per una nuova immagine:

1. ridimensionarla senza deformarla, lato massimo consigliato 720 px;
2. convertirla in JPG ottimizzato, oppure PNG se serve trasparenza;
3. incorporarla in un SVG con `viewBox` uguale alle dimensioni reali e `preserveAspectRatio="xMidYMid meet"`;
4. salvare il file come `immagini/nome-partner.svg`;
5. puntare `image_url` all’URL raw GitHub del file SVG.

Non usare immagini hotlinkate dalle newsletter e non inserire pixel di tracciamento.

## Codici raggruppati per partner

I codici dello stesso partner vanno in un unico blocco/card (es. tutti i codici Holafly insieme). Ogni codice in `codes[]` porta la propria `expires_at` (e `starts_at`/`affiliate_url` se diversi dal blocco): la pagina mostra la scadenza vicino a ogni codice e il feedback "Questo codice è ancora attivo?" è per singolo codice, non per tutto il blocco. Dopo 5 "No" si nasconde solo quel codice; la card sparisce solo se non resta nessun codice visibile. Le promozioni senza codice mantengono il feedback sul blocco.
