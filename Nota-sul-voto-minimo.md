Per la correzione tipo 2 è possibile utilizzare il campo minValue della tabella domande. se il campo è null il voto è calcolato come sommatoria del valore delle opzioni selezionate:

    sum(selOpzWeight)

altrimenti, se valorizzato il voto viene calcolato come:

    max(sum(selOpzWeight), minValue)

