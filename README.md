# Cos'è una chloropleth? 

## A cosa serve ?
- visualizzare distribuzioni geografiche di dtai statistici
- Confrontare aree sullo stesso indicatore (densità, tasso percentuale) 
- Identificare *patterm* spaziali: cluster, gradienti, anomalie

## Buone pratiche 
-  palette sequenziali per dati ordinati (es. densità di popolazione)
- Usa palette divergenti per dati con un punto neutro (es. variazione percentuale)
- Normalizza per area o popolazione, altrimenti la mappa mostra solo dove vivono le persone
- Indica sempre unità di misura e fonte dei dati

## Librerie principali in R

## Tabella 

| Libreria       |    Scopo       |
|----------------|----------------|
| sf             | geometrie vettoriali (shapefile, GeojSON,....)|
|ggplot2         | visualizzazione, mappe via geom_sf()|
|tmap| mappe tematiche, statiche e interattive |
| leflet | mappe interattive in HTML|
