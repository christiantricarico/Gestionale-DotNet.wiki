# Creazione del database locale

Aggiungere nel file secret.json la seguente connection string:
`"ConnectionStrings": {
  "SqlServerDefault": "Server=localhost\\sqlexpress;Database=GdnDev;Trusted_Connection=True;MultipleActiveResultSets=true;TrustServerCertificate=true;"
}`

Settare il progetto _Gdn.Web.Api_ come progetto di avvio.
Settare nella Package Manager Console il progetto _Gdn.Persistence_ come progetto di default.
Eseguire il comando `Update-Database`