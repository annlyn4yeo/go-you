# GO—YOU

GO—YOU is a strength-training log for people who lift. You open it between sets, record what you just did, and put
the phone back down. Over weeks and months it turns those entries into a clear picture of whether you are getting stronger.

It is built for a phone in one hand at the gym. It has big controls, few screens and nothing to set up, so logging a set
takes a couple of seconds and never pulls you out of your workout.

**Try it:** [go-you.vercel.app](https://go-you.vercel.app)

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/logger.png" alt="A workout in progress: bench press and barbell row sets, one marked Weight PR, with the reps and weight steppers and the Log set button"></td>
    <td width="33%"><img src="docs/screenshots/rest.png" alt="The full-screen rest timer: the set just logged, a Weight PR of 2.5 kg heavier, a large 1:45 countdown and rest lengths from 1 to 3 minutes"></td>
    <td width="33%"><img src="docs/screenshots/finish.png" alt="The finish report: time, sets, volume and PRs, the new best on bench press, and each exercise compared with last session"></td>
  </tr>
  <tr>
    <td align="center"><sub>Logging a set</sub></td>
    <td align="center"><sub>Resting, with the PR you just set</sub></td>
    <td align="center"><sub>The report before you save</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/log.png" alt="The Log: a month strip of training and record days, then workouts by day with names like Evening push and their PR counts"></td>
    <td><img src="docs/screenshots/stats.png" alt="Stats over three months: 12 of 16 lifts are stronger, then each lift's best, a sparkline and its change"></td>
    <td><img src="docs/screenshots/lift.png" alt="The bench press page: heaviest set, estimated one-rep max and sessions, a chart of estimated one-rep max over a year, and the PR history"></td>
  </tr>
  <tr>
    <td align="center"><sub>Every workout, by day</sub></td>
    <td align="center"><sub>Which lifts are getting stronger</sub></td>
    <td align="center"><sub>One lift over a year</sub></td>
  </tr>
</table>

## The idea

Most workout apps ask you to plan before you train. GO—YOU works the other way round: you just train, and it learns from what
you do. Every set you log feeds three things:

- **Your personal records.** PRs are the centre of the app. When a set beats your best on an exercise, it is flagged right
  away, while you are still at the rack, and it stays marked in your history.
- **Your history.** Each workout is kept as you logged it, named for when and what you trained, so you can look back at any session.
- **Your routines.** Once you have trained 21 times, GO—YOU looks for the workouts you keep repeating and offers them as
  ready-made routines, so you never have to build a template by hand.

## What counts as a PR

GO—YOU tracks two kinds of record for every exercise, and only ever shows the bigger one for a set:

- **Weight PR:** the heaviest you have ever lifted on that exercise, for any number of reps.
- **Rep PR:** more reps than you have ever done at that weight or heavier.

So a set of 8 at 80 kg is a PR if you have never done 8 or more reps with 80 kg or more, even if you once lifted 100 kg
for a single. Each PR comes with what it beat, in plain words: "+2.5 kg heavier" or "+2 more reps".

Progress over time is measured with an estimated one-rep max (the Epley formula), so a heavy triple and a lighter set of ten
can be compared on the same chart.

## A session, start to finish

1. **Start.** From the Train screen, start a blank workout or one of your routines.
2. **Add an exercise.** Start typing. Your recent exercises come first, then matches from your own exercises and a built-in
   library of common lifts, which also knows other names for them ("RDL", "OHP"). Anything not on the list can be added as typed,
   and GO—YOU keeps your spelling.
3. **Log sets.** If you have done the exercise before, GO—YOU shows what you lifted last time and fills it in as your starting
   point. Adjust the reps and weight with the plus and minus buttons and log the set. Work in kilograms or pounds; GO—YOU
   remembers your choice. A weight of zero counts as a bodyweight set.
4. **Fix mistakes.** Tap a set to change it. Swipe it left, or tap DEL, to remove it, and an Undo stays in its place until
   your next set. Exercises can be moved up and down or removed the same way, and folded away once you are done with them.
5. **Rest.** After each set a full-screen rest timer takes over: the set you just logged (and any PR it set), a large countdown,
   and a choice of 1, 1½, 2 or 3 minutes. Skip it, or swipe it away, and the countdown keeps running in the workout bar.
   When rest is over the screen says GO and the phone buzzes once. The screen stays on while you train.
6. **Finish.** You get a report of the session: how long it took, how many sets, the total weight moved, each new PR with how
   much it beat the old one, and how each exercise compares with last time.

Gym Wi-Fi is often bad, so a workout in progress is stored on your phone first and only saved for good when you finish.
Closing the app, reloading or losing signal doesn't cost you anything, and if saving fails your workout stays put until you retry.
While you have signal, the workout in progress is also backed up to your account, so if your phone dies you can pick it up
on another device.

## Screens

- **Train:** start a workout, see this week's and this month's progress toward your goals, and open your routines once you
  have earned them. After you save, it shows a receipt of the workout with any new records. On your first visit it explains
  how the app works and lets you choose kilograms or pounds.
- **Log:** every workout you have done. A strip at the top shows the month at a glance, with the days you trained and the
  days you set records. Below it, each workout is listed by day with its name, like "Morning push", and how many PRs it set.
  Open one to see every set with its PRs marked, rename it, or delete it.
- **Stats:** how many of your lifts got stronger over the last month, three months, year or all time; each lift's best and how
  it has changed; how much weight you moved per week or month; and your records. Tap any lift to open its own page, with
  a chart of your estimated one-rep max over time, every PR you have set on it and your recent sessions.
- **Goals:** set how many times a week and a month you want to train, follow your progress toward unlocking routines,
  install the app, and manage your account.

## Your account

To create an account, enter your email, type the 6-digit code it receives, then choose a password and a name (or take the call
sign GO—YOU suggests). Your name becomes the app's title: GO—YOU turns into GO—YOURNAME. Forgot your password? The same steps set a new one.

You stay signed in for 90 days of use. Your email is never stored in readable form, only as a keyed fingerprint, and your name is
stored encrypted. Repeated wrong passwords or codes are slowed down. You can delete your account from the Goals screen at any
time, which removes it and every workout in it straight away.

## On your phone

GO—YOU can be installed to your home screen like an app (the Goals screen shows how on iPhone). Installed, it opens full screen,
and once loaded it keeps working without signal: you can start a workout, log sets and finish, and it saves when you are back online.

## Design

GO—YOU has a deliberately plain, industrial look: black and white, square edges, bold uppercase labels and no decoration.
Every control is large enough to hit with a sweaty thumb, everything works with a keyboard and screen reader, and animation
is turned off for anyone who prefers reduced motion.

## Under the hood

GO—YOU is a [Next.js 16](https://nextjs.org) app written in TypeScript with React 19, hosted on [Vercel](https://vercel.com),
with its data in PostgreSQL on [Neon](https://neon.tech).

- **Pages load on the server.** The Train, Log and Stats screens fetch their data on the server and arrive ready to read,
  without the browser having to make a second round of requests. While a page loads, a skeleton of that same page holds its place.
- **One save per workout.** A finished workout is sent in a single request and written to the database all at once. Each
  workout carries its own ID from the phone, so sending it twice can never create a duplicate.
- **The numbers.** Estimated one-rep maxes use the Epley formula. Everything is calculated in kilograms and converted for
  display, so you can mix kilograms and pounds freely.
- **Your time zone.** Weeks (starting Monday), months and dates follow the time zone you are in, not the server's.
- **Fast repeat visits.** Stats and exercise history are cached for each user and refreshed as soon as you save a new workout.
- **Offline.** A small service worker keeps the app and its last-seen pages on the phone, and falls back to an offline screen
  when there is nothing cached.

| | |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS with a small set of design tokens, Space Grotesk |
| Sign-in | NextAuth with email and password (bcrypt); email verified with a 6-digit code (nodemailer over SMTP) |
| Data | Prisma ORM on PostgreSQL (Neon) |
| Workout in progress | Zustand, saved to the browser's local storage and backed up to the server |
| Offline | Installable web app with a hand-written service worker |
| Hosting | Vercel, with server functions in Singapore next to the database |
| Tests | Node's built-in test runner (`npm test`) for the workout, PR and stats logic |
