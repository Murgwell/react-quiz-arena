# React Quiz Arena: Answers

Name:
GitHub username:

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because StrictMode runs every effect one extra time
Actually: It is B.
P2: B, because question.json does not exist and it shows the next status which is an error.
Actually: It is B.
P3: C, because it throws an error.
Actually: It is C, the page goes blank and the console shows an error
P4: A, because "A string of HTML" is a wrong answer
Actually: It is C, the option turns red, the right one turns green, and the other two fade
P5: B, because nextRef.current is null
Actually: The next button renders on screen without focus, and the browser console logs Uncaught TypeError: Cannot read properties of null (reading 'focus')
P6: B, because App only renders <Timer> while status === 'active'. When status becomes 'finished', <Timer> unmounts and React runs its useEffect cleanup (() => clearInterval(id)).
Actually: It is B, when the quiz finishes, the timer disappears, the FinishScreen renders, and the interval stops firing.
P7: B, because StrictMode runs useEffect twice in development, and without the cleanup to clear the first interval, two intervals run at once and each dispatches tick every second.
Actually: It is B, the timer counts down by 2 seconds every real second.
P8: B, because each call to useLocalStorage creates its own independent useState, so updating one component's state and writing to localStorage does not update the other component's state.
Actually: It is B, the first component shows the new score immediately, while the second component does not update until it remounts (or the page refreshes).
P9: C, because each of the 3 keystrokes updates name in FinishScreen and re-renders Leaderboard, and StrictMode calls Leaderboard twice per render in development (3 × 2 = 6).
Actually: It is C, sorting was logged 6 times (twice for each letter typed).
P10: B, because outside the provider useContext(SettingsContext) returns the default value null, so destructuring { difficulty } throws a TypeError and crashes the render.
Actually: It is B, the page goes blank and the console logs a TypeError about destructuring/reading difficulty of null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: onClick={giveBonus()}
Fix: Removed "()", It is now onClick={giveBonus}
Bug 2: function NameField() inside PlayerCard
Fix: Moved NameField above PlayerCard and passed name and setName as props
Bug 3: setXp(xp + 1) in the loop only adds 1 because xp stays the same snapshot for the whole click
Fix: Changed it to setXp((x) => x + 1)
Bug 4: badges.push(...) mutates the same array, so React sees the same reference and doesn't re-render right away
Fix: Changed it to setBadges([...badges, 'Badge ' + (badges.length + 1)])
Bug 5: badges.length && (...) evaluates to 0 when empty, so React renders a lone 0
Fix: Changed it to badges.length > 0 && (...)
