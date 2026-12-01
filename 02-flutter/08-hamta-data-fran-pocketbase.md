# 8. Hämta data från PocketBase

Hittills har alla inlägg varit påhittade och skrivna direkt i koden. Nu hämtar
vi de riktiga inläggen från **din egen PocketBase**, den Kvittra du byggde i
modul 01.

```
  Appen i Chrome                          PocketBase
┌────────────────┐   "ge mig posts"     ┌──────────────────────┐
│                │ ───────────────────► │ http://127.0.0.1:8090│
│   Kvittra      │                      │                      │
│                │ ◄─────────────────── │ users, posts, ...    │
└────────────────┘   inläggen som JSON  └──────────────────────┘
```

## Starta PocketBase

Öppna mappen `kvittra-pb` från modul 01, öppna en terminal där och skriv:

```powershell
.\pocketbase serve
```

Gå till <http://127.0.0.1:8090/_/> och kontrollera att `posts` har de sex
inläggen från modul 01. Låt terminalen vara öppen medan du kör appen.

## Paketet pocketbase

PocketBase har ett eget paket för Dart. Det sköter allt prat med servern åt
dig. Stoppa appen och skriv i terminalen i projektet `kvittra`:

```powershell
flutter pub add pocketbase
```

Starta sedan appen igen med `F5`.

Skapa sedan en fil med **en** anslutning som hela appen använder:

```dart
// lib/data/pocketbase.dart
import 'package:pocketbase/pocketbase.dart';

final pb = PocketBase('http://127.0.0.1:8090');
```

💡 `127.0.0.1` betyder *din egen dator*. Både appen och PocketBase körs på din
dator, så appen hittar PocketBase på den adressen.

## Öppna databasen

I modul 01 (kapitel 9) satte du API-regler, så att bara den som är inloggad får
läsa och skriva. I Flutter-modulen hoppar vi över inloggningen. Därför öppnar vi
databasen, så att appen får läsa och skriva utan att logga in.

Gör så här för **alla fem** collections: `users`, `posts`, `comments`, `likes`
och `follows`.

1. Öppna kugghjulet på collectionen och välj fliken **API Rules**.
2. Lås upp alla fem regler: **List/Search**, **View**, **Create**, **Update**
   och **Delete**.
3. Töm textfältet i varje regel.
4. Klicka **Save changes**.

En tom regel betyder att **alla** får göra det.

⚠️ En öppen databas är bara okej på din egen dator när du övar. I en riktig app
loggar man in och använder regler, som i modul 01.

## Hur ser ett inlägg ut?

Så här ser ett inlägg ut när PocketBase skickar det. Med `expand: 'author'`
följer hela författaren med:

```json
{
  "id": "k3j2h1g4f5d6s7a",
  "author": "a1b2c3d4e5f6g7h",
  "title": "Höstpromenad",
  "body": "Löven har börjat gulna i parken.",
  "created": "2026-09-01 10:15:00.000Z",
  "expand": {
    "author": { "id": "a1b2c3d4e5f6g7h", "username": "anna", "name": "Anna Andersson" }
  }
}
```

- `author` är bara ett **id**. Det är relationen från modul 01.
- Användarnamnet finns i `expand.author.username`.

Paketet ger dig varje inlägg som en `RecordModel`. Vi lägger till en
konstruktor i `Post` som gör om en sådan till en `Post`, ungefär som
`fromJson` i kapitel 2:

```dart
// lib/models/post.dart (lägg till import överst och konstruktorn i klassen)
import 'package:pocketbase/pocketbase.dart';

  factory Post.fromRecord(RecordModel record) {
    return Post(
      id: record.id,
      author: record.get<String>('expand.author.username', '?'),
      title: record.get<String>('title'),
      body: record.get<String>('body'),
    );
  }
```

| Kod | Betyder |
|-----|---------|
| `record.id` | Inläggets id |
| `record.get<String>('title')` | Läs fältet `title` som en `String` |
| `record.get<String>('expand.author.username', '?')` | Läs inuti `expand` med punkter. Saknas värdet blir det `'?'` |

## Hämta inläggen

```dart
// lib/data/pocketbase.dart (lägg till)
import '../models/post.dart'; // överst i filen

Future<List<Post>> fetchPosts() async {
  try {
    final result = await pb.collection('posts').getList(
      page: 1,
      perPage: 20,
      sort: '-created', // nyaste först
      expand: 'author', // ta med författaren
    );

    final posts = <Post>[];
    for (final record in result.items) {
      posts.add(Post.fromRecord(record));
    }
    return posts;
  } on ClientException catch (e) {
    throw Exception(errorMessage(e));
  }
}
```

