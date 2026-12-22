# קופצים בג'ונגל

משחקון קפיצות בעברית לדפדפן, בהשראת Jungle Jump. קובץ אחד, בלי התקנה ובלי תלות במנוע משחק.

**גרסה ראשונה.** הגרפיקה זמנית, והחוקים אחרי שלב 1 הם השערה, כי הסרטון שעליו התבססנו מראה רק את שלב 1.

## איך מפעילים

פותחים את `index.html` בדפדפן.

## איך משחקים

- מכוונים עם העכבר ולוחצים כדי לקפוץ. במסך מגע גוררים ומשחררים.
- במקלדת: חצים לכיוון, רווח לקפיצה, Esc או P להפסקה.
- אוספים פירות ואת המרכיב הזוהר, ומביאים אותו לדמות שליד הבקתה לפני שהזמן נגמר.

## For developers

Everything is in `index.html`: plain JavaScript on a canvas, no build step.

### Settings

`CONFIG`, at the top of the script, holds gravity, jump strength, lives, level time, points and spider damage.

### Artwork

Every image slot is listed in the comment above `ART`. An empty slot keeps the drawn placeholder. Example:

```js
const ART = {
  hero: { src: 'art/hero.png', x: -35, y: -90, w: 70, h: 90 }
};
```

Sizes are in game pixels. The game is 600 high and 800 to 1200 wide, depending on the window.

Only add artwork you have permission to use.

### Connecting to a site

On the same page:

```js
JungleGame.on('gameover', ({ score, level }) => { /* save the score */ });
```

Events: `start`, `score`, `level`, `gameover`.

In an iframe, set `CONFIG.hostOrigin` to the parent site's origin. The parent then receives:

```js
window.addEventListener('message', e => {
  if (e.origin !== 'https://GAME-ORIGIN') return;
  if (e.data.source === 'jungle-minigame' && e.data.type === 'gameover') {
    console.log(e.data.score, e.data.level);
  }
});
```

Scores are calculated in the browser, so a player can fake them. Check them on the server before using them for leaderboards or coins.

### Known gaps

- Not yet tested on real phones.
- No daily leaderboard. Only the player's own best score is kept, in their browser.
- The Hebrew fonts load from Google Fonts, with Arial as the fallback.
