# ⏱️ 60-Second Guess

**A fast, chat-style puzzle game. Beat the clock, keep your streak, and challenge your friends.**

A bot sends you a puzzle in a messaging-style thread. You have 60 seconds to answer, and every second left is a point. A fresh daily round gives everyone the same five puzzles, so scores are easy to compare in group chats.

**Play it:** `[https://github.com/murphy6666/60-second-guess/]`

## How to play

1. The bot sends a puzzle: an unscrambled word, a riddle, a number sequence, quick math, or an emoji clue.
2. Type your answer and press **Send** before the timer bar runs out.
3. Score points for every second left, plus a bonus for each answer in a row.
4. Finish five puzzles, then tap **Challenge a friend** to copy your score and a link to paste into WhatsApp or any chat.

### Scoring

| Event | Result |
| --- | --- |
| Correct answer | 1 point per second left, plus 5 per streak step |
| Wrong answer | −5 seconds, and your streak resets |
| Hint | −5 seconds (once per puzzle) |
| Time runs out | 0 points, and your streak resets |

## Features

- **Daily round.** Everyone gets the same five puzzles each day. One play per day per device.
- **Endless practice.** Puzzles are generated on the fly, so rounds never run out.
- **Five puzzle types.** Unscramble, backwards words, number sequences, quick math, and handwritten riddles and emoji puzzles.
- **Streak bonuses and a best score** saved on your device.
- **Hints** when you're stuck.
- **Share buttons.** Use the native share sheet on phones, or copy a score card.
- **Works on any phone or computer.** No download, no account, no ads. Dark mode included.

## Run it locally

It's a single file with no dependencies.

1. Download `index.html`.
2. Open it in any browser.

## Host it on GitHub Pages

1. Create a public repository and upload `index.html`.
2. Go to **Settings → Pages**.
3. Choose the `main` branch and `/ (root)`, then save.
4. Your game goes live at `[https://github.com/murphy6666/60-second-guess/]` within a few minutes.

## Customize

Everything lives in `index.html`:

- **Add riddles:** add entries to the `PUZZLES` list. Separate accepted answers with `|`, for example `a:"footsteps|footprints"`.
- **Add words:** extend the `WORDS` list for more unscramble and backwards puzzles.
- **Change the pace:** edit `LIMIT` (seconds per puzzle) and `ROUND` (puzzles per round).

## Limitations

- Scores and the daily-played lock are stored in your browser only. There is no shared leaderboard yet.
- Answers are visible in the page source, so it isn't built for prizes.
- This is a web game, not a WhatsApp bot. A real bot would need the WhatsApp Business API.

## Roadmap

- Group leaderboards
- More puzzle types, such as trivia
- Sponsored daily puzzles
- A WhatsApp bot version

## License

MIT. Use it, change it, and make it your own.