| Parameter | Betyder |
|-----------|---------|
| `page: 1, perPage: 20` | Hämta de första 20 inläggen |
| `sort: '-created'` | Sortera på `created`. `-` betyder nyaste först |
| `expand: 'author'` | Ta med hela användaren som `author` pekar på |
| `result.items` | Listan med inlägg i svaret |

### När något går fel

Om något går fel kastar paketet ett **`ClientException`**. Med `try` och
`on ClientException catch (e)` fångar vi felet och gör om det till en text som
användaren förstår. `e.statusCode` säger vad som hände:

```dart
// lib/data/pocketbase.dart (lägg till)
String errorMessage(ClientException e) {
  if (e.statusCode == 0) return 'Kunde inte nå PocketBase. Är den igång?';
  if (e.statusCode == 403) return 'Du får inte se det här. Kontrollera API-reglerna.';
  return 'Något gick fel (${e.statusCode})';
}
```

| `statusCode` | Betyder |
|--------------|---------|
| `0` | Fick inget svar alls. PocketBase är troligen inte igång |
| `400` | Något var fel i frågan |
| `403` | API-regeln säger nej |
| `404` | Det du frågade efter finns inte |

## Visa inläggen med onMounted

Nu ska inläggen synas i appen. Vi gör som i kapitel 6, "Async i onMounted":

1. Listan `posts` börjar **tom**.
2. När skärmen visas hämtar `onMounted` inläggen från PocketBase.
3. När svaret kommer sätter vi `posts.value` till den nya listan. Då körs
   builder-funktionen igen, och inläggen syns.

Byt ut innehållet i `lib/screens/feed_screen.dart`:

```dart
// lib/screens/feed_screen.dart
import 'package:flutter/material.dart';
import 'package:flutter_compositions/flutter_compositions.dart';
import 'package:go_router/go_router.dart';

import '../data/pocketbase.dart';
import '../models/post.dart';
import '../widgets/post_card.dart';

class FeedScreen extends CompositionWidget {
  const FeedScreen({super.key});

  @override
  Widget Function(BuildContext) setup() {
    final posts = ref(<Post>[]); // tom lista tills inläggen kommer

    onMounted(() async {
      posts.value = await fetchPosts(); // ny lista, skärmen uppdateras
    });

    return (context) => Scaffold(
          appBar: AppBar(title: const Text('Kvittra')),
          body: ListView.builder(
            padding: const EdgeInsets.all(8),
            itemCount: posts.value.length,
            itemBuilder: (context, index) {
              final post = posts.value[index];
              return PostCard(
                key: ValueKey(post.id),
                post: post,
                onTap: () => context.push('/posts/${post.id}'),
              );
            },
          ),
        );
  }
}
```

Jämfört med kapitel 7 har bara början ändrats:

| Kapitel 7 | Kapitel 8 |
|-----------|-----------|
| `final posts = ref(samplePosts);` | `final posts = ref(<Post>[]);` |
| – | `onMounted(() async { posts.value = await fetchPosts(); });` |

`<Post>[]` är en tom lista som ska innehålla `Post`. Utan `<Post>` vet Dart inte
vad listan ska innehålla.

Så här går det till när skärmen öppnas:

| När | `posts.value` | Skärmen visar |
|-----|---------------|---------------|
| Skärmen visas | `[]` | En tom lista |
| `onMounted` väntar på PocketBase | `[]` | En tom lista |
| Svaret kommer och `posts.value` får en ny lista | Sex inlägg | Sex inlägg |

Gör en hot restart. Inläggen från din PocketBase syns, med det nyaste först.

💡 Det är samma regel som i kapitel 5: skärmen uppdateras när du sätter ett
**nytt** värde med `=`. Därför fungerar `posts.value = await fetchPosts();`.

💡 Står det `@?` i stället för ett användarnamn? Då kom `expand` inte med.
Kontrollera att View-regeln för `users` är upplåst och tom.

## Visa att det laddar, och när något går fel

Just nu ser användaren en tom skärm medan appen väntar. Och är PocketBase
avstängd händer ingenting alls. Vi lägger till två `ref` till:

| `ref` | Betyder |
|-------|---------|
| `loading` | `true` medan vi väntar på svar |
| `error` | Felmeddelandet, eller `null` om allt gick bra |

Hämtningen flyttar vi till en egen funktion, `load`. Då kan knappen
**Försök igen** anropa samma funktion.

