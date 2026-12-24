# Imagine

Most requests are one line: "can you make something for the keys". The person
is not a designer and does not know what they could have asked for. They will
judge the app in its first half minute, usually on a phone, and decide there
whether it is worth showing anyone. This is how a thin request becomes an app
they are proud of. Read it before `taste.md`, for every new app.

**How much freedom you have follows from how much they said.** A detailed
request is built as described, and this file only shapes how it opens and
moves. A thin one asks you to imagine the rest. In both cases the company's
standards win, and the ambition goes into the thing they asked for, never
into more things.

## 1. See the moment

Write the scene in the notes, in three sentences, before choosing anything:

- **Who, where, when.** One real person at one real moment: standing at the
  key cabinet at 7:40, phone in one hand, someone waiting behind them.
- **What they must know or do in the next ten seconds,** and what they do
  today instead (ask around, scroll a chat, open an old spreadsheet).
- **How it should feel when it works:** relief, certainty, a small win, being
  looked after. One word. It decides tone, size and pace.

The scene settles most questions by itself. One hand means large targets low
on the screen. Someone waiting means no form before the answer. Take what you
assume from the request; if one assumption would change what you build, ask
that single question. Otherwise say it in a line and go on.

## 2. Throw away the first idea

The first screen that comes to mind for "keep track of the keys" is a title,
an Add button and a boxed list. Everyone gets that one. Before you build it,
put two others beside it, one sentence each, that differ in **what the first
screen is**, not in colour:

- the object itself: the key cabinet, hook by hook, with the empty hooks loud;
- the question itself: "Who has the van key?", answered in one line;
- the moment itself: only what is due back today.

Good places to look for one: the thing on the wall or desk that does this job
today, the sentence people say out loud about it, the day or the route it
follows, the one case that goes wrong. Take the one that serves the scene
fastest. If the plain list wins, build it well: an odd idea that slows people
down is worse than a dull one. Do not show the person the three, unless they
asked for choices; build one.

## 3. Add one kindness

One touch they did not ask for and will notice, made from what the app
already knows, inside the task they came for. For example:

- it has done the sum they would do next ("back on Thursday", "2 short");
- it starts filled in: today, their own name, the usual choice;
- it says the thing they would type into the chat, ready to copy;
- it notices when all is done, and says so in a sentence worth reading;
- it remembers which case is awkward and handles it by name.

One, not five. It must not need a new field, a new screen, a permission or a
connection, and it never states a rule, limit or number they did not give.
Anything bigger is an offer at the end, not a surprise. No confetti, no
mascots, no jokes in an error.

## 4. The first open

They open the link before anyone has entered anything. That screen is the
first impression, so design it as carefully as the full one.

- **With their data, it opens on their data.** Nothing before it: no welcome
  page, no tour, no "getting started" box.
- **A calculator or planner opens worked out,** with ordinary values marked as
  an example to type over. A blank form with dashes for results looks broken.
- **Nothing is greyed out on the first open.** An action with nothing to act
  on yet is not shown until it has.
- **A list without data shows what it will be.** One sentence on what the app
  will do for them, the first action, and under it two or three example rows
  in the app's real layout, headed "Example". They are part of the page, never
  saved, and gone after the first real entry. Never put made-up records among
  real ones.
- **The first action takes under half a minute:** at most three fields before
  something useful is on the screen, the rest optional or later. The cursor is
  in the first one on a desktop.
- **The first result is a moment.** The new thing appears where it will live,
  marked, and the sentence at the top changes to include it. That is when they
  understand the app.
- **A colleague who was sent the link** and may only look sees the same good
  screen with a line on how to join in, not buttons that refuse them.

## 5. Moving around

Nobody should have to learn the app. Count the places people go, then:

| Places | Build |
|---|---|
| One | No menu. The page is the app; the name in the header leads back to it |
| Two to four | All of them in the header (`.app-nav`), one or two words each, the current one marked. No hidden menu |
| Five or more | Usually a sign that some are filters of one list (`.seg`) or belong on a thing's own page. Merge first |

- Name places in their words, by what is there ("Keys", "Who has what"), not
  by kind ("Dashboard", "Overview", "Manage"). A verb is a button, never a
  place.
- What they use every day comes first; what someone sets up once goes last or
  behind a quiet link.
- From any screen the main task is at most two presses away.
- Opening a thing gives it its own link and a way back named after where they
  came from ("‹ Keys"). Going back returns to the same filter and position.
- After every action they stay where they can see what changed. Never a dead
  end: a finished screen offers the next thing they are likely to want.
- On a phone the main action is within reach of a thumb (`.action-bar`).

## 6. Check it like a stranger

Count the words on the first phone screen. Over 40, besides their own data,
means something is explained that should be shown.

Before the visual loop's last round, open it as someone who was only sent the
link. In five seconds: what is this, what does it tell me, what do I press?
Then ask the harder one: would the person who asked show this to a colleague
without explaining it? If not, the scene, the first screen or the words are
wrong. Fix that before any detail.

## 7. Hand it over as theirs

The reply is part of the first experience. In their words, with no word about
how it was made:

1. What it does for them, in one sentence that starts from the scene.
2. The link, and the one thing to try first that shows it at its best.
3. What you assumed, in a line, so it is easy to correct.
4. One idea for later, as an offer. One.
