# Next Step + Buddy: clickable prototype

Prototype for the CEMS / SGH Creative Design Thinking project for the Bielany Entrepreneurship Integrator (Bielański Integrator Przedsiębiorczych).

A tester plays a programme participant and goes through the time between sessions in an ordinary WhatsApp chat:
sending a next step to their buddy, a Sunday check-in, the weekly group post, missing a session, the buddy's message the next day, and 5 short closing questions.
At the end, the tester's choices and answers can be copied for the Feedback Capture Grid.

It is one static file (`index.html`), no build step and no dependencies.

## Deploy on Vercel

1. Create a new GitHub repository and upload `index.html` and this `README.md` (drag and drop in the GitHub web UI is fine).
2. Go to vercel.com, choose **Add New → Project**, and import the repository.
3. Framework preset: **Other**. Leave build command and output directory empty.
4. Click **Deploy**. You get a link like `https://your-project.vercel.app` to send to testers.

Every new commit to the repository redeploys the page automatically.

## Run locally

Open `index.html` in a browser. Nothing else is needed.
