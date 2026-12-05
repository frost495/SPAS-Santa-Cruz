# SPAS-Santa Cruz

Transparency board, student record lookup, and administrator page, hosted on Netlify.

## Before the first deploy (Netlify dashboard, site `spas-santa-cruz`)

1. **Connect this repository** under Site configuration → Build & deploy.
2. **Environment variable** `ADMIN_EMAILS`: the Gmail addresses that become administrators when they sign up, separated by commas. Example: `taboadajoshua182@gmail.com`.
3. **Identity** (already enabled): registration must stay **Invite only**. Invite each administrator from the Identity → Users tab. Google sign-in must stay enabled.
4. **Database:** Netlify Database provisions automatically on deploy from the migrations in `netlify/database/migrations`.

## After the first deploy

- Sign in with Google from the menu. Administrators sign in once more after their first sign-up so their role is applied.
- Student records load from the seed migration (73 students). To change a student's record, edit the seed file and create a new migration rather than editing the old one.

## Files

- `public/index.html`: page layout and styles.
- `src/app.js`: page behavior (board, lookup, administrator page, sign-in). Bundled into `public/app.bundle.js` during the build.
- `netlify/functions/lookup.mts`: checks a student's name and access code on the server and returns only that record.
- `netlify/functions/board.mts`: public board data (payments, announcements, totals). It never returns student records.
- `netlify/functions/admin.mts`: administrator actions. Requires the `admin` role.
- `netlify/functions/identity.mts`: gives the `admin` role to emails listed in `ADMIN_EMAILS`.
- `netlify/database/migrations/`: database tables and the student seed data.
