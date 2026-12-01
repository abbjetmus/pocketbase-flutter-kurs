# 2b. Objektorienterad programmering

I [kapitel 2](02-dart-grunder.md) skrev du klassen `Post`. Nu lär du dig mer
om klasser.

Flutter är byggt av klasser. `Text`, `Container` och `ListView` är klasser.
När du skriver `Text('Hej')` skapar du ett **objekt** av klassen `Text`.

Har du undrat över de här sakerna?

- Varför skriver man `Text('Hej')` utan namn, men `Container(child: ...)` med
  namn?
- Varför har `ListView.builder(...)` en punkt i namnet?
- Vad betyder `extends` och `super.key` i våra egna widgets?

Det får du svar på här. Vi använder djur som exempel, för det är lättare att
förstå än widgets.

## Klass och objekt

En **klass** är en ritning. Ett **objekt** är en sak som byggs efter ritningen.
Klassen `Animal` beskriver vad alla djur har. Fido och Misse är två objekt.

```dart
class Animal {
  // Fält: det som varje djur har
  final String name;
  final int age;

  // Konstruktor: så skapar man ett djur
  Animal(this.name, this.age);

  // Metod: något djuret kan göra
  String describe() {
    return '$name är $age år';
  }
}

void main() {
  final fido = Animal('Fido', 3);
  final misse = Animal('Misse', 5);

  print(fido.describe()); // Fido är 3 år
  print(misse.name);      // Misse
}
```

| Del | Vad det är |
|-----|------------|
| **Fält** | En variabel som hör till objektet, till exempel `name` |
| **Konstruktor** | En funktion som skapar objektet. Den heter samma sak som klassen |
| **Metod** | En funktion som hör till objektet, till exempel `describe()` |

💡 Klassnamn börjar med **stor** bokstav (`Animal`). Variabler och metoder
börjar med liten bokstav (`fido`, `describe`).

## Konstruktor med vanliga parametrar

I `Animal(this.name, this.age)` har parametrarna inget namn när man anropar
konstruktorn. De kallas **positionella** parametrar, för det är **ordningen**
som avgör vad som är vad.

```dart
final fido = Animal('Fido', 3); // name = 'Fido', age = 3
// Animal(3, 'Fido');           // FEL: ordningen är fel
```

Det fungerar bra med en eller två parametrar. Men tänk dig den här raden:

```dart
Animal('Fido', 3, 'brun', true, false);
```

Vad betyder `true` och `false`? Det går inte att se.

## Konstruktor med namngivna parametrar

Sätter du parametrarna inom `{ }` blir de **namngivna**. Då skriver man namnet
när man skapar objektet:

```dart
class Animal {
  final String name;
  final int age;

  Animal({required this.name, this.age = 0});
}

void main() {
  final fido = Animal(name: 'Fido', age: 3);
  final misse = Animal(age: 5, name: 'Misse'); // ordningen spelar ingen roll
  final pluto = Animal(name: 'Pluto');         // age blir 0
}
```

- `required` betyder att parametern **måste** anges.
- `this.age = 0` betyder att `age` är **valfri**. Skriver man inget blir den `0`.

⚠️ En namngiven parameter som inte är `required` måste ha ett standardvärde
(`= 0`) eller kunna vara `null` (`String?`). Annars vet Dart inte vad fältet ska
innehålla.

## Båda sorterna på samma gång

Man kan blanda. Positionella parametrar skrivs först, sedan de namngivna inom
`{ }`:

```dart
class Animal {
  final String name;
  final int age;

  Animal(this.name, {this.age = 0});
}

void main() {
  final fido = Animal('Fido', age: 3);
  final misse = Animal('Misse'); // age blir 0
}
```

## Så är `Text` och `Container` byggda

Nu kan vi förstå Flutter. Så här ser `Text` och `Container` ut, lite förenklat
(koden går inte att köra i DartPad):

```dart
class Text {
  final String data;
  final TextStyle? style;
  final int? maxLines;

  Text(this.data, {this.style, this.maxLines});
}

class Container {
  final Color? color;
  final EdgeInsets? padding;
  final Widget? child;

  Container({this.color, this.padding, this.child});
}
```

