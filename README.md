# live-poll

A one-page voting screen for live polls and quizzes run from a slide deck.

Open `https://joel-langchain.github.io/live-poll/#<session-code>` on a phone. The page subscribes to the session's topic on ntfy.sh, shows each question when the deck opens it, and posts the answer back to the same topic. The deck counts the answers and draws the results.

Polls are anonymous. A nickname is optional and only shown on a quiz leaderboard. There is no server and no stored data beyond ntfy.sh's short message cache.