```dart
  @override
  Widget Function(BuildContext) setup() {
    final posts = ref(<Post>[]);
    final loading = ref(true);
    final error = ref<String?>(null);

    Future<void> load() async {
      loading.value = true;
      error.value = null;
      try {
        posts.value = await fetchPosts();
      } catch (e) {
        error.value = '$e'; // gör om felet till text
      }
      loading.value = false;
    }

    onMounted(load); // kör load när skärmen visas

    return (context) {
      final message = error.value;
      Widget body;

      if (loading.value) {
        body = const Center(child: CircularProgressIndicator());
      } else if (message != null) {
        body = Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(message),
              const SizedBox(height: 12),
              FilledButton(onPressed: load, child: const Text('Försök igen')),
            ],
          ),
        );
      } else {
        body = ListView.builder(
          padding: const EdgeInsets.all(8),
          itemCount: posts.value.length,
          itemBuilder: (context, index) {
            final post = posts.value[index];
            return PostCard(
              key: ValueKey(post.id),
              post: post,
              onTap: () => context.push('/posts/${post.id}'),
            );
          },
        );
      }

      return Scaffold(
        appBar: AppBar(title: const Text('Kvittra')),
        body: body,
      );
    };
  }
```

- `loading` börjar som `true`, så snurran syns direkt.
- `try` och `catch` fångar felet som `fetchPosts()` kastar. Texten hamnar i
  `error`.
- `onMounted(load)` betyder "kör `load` när skärmen visas". Det är samma sak
  som `onMounted(() { load(); })`.
- `final message = error.value;` och sedan `if (message != null)`. Efter `if`
  vet Dart att `message` inte är `null`, precis som i kapitel 2.
- Builder-funktionen har `{ }` och `return`, eftersom den först väljer vad som
  ska visas i `body`.
- **Försök igen** anropar `load` igen. Då visas snurran, och inläggen hämtas på
  nytt.

## Vad hände med resten av appen?

| Det du ser | Varför |
|------------|--------|
| Knappen för nytt inlägg är borta | Att spara nya inlägg i PocketBase gör vi i kapitel 9 och 11 |
| Trycker du på ett inlägg står det "Inlägget finns inte" | `PostDetailScreen` letar fortfarande i `samplePosts`. Det fixar du i övning 8.3 |
| Gillningarna visar 0 | `sampleLikes` har påhittade id:n. Riktiga likes kommer i kapitel 11 |

## Sammanfattning

| Du vill … | Använd |
|-----------|--------|
| Ansluta till PocketBase | `PocketBase('http://127.0.0.1:8090')` |
| Hämta en lista | `pb.collection('posts').getList(...)` |
| Ta med en relation | `expand: 'author'` |
| Läsa ett fält | `record.get<String>('title')` |
| Fånga fel | `on ClientException catch (e)` |
| Hämta när skärmen visas | `onMounted(() async { posts.value = await fetchPosts(); });` |
| Visa laddar och fel | Två `ref` till: `loading` och `error` |

## Övningar

**8.1** Öppna <http://127.0.0.1:8090/api/collections/posts/records> i Chrome.
Ser du samma inlägg som i appen? Varför syns de, fast du inte är inloggad?

**8.2** Stoppa PocketBase med `Ctrl + C` i terminalen och gör en hot restart av
appen. Vilket felmeddelande visas? Starta PocketBase igen och tryck på
**Försök igen**.

**8.3** Skriv en funktion `fetchPost(String id)` i `pocketbase.dart` som hämtar
ett inlägg med `pb.collection('posts').getOne(id, expand: 'author')`. Ändra
`PostDetailScreen` så att den hämtar inlägget i `onMounted`. Ledtråd:

```dart
final post = ref<Post?>(null); // null tills inlägget kommer

onMounted(() async {
  post.value = await fetchPost(props.value.postId);
});
```

Visa en snurra så länge `post.value` är `null`.

**8.4** Visa inläggets kommentarer under inlägget i `PostDetailScreen`, i
stället för `CommentSection`. Ge `Comment` från övning 2.6 en
`factory Comment.fromRecord`, och skriv `fetchComments(String postId)`. Ledtråd:

```dart
pb.collection('comments').getList(
  filter: pb.filter('post = {:id}', {'id': postId}), // bara det här inläggets
  sort: 'created',
  expand: 'author',
)
```

**8.5 Utmaning.** Gör en `UsersScreen` på adressen `/users` som visar alla
användare i Kvittra, med `name` som rubrik och `@username` som undertext.
Ledtråd: `pb.collection('users').getFullList(sort: 'username')` ger en lista
med alla.

Lösningar finns i [losningar.md](losningar.md#kapitel-8--hämta-data-från-pocketbase).

Nästa kapitel: [Skriva data och realtid](09-skriva-data-och-realtid.md)
