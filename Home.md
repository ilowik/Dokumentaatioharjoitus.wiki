# Järjestelmädokumenttien luominen
Järjestelmädokumenttien tarkoitus on kertoa toiselle ammattilaiselle, miten järjestelmä voidaan tarvittaessa asentaa uudelleen. Se ei ole yksityiskohtainen asennusohje:oletetaan että ammattilainen osaa perusasiat. Tärkeää on kertoa oletusasetuksista poikkeavat asetukset. 
![gcgfcg'](https://github.com/ilowik/Dokumentaatioharjoitus/assets/142008994/978623b9-072f-4609-9771-7124f827849b)

Joskus on tarpeen tehdä yksityiskohtaisia käyttöohjeita joissa kaikki työvaiheet kuvatan niissä voi käyttää kuvaruutukaappauksia niiden huono puoli on kuitenkin se ettei niiden perusteella voi tehdä hakuja laajasta dokumentista

| Asetus | Arvo |
|---|---|
RAM | 4 GB
FDD | 60 GB
CPU core | 4

```powershell
$Tiedosto = "C:\users\ADM\Documents\newusers\csv"
$UudetKäyttäjät = Get - ADuser -filter *
```