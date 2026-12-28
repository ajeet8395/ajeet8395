<a href="https://ajeetsingh.in">
  <img src="./banner.svg" width="100%" alt="Ajeet Singh, frontend engineer. I find why a screen is slow, then fix it. A sketched line runs jagged at about 23 fps, then settles at about 30 fps after the fix.">
</a>

I build web and Android apps with React, TypeScript and Next.js. Most of my recent work is live video, admin panels and making slow screens fast.

**I'm looking for a frontend or full stack role**, and I can join right after 30 December 2026.

<a href="mailto:ajeetsi8395@gmail.com"><img src="./email.svg" height="42" alt="Email me"></a>
<a href="https://linkedin.com/in/ajeetsingh83"><img src="./linkedin.svg" height="42" alt="LinkedIn"></a>
<a href="https://drive.google.com/file/d/17pb8yKFnX6Y-3wGlDxhQl09QWfUb_nJu/view"><img src="./resume.svg" height="42" alt="Resume"></a>
<a href="https://ajeetsingh.in"><img src="./portfolio.svg" height="42" alt="Portfolio"></a>

## The story behind that line

People going live from a phone browser saw choppy video, and their phones got hot. I profiled two real phones and found the face filter blocking the main thread for 54 to 81% of the time.

So I built a governor. When a frame takes longer than 33 ms, it lowers the resolution first, and the frame rate only after that. In a 100-minute live test, the average went from about 23 to 30 fps, and the phone's peak temperature fell from 46.5 °C to 41.2 °C.

<img src="./first-load.svg" width="100%" alt="96 KB loads first. The rest of the 29-module admin panel waits until you open it. Ten blocks out of a hundred are filled.">

That one is an admin panel I built in React and TypeScript, with role-based access and a custom role builder. Every route loads its own code, so opening the dashboard takes about 10% of the total JavaScript.

## Things you can open

<a href="https://ai-interview-platform-ten-blond.vercel.app/"><img src="./interview.png" width="49%" alt="AI Interview Platform home page"></a>
<a href="https://weather-application-seven-silk.vercel.app/"><img src="./weather.png" width="49%" alt="Modern Weather showing New Delhi"></a>

**[AI Interview Platform](https://ai-interview-platform-ten-blond.vercel.app/)** ([code](https://github.com/ajeet8395/AI-Interview-Platform))<br>
Book a mock interview, take it on a video call, and get a feedback report written by Gemini. Next.js, Prisma, PostgreSQL, Stream, Clerk and Stripe.

**[Modern Weather](https://weather-application-seven-silk.vercel.app/)** ([code](https://github.com/ajeet8395/Weather-Application))<br>
Live weather, air quality, UV index and a 5-day forecast, with a map of the city you search. Next.js, Tailwind CSS and Leaflet.

## What I work with

<img src="./stack.svg" width="100%" alt="React, Next.js, TypeScript, JavaScript, Redux, Tailwind, LiveKit, WebRTC, Capacitor, Vite, GitHub Actions, Vercel, Node.js, Express, Prisma, PostgreSQL, MySQL, MongoDB">

To find slow code, I use Chrome DevTools, Lighthouse and adb. I'm studying data structures, Node.js and AI tooling right now.