| Widget | Hur den är byggd | Varför |
|--------|------------------|--------|
| `Text('Hej', maxLines: 2)` | Texten är positionell, resten namngivet | En `Text` behöver **alltid** en text, och det är självklart vad den är |
| `Container(color: ..., child: ...)` | Allt är namngivet | Inget är obligatoriskt, och det finns många val. Med namn går koden att läsa |

💡 **Tumregeln i Flutter:** Det som alltid behövs och är självklart har inget
namn, till exempel texten i `Text('Hej')` och ikonen i `Icon(Icons.home)`. Allt
annat är namngivet. `child` och `children` är alltid namngivna.

## Namngivna konstruktorer

En klass kan ha **flera** konstruktorer. De extra konstruktorerna får ett eget
namn efter en punkt:

```dart
class Animal {
  final String name;
  final int age;

  Animal(this.name, this.age);

  // Ett nyfött djur är alltid 0 år
  Animal.baby(this.name) : age = 0;
}

void main() {
  final fido = Animal('Fido', 3);
  final pluto = Animal.baby('Pluto');
  print(pluto.age); // 0
}
```

`: age = 0` betyder "sätt `age` till `0` när objektet skapas".

Det är exakt det som händer i Flutter:

| Kod | Vad den gör |
|-----|-------------|
| `ListView(children: [...])` | Vanliga konstruktorn. Du skriver alla barn själv |
| `ListView.builder(itemCount: ..., itemBuilder: ...)` | En namngiven konstruktor. Den bygger barnen åt dig, ett i taget |
| `EdgeInsets.all(16)` | Lika mycket luft på alla sidor |
| `EdgeInsets.symmetric(horizontal: 16)` | Luft bara till vänster och höger |
| `Post.fromJson(json)` | Din egen konstruktor från kapitel 2 |

Lägg märke till att `EdgeInsets.all(16)` har en positionell parameter, medan
`EdgeInsets.symmetric(horizontal: 16)` har en namngiven. Även namngivna
konstruktorer kan ha båda sorternas parametrar.

## Arv

En hund **är ett** djur. En katt **är ett** djur. Båda har namn och ålder. I
stället för att skriva samma kod två gånger låter vi `Dog` och `Cat` **ärva**
från `Animal`. Då får de allt som `Animal` har.

```dart
class Animal {
  final String name;
  final int age;

  Animal(this.name, this.age);

  String sound() {
    return '...';
  }

  String describe() {
    return '$name är $age år och säger ${sound()}';
  }
}

class Dog extends Animal {
  Dog(super.name, super.age);

  @override
  String sound() {
    return 'Voff!';
  }
}

class Cat extends Animal {
  final bool indoor; // bara katter har det här fältet

  Cat(super.name, super.age, {this.indoor = true});

  @override
  String sound() {
    return 'Mjau!';
  }
}

void main() {
  final fido = Dog('Fido', 3);
  final misse = Cat('Misse', 5, indoor: false);

  print(fido.describe());  // Fido är 3 år och säger Voff!
  print(misse.describe()); // Misse är 5 år och säger Mjau!
  print(misse.indoor);     // false
}
```

| Kod | Betyder |
|-----|---------|
| `class Dog extends Animal` | `Dog` ärver från `Animal`. `Animal` kallas **föräldraklass** |
| `super.name` | Skicka `name` vidare till föräldrans konstruktor |
| `@override` | Byt ut en metod som föräldern redan har |
| `final bool indoor;` | En barnklass kan också ha egna, nya fält |

`Dog` har ingen egen `describe()`, men den fungerar ändå. Den ärvs från
`Animal`.

Eftersom en hund **är ett** djur kan hundar och katter ligga i samma lista:

```dart
final List<Animal> animals = [Dog('Fido', 3), Cat('Misse', 5)];

for (final animal in animals) {
  print('${animal.name} säger ${animal.sound()}');
}
// Fido säger Voff!
// Misse säger Mjau!
```

