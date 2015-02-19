questioni riscontrate nel passaggio del nuovo server

Orologio sincornizzato con calvin e sincronizzato correttamente

anche se le pagine erano marcate con la validazione impostata a false venivano generati cmq degli errori perche' mancava la direttiva nel w/c

    <httpRuntime targetFramework="4.5.1" requestValidationMode="2.0"/>

in particolare 

    requestValidationMode="2.0"

è stato aggiunto nei permessi il gruppo users in lettura sulla cartella wwwesami
dato che deve scrivere nella root in wwwesami il gruppo user ha anche permessi di scrittura

è stato impostato il reciclo programmato alle 4 di notte

ricordarsi di modificare le impostazioni del locale del server, sia in pannello di controllo che su iis nella sezione .net globalization
