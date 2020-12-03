# Windowskäyttöliittymä

Käyttöliittymän virkistyksessä käytetään luokkaa [hippo.cs](https://github.com/MikaVainio/Dokumentointi/blob/main/hippo.cs)

Kaikki tietokantanyhteydet on luotu käyttämällä Windows autentikaatiota seuraavalla tavalla
```c#
 // Muodostetaan yheys tietokantaan
             
            using (SqlConnection sqlConnection = new SqlConnection("Data Source=sql1.testaus.intra; Initial Catalog=Käyttäjätiedot; Integrated Security=True"))
```

Omat työtunnit saadaan näkymästä `OmatTyot` seraavan koodin avulla
```sql
SELECT * 
FROM dbo.OmatTyot
WHERE kayttajatunnus = SUSER_NAME()
```