## Arv i Flutter

Från kapitel 3 skriver du egna widgets som ser ut så här:

```dart
class PostCard extends CompositionWidget {
  const PostCard({super.key, required this.post});

  final Post post;

  @override
  Widget Function(BuildContext) setup() {
    // ...
  }
}
```

Nu känner du igen allt:

- `extends CompositionWidget`: `PostCard` ärver allt som en widget behöver.
- `{super.key, required this.post}`: namngivna parametrar. `key` skickas
  vidare till föräldern. Därför skapar man kortet med `PostCard(post: post)`.
- `@override`: vi byter ut föräldrans `setup()` mot vår egen.
- `const` framför konstruktorn gör att Flutter kan skapa widgeten en gång och
  återanvända den. Det fungerar när alla fält är `final`.

Alla widgets i Flutter ärver till slut från klassen `Widget`. Därför kan en
`Column(children: [...])` innehålla både `Text`, `Icon` och din `PostCard`.
`children` är en `List<Widget>`, på samma sätt som `animals` var en
`List<Animal>`.

## Sammanfattning

| Kod | Betyder |
|-----|---------|
| `Animal('Fido', 3)` | Positionella parametrar. Ordningen spelar roll |
| `Animal(name: 'Fido', age: 3)` | Namngivna parametrar. Parametrarna skrivs inom `{ }` i konstruktorn |
| `Animal.baby('Pluto')` | En namngiven konstruktor, som `ListView.builder` |
| `class Dog extends Animal` | `Dog` ärver allt från `Animal` |
| `super.name` | Skickar värdet vidare till föräldrans konstruktor |
| `@override` | Byter ut en metod från föräldern |

## Övningar

Gör övningarna 2b.1–2b.5 i <https://dartpad.dev>.

**2b.1** Skapa en klass `Animal` med fälten `name` (`String`) och `age` (`int`).
Konstruktorn ska ha positionella parametrar: `Animal('Fido', 3)`. Lägg till en
metod `describe()` som returnerar `'Fido är 3 år'`. Skapa två djur och skriv ut
`describe()` för båda.

**2b.2** Ändra konstruktorn i 2b.1 så att den har **namngivna** parametrar.
`name` ska vara `required` och `age` ska vara valfri med standardvärdet `0`.
Skapa `Animal(name: 'Pluto')` och skriv ut `Pluto är 0 år`.

**2b.3** Lägg till en namngiven konstruktor `Animal.unknown()` i klassen från
2b.2. Den ska skapa ett djur som heter `'Okänd'` och är `0` år. Skriv ut
`describe()` för ett sådant djur.

**2b.4** Utgå från `Animal` i 2b.1 (positionella parametrar). Lägg till en metod
`sound()` som returnerar `'...'`. Skapa klasserna `Dog` och `Cat` som ärver från
`Animal` och byter ut `sound()` mot `'Voff!'` och `'Mjau!'`. Lägg en hund och en
katt i en `List<Animal>` och skriv ut till exempel `Fido säger Voff!` med en
`for`-loop.

**2b.5** Skapa klassen `Bird` som också ärver från `Animal`. Den ska ha ett
eget fält `canFly` (`bool`) som är en namngiven parameter med standardvärdet
`true`. Skapa `Bird('Pingu', 2, canFly: false)` och skriv ut
`Pingu kan inte flyga`.

**2b.6** Den här övningen gör du utan dator. Titta på Flutter-koden nedan. För
varje rad: vilka parametrar är positionella, vilka är namngivna, och används en
namngiven konstruktor?

```dart
Text('Hej Kvittra!', maxLines: 1)
Container(color: Colors.blue, child: Text('Hej'))
ListView.builder(itemCount: 3, itemBuilder: (context, index) => Text('$index'))
EdgeInsets.all(16)
Icon(Icons.favorite, color: Colors.red)
```

Lösningar finns i [losningar.md](losningar.md#kapitel-2b--objektorienterad-programmering).

Nästa kapitel: [Widgets och layout](03-widgets-och-layout.md)
