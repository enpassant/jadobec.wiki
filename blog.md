Az absztrakció olyan, mint a kétélű fegyver. Életmentő ha jól használjuk, de az életünket veszélyezteti, ha visszafelé sül el :smile:

**absztrakció**

Elvonatkoztatás, elvonás, lényeges tulajdonságok kiemelése, elkülönítése.

Ha jól használjuk, akkor olyan, mint a karikatúra, könnyen megérti mindenki, hogy mi volt a művész szándéka.
Ha rosszul, akkor olyan, mint az [absztrakt festmény](https://hu.wikipedia.org/wiki/Absztrakt_m%C5%B1v%C3%A9szet#/media/File:Kandinsky_-_Jaune_Rouge_Bleu.jpg), mindenki mást ért alatta.

A kulcs abban van, hogy mit tekintünk lényegesnek, mit emelünk ki. A programozásban is vannak absztrakciók, ahol a lényeg kicsit félremegy és ezért többet ártanak, mint amennyit használnak. Most az egyik ilyenről lesz szó, az ORM-ről.

## Mi a baj az ORM-mel?

Rengeteg cikk foglalkozik az ORM problémáival:
* [The Vietnam of Computer Science](http://blogs.tedneward.com/post/the-vietnam-of-computer-science/)
* [ORM is an anti-pattern](http://seldo.com/weblog/2011/08/11/orm_is_an_antipattern)
* [How Hibernate Almost Ruined My Career](https://www.toptal.com/java/how-hibernate-ruined-my-career)
* [ORM Is an Offensive Anti-Pattern](https://www.yegor256.com/2014/12/01/orm-offensive-anti-pattern.html)

**Címszavakban** (lásd részletesen az első cikkben)
* The Object-Relational Impedence Mismatch
* The Object-to-Table Mapping Problem
* The Schema-Ownership Conflict
* The Dual-Schema Problem
* Entity Identity Issues
* The Data Retrieval Mechansim Concern
* The Partial-Object Problem and the Load-Time Paradox

### Mi lehet a lényeg az ORM-nél?

A kérdés nehéz, mivel az eredmény inkább hasonlít egy absztrakt festményre, mint egy karikatúrára.
Talán:
1. az objektumok és a relációs adatok egyszeri és általános összerendelése,
2. a programozók elől a relációs adatkezelés elrejtése (pl. SQL),
3. csak a domain modellre és business logikára kelljen összpontosítani.

Sajnos a tapasztalatunk és a kritikák alapján látjuk, hogy nem jó tulajdonságok lettek lényegesnek kiemelve.

### Mik lehetnek a lényeges elemek?

1. külön fejleszthető legyen a relációs rész és az adatmodell rész,
2. érthetőség megkönnyítése,
3. egyszerű legyen,
4. kombinálható legyen (mint a lego),
5. karbantarthatóság növelése,
6. tesztelés megkönnyítése.

Ezek a célok szöges ellentétben állnak az ORM céljaival! Itt az ORM pontjai nem célok, sőt!

Ezen célok figyelembevételével fejlesztettem egy kis relációs adatbázis kezelő modult, ez a jadobec.

# Jadobec

Célok és megvalósításuk:

## 1. Külön fejleszthető legyen a relációs rész és az adatmodell rész

A megvalósítás lényege, hogy nem rejtjük el a relációs részt (sql), csak nagyon leegyszerűsítjük annak használatát. Pl.:
```java
Repository.query(
    "SELECT id_user, name FROM user ORDER BY name",
    rs -> User.of(rs.getInt(1), rs.getString(2))
);
```

## 2. Érthetőség megkönnyítése

Itt az elsődleges, hogy semmilyen esetben sem dobunk exceptiont, minden hibát kezelünk. Erre való az `Either` és a `Failure` osztály. Pl.:
```java
final Either<Failure, User> expectedUser = User.of(2, "Jane Doe");
```

Mindent explicit meg kell adni, pl. a tranzakciókat is:
```java
Repository.transaction(() ->
    createDb().then(
        insertData()
    )
);
```
Itt a `createDb` és az `insertData` egy tranzakcióban fog futni.

## 3. Egyszerű legyen

## 4. Kombinálható legyen (mint a lego)

## 5. Karbantarthatóság növelése

## 6. Tesztelés megkönnyítése
