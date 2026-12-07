# Muscle Atlas

A free workout tracker, coach and nutrition log built around a rotating 3D muscle body.

**Open the app:** https://YOUR-USERNAME.github.io/muscle-atlas/

## What it does

- **3D body.** A rotating body made of glowing particles shows 30 muscles. Click one to see its development, recovery and weekly volume. Muscles bulge and brighten as your training adds up, and Replay animates your progress since your first workout.
- **Workout log.** Log sets, reps, weight and RPE from a library of 86 exercises, or add your own.
- **Coach.** See what to train, what to rest, lagging muscles, imbalances and stalled lifts. The coach also builds your next workout and includes three proven programs.
- **Progress.** Weekly sets per muscle, development and strength charts, and personal records.
- **Nutrition.** Personalized calorie and macro targets, a food diary with 371 built-in foods and restaurant items, custom foods and recipes, saved meals, and barcodes. It also tracks water and weight, estimates your real calorie burn from your logs, and shows food grades, comparisons and swaps.

## Your data

You can use the app without an account. Everything then stays in that browser only.

**Accounts (optional).** Click **Sign in** to create an account with your email and a password. Your workouts, food logs, settings and progress then sync to your account, so you can log in on any phone or computer and see the same data. If you log anything before signing in, it moves into your account the first time you sign in. Changes made with no signal are kept on the device and upload when you're back online.

- Each account can only read its own data. The database enforces this with Row Level Security.
- **Account → Delete account** permanently removes your login and everything saved to it.
- **History → Import and export → Copy my data** still works if you want your own backup.

## Notes

- Nutrition values are typical reference values. Restaurant items are approximate; check the chain's posted nutrition when you need exact numbers.
- Targets and training advice are general fitness guidance for healthy adults, not medical advice.
- The app is a single `index.html` file. To run it offline, download it and open it in a browser.

## Hosting your own copy

1. Fork this repository, or upload `index.html` to a new public repository.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, then pick **main** and **/ (root)**.
3. After a minute, your copy is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

### Accounts on your own copy

Accounts run on a free [Supabase](https://supabase.com) project.

1. Create a Supabase project.
2. Open **SQL Editor**, paste the contents of `supabase-setup.sql`, and run it. This creates the table and the rules that keep each user's data private.
3. Under **Authentication → URL Configuration**, set **Site URL** to your GitHub Pages address. Confirmation and password-reset emails link back to it.
4. In `index.html`, find `const CLOUD = {url: "...", key: "..."}` and put in your **Project URL** and **publishable key** (it starts with `sb_publishable_`).

The publishable key is meant to be public, because Row Level Security is what protects the data. **Never put the secret key (`sb_secret_…`) in `index.html`** or anywhere else in the repository. To turn accounts off, set both values to `""`.

Supabase's built-in email sender is meant for testing and only sends a small number of emails per hour. If many people will sign up, connect your own email provider under **Authentication → Emails**.
