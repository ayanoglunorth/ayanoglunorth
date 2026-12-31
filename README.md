### [Looptions](https://github.com/ayanoglunorth/looptions)

I built [Looptions](https://ayanoglunorth.github.io/looptions/), an open-source Chrome extension with 1,000+ installs. It turns words from a video’s subtitles into a short quiz before playback, then [displays both subtitle tracks in sync](https://github.com/ayanoglunorth/looptions/commit/9ab60a6e3c18df41b3b4c8e9b87e0cd871407125).

The translation API runs on Cloudflare Workers. Saved words sync both ways between Chrome and Android so learners can review them on either device.

### [AFL Alumni Network](https://aflmezunlar.org)

More than 400 students and alumni of Akhisar Science High School have joined the network. I’m one of two developers on the five-person team that built it with Next.js and PostgreSQL.

I co-designed the [mentor matching algorithm](https://github.com/ayanoglunorth/afl-mezunlar-platformu/blob/cf8ef6e67315e52402374c1b971f935e28018307/src/lib/matching-engine.ts) and wrote the [email worker](https://github.com/ayanoglunorth/afl-mezunlar-platformu/blob/cf8ef6e67315e52402374c1b971f935e28018307/src/app/api/notifications/process/route.ts) that cancels reminders once a message has been read.