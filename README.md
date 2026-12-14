# Vitali Ecorecuperi – nuovo sito

Rifacimento del sito di **Vitali Ecorecuperi Srl** (Via Francesca 50, 24040 Ciserano BG), oggi su https://www.vitaliecorecuperi.it/.

Sito statico in una sola pagina (`index.html`), senza dipendenze: HTML, CSS e JavaScript scritti a mano, font Inter da Google Fonts.

## Struttura

```
index.html   pagina completa (stili e script inclusi)
*.jpg        foto del sito
```

## Sezioni

1. Apertura con logo animato (la V tagliata e il triangolo di rame che si solleva) e titolo "Il metallo non finisce. Torna."
2. Foto del piazzale che si allarga scorrendo e nastro dei metalli
3. Frase manifesto che si accende parola per parola
4. Il viaggio del metallo: ritiro, lavorazione, separazione, fonderia
5. Tavola dei metalli interattiva
6. L'azienda: numeri, certificazioni ISO, mezzi, gare pubbliche
7. Servizi in scorrimento orizzontale
8. Certificazioni e documenti scaricabili
9. Contatti e modulo di richiesta quotazione

## Brand

| | |
|---|---|
| Frase | Il metallo non finisce. Torna. |
| Nero acciaio | `#0a0d10` |
| Grigio chiaro | `#f5f5f7` |
| Rame | `#c4652c` (chiaro `#f0a172`, scuro `#8f3f17`) |
| Font | Inter, titoli 800–900 |

Logo (SVG):

```html
<svg viewBox="0 0 48 48"><path d="M3 14h11l10 22 10-22h11v32H3z" fill="#fff"/><path d="M14 5h20L24 27z" fill="#c4652c"/></svg>
```

## Da fare prima della messa online

- [ ] Sostituire le foto (i file .jpg) (generate con AI, provvisorie) con foto vere dell'azienda, stesse inquadrature e stessi nomi file
- [ ] Confermare con l'azienda i 4 passaggi del ritiro
- [ ] Confermare la frase "0 carichi che entrano senza controllo della radioattività"
- [ ] Collegare il modulo a un servizio di invio (es. Formspree): oggi prepara solo un'email
- [ ] Caricare i PDF delle certificazioni (oggi i link puntano all'area download del vecchio sito)
- [ ] Controllo finale: telefono, accessibilità, testi

## Pubblicazione

Si può pubblicare gratis con GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.
