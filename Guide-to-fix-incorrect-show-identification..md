## Note this guide is UNFINISHED
---

When you have a downloaded show that isn't being correctly parsed or identified, please refer to this guide.

&nbsp;

## Fixing IMDB identification
In the frequent event that the program gets the wrong poster, tags & description for a specific show, it means that the program got the wrong IMDB page.

To fix this, you can **manually set the IMDB link to use in the edit page by copy-pasting a link into the text box**. Once set, you can simply click the **'refresh metadata'** button and the program will overwrite the tags and description. **However, to update the poster** you need to go to the bottom of the **edit page** and click on the poster you wish to change, select **'URL link'** and paste your IMDB link.

If your show isn't on IMDB, you can always manually set the tags & description for you show.

### _**Don't forget to click apply.**_

&nbsp;

---

&nbsp;

## Alias & Abridged names
Most times when a show isn't being correctly identified it's because the show doesn't have an **abridged** name or an **alias**. The 'name' value is set automatically by the program, and by default the **abridged** and **alias** are the same as the **name**.
For example,

---
The show 'Is it wrong to pick-up girls in a dungeon?' has both an **abridged** name and an **alias**.
>**Alias**: Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka      *(The japanese version of the name)*

>**Abridged**: Dan-machi       *(The shortened version of the japanese name, easier for googling)*

>**note if the english name is the 'name', like in this exemple, then the alias will be the japanese name, and vice-versa**
---

Without setting these extra bits of information, the program can't possibly know if a file belongs to a certain show, since it doesn't have the same **name**.

**To add or change these bits of information** just click on the show card (**the one with the correct name**) then click on the '**Edit**' button, and change the respective information using the text boxes.
**Information changes will save once you change pages.**

To **remove the duplicate shows** you can go to the bottom of the **edit page** for each duplicate and click **remove show**.

&nbsp;

---

&nbsp;

## Supported File Name Formats

Since this program is still in development **any** of the supported formats can change or end up not being supported eventually.

### Here are the _**Currently**_ supported formats:
* {SHOW_NAME} {SEASON} {EPISODE} {EPISODE_NAME}
> **Example**: _Adventure Time 10 6 ring of fire.mkv_

> **Name**: Adventure Time

> **Season**: 10

> **Episode**: 6

> **Episode Name**: ring of fire

**NOTE: Mob Psycho 100 is one of the shows that _**CAN NOT**_ use this format since the '100' will be detected as the season.**
***
* {SHOW_NAME}  S{SEASON}E{EPISODE} {EPISODE_NAME}
> **Example**: _Mob Psycho 100 S1E2 Doubts about Youth -The Telepathy Club Appears-.mkv_

> **Name**: Mob Psycho 100

> **Season**: 1

> **Episode**: 2

> **Episode Name**: Doubts about Youth -The Telepathy Club Appears-

***
* {SHOW_NAME} {EPISODE} {EPISODE_NAME}
> **Example**: _Community 2 Spanish 101.mkv_

> **Name**: Community

> **Season**: 1 (with this format the season will always be 1)

> **Episode**: 2

> **Episode Name**: Spanish 101