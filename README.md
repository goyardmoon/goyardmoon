<img src="./assets/hero.svg" width="100%" alt="goyard moon. The two letters o are photographs of the near and far side of the Moon.">

The Moon only ever shows us one of its two sides. Web applications do the same: people see the interface, and everything that keeps it honest stays out of view. **I'm a full-stack developer, and I build both sides.**

<table>
<tr>
<td width="50%"><img src="./assets/near-side.jpg" width="100%" alt="Near side of the Moon"></td>
<td width="50%"><img src="./assets/far-side.jpg" width="100%" alt="Far side of the Moon"></td>
</tr>
<tr>
<td valign="top">

### Near side

The part people touch. Fast pages, clear states, and motion that explains what just happened.

<p><img src="./assets/logos/typescript.svg" width="52" height="52" alt="TypeScript" title="TypeScript"> <img src="./assets/logos/react.svg" width="52" height="52" alt="React" title="React"> <img src="./assets/logos/nextjs.svg" width="52" height="52" alt="Next.js" title="Next.js"> <img src="./assets/logos/tailwindcss.svg" width="52" height="52" alt="Tailwind CSS" title="Tailwind CSS"></p>

TypeScript, React, Next.js, Tailwind CSS

</td>
<td valign="top">

### Far side

The part nobody sees until it breaks. Transactions, queues, live updates and careful data.

<p><img src="./assets/logos/nestjs.svg" width="52" height="52" alt="NestJS" title="NestJS"> <img src="./assets/logos/postgresql.svg" width="52" height="52" alt="PostgreSQL" title="PostgreSQL"> <img src="./assets/logos/prisma.svg" width="52" height="52" alt="Prisma" title="Prisma"> <img src="./assets/logos/redis.svg" width="52" height="52" alt="Redis" title="Redis"> <img src="./assets/logos/socketio.svg" width="52" height="52" alt="Socket.IO" title="Socket.IO"></p>

NestJS, PostgreSQL, Prisma, Redis, Socket.IO

</td>
</tr>
</table>

## One click, there and back

<img src="./assets/request.svg" width="100%" alt="A request drawn as a flight from Earth around the Moon and back, with six stops: click, validate, commit, queue, push, render">

1. **Click.** The request leaves the browser with its own key, so a repeat is recognised.
2. **Validate.** The API checks who is asking and whether they are allowed to.
3. **Commit.** PostgreSQL saves everything in one transaction, or nothing at all.
4. **Queue.** Slow work moves to a background worker, and the user doesn't wait for it.
5. **Push.** Everyone who needs to know hears about it over a socket.
6. **Render.** The interface shows what actually happened, not what it hoped for.

## Rules I build by

- **The server decides.** The browser only shows the result.
- **Clicking twice never charges twice.**
- **Every change to a balance leaves a record**, and records are never edited.
- **If it can be simulated, it gets simulated** before anyone uses it.

## Launch and orbit

<p><img src="./assets/logos/docker.svg" width="52" height="52" alt="Docker" title="Docker"> <img src="./assets/logos/aws.svg" width="52" height="52" alt="Amazon Web Services" title="Amazon Web Services"> <img src="./assets/logos/git.svg" width="52" height="52" alt="Git" title="Git"></p>

Docker packs it, Amazon Web Services runs it, Git remembers how it got there.

**Currently:** building a real-time platform with Next.js and NestJS.

<img src="./assets/earthrise.jpg" width="100%" alt="Earthrise: the Earth above the lunar horizon, photographed from Apollo 8">

<sub>Photos: NASA (Earthrise, Apollo 8) and NASA/GSFC/Arizona State University (both sides of the Moon). Logos: <a href="https://github.com/devicons/devicon">Devicon</a>, trademarks of their owners.</sub>
