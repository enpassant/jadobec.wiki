Az absztrakció olyan, mint a kétélű fegyver. Életmentő ha jól használjuk, de az életünket veszélyezteti, ha visszafelé sül el :smile:

**absztrakció**

Elvonatkoztatás, elvonás, lényeges tulajdonságok kiemelése, elkülönítése.

Ha jól használjuk, akkor olyan, mint a karikatúra, könnyen megérti mindenki, hogy mi volt a művész szándéka.
Ha rosszul, akkor olyan, mint az [absztrakt festmény](https://hu.wikipedia.org/wiki/Absztrakt_m%C5%B1v%C3%A9szet#/media/File:Kandinsky_-_Jaune_Rouge_Bleu.jpg), mindenki mást ért alatta és legtöbbször fogalmunk sincs, hogy mi is akar az lenni.

A kulcs abban van, hogy mit tekintünk lényegesnek, mit emelünk ki. A programozásban vannak olyan absztrakciók, ahol a lényeg kicsit félremegy és ezért többet ártanak, mint amennyit használnak. Most az egyik ilyenről lesz szó, az ORM-ről.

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

**Miért jó az SQL?**
* [How Modern SQL Databases Come up with Algorithms that You Would Have Never Dreamed Of by Lukas Eder](https://www.youtube.com/watch?v=wTPGW1PNy_Y)
* [Why SQL Is Neither Legacy, nor Low-Level, nor Difficult, nor the Wrong Place for (Business) Data Logic, but Is Simply Awesome!](https://www.vertabelo.com/blog/notes-from-the-lab/why-sql-is-neither-legacy-nor-low-level-but-simply-awesome)
* [Modern SQL in Open Source and Commercial Databases](https://de.slideshare.net/MarkusWinand/modern-sql)
* [Ten SQL Tricks that You Didn’t Think Were Possible (Lukas Eder)](https://www.youtube.com/watch?v=mgipNdAgQ3o)

### Mi lehet a lényeg az ORM-nél?

A kérdés nehéz, mivel az eredmény inkább hasonlít egy absztrakt festményre, mint egy karikatúrára.
Talán:
1. az objektumok és a relációs adatok egyszeri és általános összerendelése,
2. a programozók elől a relációs adatkezelés elrejtése (pl. SQL),
3. csak a domain modellre és business logikára kelljen összpontosítani.

Sajnos a tapasztalatunk és a kritikák alapján látjuk, hogy nem jó tulajdonságok lettek lényegesnek kiemelve.

### Mik lehetnek a lényeges elemek?

1. külön fejleszthető legyen a relációs rész és a kód rész (adatmodell, business logika),
2. érthetőség megkönnyítése,
3. egyszerű legyen,
4. kombinálható legyen (mint a lego),
5. karbantarthatóság növelése,
6. tesztelés megkönnyítése.

Ezek a célok szöges ellentétben állnak az ORM céljaival! Itt az ORM pontjai nem célok, sőt!

Ezen célok figyelembevételével fejlesztettem egy kis relációs adatbázis kezelő modult, ez a jadobec.

# Jadobec

Célok és megvalósításuk:

## 1. Külön fejleszthető legyen a relációs rész és a kód rész (adatmodell, business logika)

Ez a legfontosabb cél, mivel az ORM-nél látott problémák legnagyobb részét megszünteti.

A megvalósítás lényege, hogy nem rejtjük el a relációs részt, csak nagyon leegyszerűsítjük annak használatát. Meg kell adni az SQL-t, a lekérdezés eredményét explicit map-elni kell. Pl.:
```java
Repository.querySingle(
    "SELECT id_user, name FROM user WHERE id_user=? ORDER BY name",
    rs -> User.of(rs.getInt(1), rs.getString(2)),
    idUser
);
```

Ezáltal teljesen külön fejlődhet a relációs rész és kód rész, mert egyiknek sincs szoros ráhatása a másikra. Elfelejthetjük a `database first`, vagy `code first` megközelítéseket, akár mind a kettőt egymás mellett tervezhetjük, fejleszthetjük vagy akár módosíthatjuk.

## 2. Érthetőség megkönnyítése

Itt az elsődleges, hogy semmilyen esetben sem dobunk exceptiont, minden hibát kezelünk. Erre való az `Either` és a `Failure` osztály. Pl.:
```java
final Either<Failure, User> expectedUser = User.of(2, "Jane Doe");
```

Mindent explicit meg kell adni, pl. a tranzakciókat is:
```java
private static final DbCommand<Integer> createAndFill =
    Repository.transaction(() ->
        createDb().then(
            insertData()
        )
    );
```
Itt a `createDb` és az `insertData` egy tranzakcióban fog futni.

A harmadik nagyon fontos dolog, hogy segíti, sőt inspirálja az immutable adatok használatát, illetve az alkalmazás adatszerkezetek validálását, a fellépő hibák explicit, de könnyű kezelését.

## 3. Egyszerű legyen

A **mi** kerüljön előtérbe, a **hogyan** legyen rejtve. 
Korábban már láttunk erre példát a lekérdezésnél (1.), illetve a tranzakciókezelésnél (2.), illetve a következő pontokban szereplő példák is mind ezt támasztják alá.
Az nem érdekel minket, hogy hogyan lesz futtatva a lekérdezés, hogyan hívódik meg az eredmény mappelése, illetve hogyan lesznek a paraméterek feloldva, hiba esetén hová ugrik el (sehova!). Minket csak az érdekel, hogy mi a lekérdezés, mi a mappelő függvény, illetve mik a paraméterek.

## 4. Kombinálható legyen (mint a lego)

A kombinálhatóságért elsődlegesen a `DbCommand` osztály felel.
```java
public interface DbCommand<T> extends Function<Connection, Either<Failure, T>>
```

Ez gyakorlatilag egy függvény, ami egy `Connection`-höz egy visszatérési értéket rendel, ami lehet hibaérték vagy rendes érték. A `DbCommand` fel van ruházva egy pár segéd metódussal, aminek segítségével ezeket egymással vagy más függvényekkel könnyedén kombinálhatjuk. Korábban láttuk a tranzakciónál a `createDb` és az `insertData` metódusok hogyan voltak kombinálva (`then`-nel). Így néznek ki:
```java
private static DbCommand<Integer> createDb() {
    return Repository.batchUpdate(
        "CREATE TABLE user(" +
            "id_user INT auto_increment, " +
            "name VARCHAR(50) NOT NULL " +
        ")",
        "CREATE INDEX user_name ON user(name)",
        "CREATE TABLE email(" +
            "id_email INT auto_increment, " +
            "id_user INT NOT NULL, " +
            "email VARCHAR(50) NOT NULL, " +
            "importance INT NULL, " +
            "validated BOOLEAN NOT NULL " +
        ")",
        "CREATE INDEX email_email ON email(email)"
    );
}

private static DbCommand<Integer> insertData() {
    return Repository.batchUpdate(
        "INSERT INTO user(id_user, name) VALUES(1, 'John Doe')",
        "INSERT INTO email(id_user, email, validated) " +
        "  VALUES(1, 'john.doe@doe.com', '0')",
        "INSERT INTO email(id_user, email, validated) " +
        "  VALUES(1, 'john@doe.com', '1')",
        "INSERT INTO user(id_user, name) VALUES(2, 'Jane Doe')",
        "INSERT INTO email(id_user, email, validated) " +
        "  VALUES(2, 'jane.doe@doe.com', '1')",
        "INSERT INTO email(id_user, email, validated, importance) " +
        "  VALUES(2, 'jane@doe.com', '0', 1)",
        "INSERT INTO email(id_user, email, validated) " +
        "  VALUES(2, 'janedoe@doe.com', '1')",
        "INSERT INTO user(id_user, name) VALUES(3, 'Jake Doe')"
    );
}
```

A `Repository.transaction` eredménye is egy `DbCommand`, így az további más függvényekkel kombinálható.

Itt van egy másik példa, aminek az eredménye szintén egy `DbCommand`:
```java
queryNumericData()
    .map(items -> items
        .filter(record ->
            record.fieldOrElse("title", "").equals("sin(x)")
        )
        .peek(log(Level.FINEST, "sin(x) values: {0}"))
        .map(NumericTest::calcReciprocal)
        .peek(log(Level.FINEST, "Calculated 1/sin(x) values: {0}"))
        .filter(NumericTest::isFieldYIsRight)
        .peek(log(Level.FINEST, "Filtered 1/sin(x) right values: {0}"))
        .map(NumericTest::mapFieldYRight)
        .reduce(BigDecimal::add)
    ).forEach(sum ->
        assertEquals(Optional.of(new BigDecimal(0)), sum)
    )
```

Itt is láthatjuk, hogy milyen könnyen és mennyi mindent kombinálhatunk (szűrés, mappelés, redukálás /összegzés/), és milyen egyszerűen logolhatunk is akár.

A `DbCommand` egy függvény (adat), ami nem csinál semmit, amíg nem alkalmazzuk egy `Connection`-re. Egy egy `DbCommand` összeállítása, tárolása teljesen elválhat az alkalmazásától.

## 5. Karbantarthatóság növelése

Ez a pont félig meddig feleslegesen szerepel, mert ez következik az összes többiből.

## 6. Tesztelés megkönnyítése

Az egyes adatbázis kezelő kódjainkat roppant egyszerűen tudjuk tesztelni.
Készítsünk egy memória Repository-t:
```java
private static Either<Failure, Repository> createRepository() {
    return Repository.create(
        "org.h2.jdbcx.JdbcDataSource",
        "SELECT 1",
        Tuple2.of("URL", "jdbc:h2:mem:")
    );
}
```
Készítsünk egy kis függvényt, ami megkönnyíti a tesztek írását:
```java
private static <T> void checkDbCommand(DbCommand<T> testDbCommand) {
    final Either<Failure, T> repositoryOrFailure = createRepository()
        .flatMap(repository ->
            repository.use(
                testDbCommand
            )
        );

    assertTrue(
        repositoryOrFailure.toString(),
        repositoryOrFailure.right().isPresent()
    );
}
```
Létrehoz egy repositoryt, majd a paraméterben kapott `DbCommand`-ot futtatja, az eredményt ellenőrzi, hogy helyes értéket adott-e vissza.

Ezek után egy teszt megírása roppant egyszerű:
```java
@Test
public void testTempUsers() {
    final List<Either<Failure, User>> expectedUsers = Arrays.asList(
        User.of(3, "Jake Doe"),
        User.of(2, "Jane Doe"),
        User.of(1, "John Doe")
    );

    checkDbCommand(
        createAndFill.then(
            queryUsers()
        ).forEach(users ->
            assertArrayEquals(
                expectedUsers.toArray(),
                users.collect(Collectors.toList()).toArray()
            )
        )
    );
}
```
Összeállítjuk az elvárt kimenetet, majd a `checkDbCommand` segítségével futtatjuk és ellenőrizzük a kívánt adatbázis parancsunkat. Ebben az esetben létrehozzuk a korábban látott `user` és `email` táblákat, indexeket rakunk rájuk, feltöltjük teszt adatokkal, mindezt tranzakciósan, majd lekérdezzük a felhasználókat. Az eredményül kapott `stream`-et listává alakítjuk, majd ellenőrizzük, hogy megfelelő választ kaptunk-e.

A sebességre sem lesz panaszunk. Pl. a `ContactTest` teszt osztályban 5 hasonló teljes teszt található -, adatbázis létrehozással, feltöltéssel és lekérdezéssel -, a laptopomon mindezt 0,2 másodperc alatt futtatja.