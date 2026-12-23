<a href="https://crestrondude.github.io/portfolio/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 640px)" srcset="assets/title-narrow.webp">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/title.webp">
    <source media="(max-width: 640px)" type="image/avif" srcset="assets/walk-narrow.avif">
    <source type="image/avif" srcset="assets/walk.avif">
    <source media="(max-width: 640px)" srcset="assets/title-narrow.webp">
    <img src="assets/title.webp" width="1440" alt="Software for every screen. A walk through a dark hall of lit screens, each showing a product I built, with cables of light running to it.">
  </picture>
</a>

# I'm CrestronDude

Full-stack and AI developer in Ontario, Canada, **open for projects**. I started out programming Crestron rooms. Now I build whole products: apps for [Amazon's new Vega OS](https://crestrondude.github.io/portfolio/vega-os/), Roku, phone, car and desktop, the cloud behind them, and the AI that does the work in between. I also put [today's AI models into products that exist already](https://crestrondude.github.io/portfolio/ai/), new or old. The ones in the hall above are real, and you can walk up to each of them. The newest is [HumanVault](https://humanvault.services): training data from people verified with World ID, in files anyone can check.

<p>
  <a href="https://crestrondude.github.io/portfolio/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-walk-dark.svg"><img src="assets/button-walk-light.svg" height="40" alt="Walk the hall"></picture></a>
  <a href="https://crestrondude.github.io/portfolio/start/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-start-dark.svg"><img src="assets/button-start-light.svg" height="40" alt="Start a project"></picture></a>
  <a href="https://crestrondude.github.io/portfolio/film/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-film-dark.svg"><img src="assets/button-film-light.svg" height="40" alt="Watch the film"></picture></a>
  <a href="https://crestrondude.github.io/portfolio/cv/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-cv-dark.svg"><img src="assets/button-cv-light.svg" height="40" alt="One-page CV"></picture></a>
</p>

## Training data from verified people

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/humanvault/"><img src="assets/cards/humanvault-check.webp" alt="HumanVault's Verify page on a screen in the hall, failing a file in which one score was changed"></a>
    </td>
    <td width="50%" valign="top">
      HumanVault is a marketplace for AI training data. Everyone who answers proved with World ID that they are a real person, and every file carries a signed record that anyone can check in a browser.
      <ul>
        <li><b>One account</b> for each real person, without HumanVault ever learning a name</li>
        <li><b>1,079</b> automated tests passed on 22 December 2026</li>
        <li><b>600,000</b> answers in the database during the load test, with 24 people working at once</li>
      </ul>
      <a href="https://crestrondude.github.io/portfolio/work/humanvault/">How it works, and what it took</a>
    </td>
  </tr>
</table>

## Apps for Amazon's Vega OS

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/vega-os/"><img src="assets/cards/vega-os.webp" alt="The TV guide of PREMIUM NOVA PLAYER, captured on a Fire TV stick with Vega OS, on a screen in the hall"></a>
    </td>
    <td width="50%" valign="top">
      Amazon's newest Fire TV sticks run Vega OS, and Android apps don't run on it. I build for it with the Vega SDK and React Native.
      <ul>
        <li><b>9 days</b> from the first line of my player's Vega OS version to <a href="https://www.amazon.com/dp/B0HRVFWBSR">Amazon's store</a></li>
        <li><b>1,087</b> automated tests for that version alone</li>
        <li><b>3 products</b> run on its sticks: the player, a sign and a smart-home panel</li>
      </ul>
      <a href="https://crestrondude.github.io/portfolio/vega-os/">New apps, and moves from Android and Fire OS</a>
    </td>
  </tr>
</table>

## AI for the product you already have

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/ai/"><img src="assets/cards/ai.webp" alt="A stock program in the style of the nineties on a lit screen. Above it a question, Do we have any HDMI cables left?, and at its prompt the code that answers it, 1 2040"></a>
    </td>
    <td width="50%" valign="top">
      It can be a new web app, or a program from the nineties that nobody dares to touch. Today's models go beside it, and what works stays.
      <ul>
        <li><b>45 of 48</b> test sentences became the right code in the old program you can talk to, with a model of 1.8 MB in your browser</li>
        <li><b>1.13 s</b> for one step of an agent that works in the screens of other software, down from 1.79 s</li>
        <li><b>93% against 79%</b> on the same questions is why an older small model stayed when a newer one came out</li>
      </ul>
      <a href="https://crestrondude.github.io/portfolio/ai/">Talk to the old program, and see which models I would use today</a>
    </td>
  </tr>
</table>

## Break something

Anyone can show software that works. Here you can break mine and watch it recover.

| Try this | What you'll see |
|---|---|
| [Change one score in a signed file](https://crestrondude.github.io/portfolio/#break-humanvault) | The check fails at once, and anyone can run it |
| [Unplug a camera](https://crestrondude.github.io/portfolio/#break-atlas) | The meeting room board catches it within 20 seconds |
| [Crash a sign](https://crestrondude.github.io/portfolio/#break-dealersign) | It comes back by itself after 10 seconds |
| [Cut a live stream](https://crestrondude.github.io/portfolio/#break-premium-nova-player) | The TV player holds the last frame and reconnects in 680 milliseconds |
| [Ask an AI worker for a refund](https://crestrondude.github.io/portfolio/#break-ai-digital-humans) | It stops and waits for you to decide |

## Work

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/humanvault/"><img src="assets/cards/humanvault.webp" alt="The Verification tab of a HumanVault project on a screen in the hall"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/humanvault/">HumanVault</a></h3>
      Training data made by people who proved they are human, each file signed. Live since December 2026.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/atlas/"><img src="assets/cards/atlas.webp" alt="The Atlas operations board on a screen in the hall"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/atlas/">Atlas</a></h3>
      Meeting rooms watched, repaired and ready before the call. In production at a global food company.
    </td>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/dealersign/"><img src="assets/cards/dealersign.webp" alt="A car for sale on a DealerSign screen"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/dealersign/">DealerSign</a></h3>
      Signage that updates itself, on the TVs a business already owns. Live, for 16 kinds of business.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/premium-nova-player/"><img src="assets/cards/premium-nova-player.webp" alt="The home screen of PREMIUM NOVA PLAYER"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/premium-nova-player/">PREMIUM NOVA PLAYER</a></h3>
      A TV player for five kinds of device. On the Amazon Appstore for Vega OS and Fire OS, and its Windows app is ready for the Microsoft Store.
    </td>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/ai-digital-humans/"><img src="assets/cards/ai-digital-humans.webp" alt="The review queue of AI Digital Humans"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/ai-digital-humans/">AI Digital Humans</a></h3>
      Digital workers that use the software a team already has, and ask before anything risky. Live.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/cahoni/"><img src="assets/cards/cahoni.webp" alt="A finished quote from Cahoni AI"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/cahoni/">Cahoni AI</a></h3>
      Say the job out loud, get the quote. Live on the web, Windows and macOS.
    </td>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/in-car-home-alarm/"><img src="assets/cards/in-car-home-alarm.webp" alt="The in-car home alarm app on three phones"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/in-car-home-alarm/">In-car home alarm app</a></h3>
      A home's alarm on the car screen, through CarPlay and Android Auto. In development.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/smart-home-hub/"><img src="assets/cards/smart-home-hub.webp" alt="A room page of Smart Home Hub"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/smart-home-hub/">Smart Home Hub</a></h3>
      The whole house on a Fire TV stick with Vega OS, and an Alexa skill on AWS. Working prototype.
    </td>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/live-media-server/"><img src="assets/cards/live-media-server.webp" alt="Signal checks in the live media server"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/live-media-server/">Live media server</a></h3>
      A live video engine in Go that keeps one steady timeline. Internal project.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/tandem/"><img src="assets/cards/tandem.webp" alt="A page design measured by Tandem"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/tandem/">Tandem</a></h3>
      The AI agents I build with, and how they check each other. In daily use.
    </td>
    <td width="50%" valign="top">
      <a href="https://crestrondude.github.io/portfolio/work/more/"><img src="assets/cards/more.webp" alt="One frame of the hall, half bare mesh and half finished"></a>
      <h3><a href="https://crestrondude.github.io/portfolio/work/more/">Smaller pieces</a></h3>
      App store rejection fixes, product films, event screens, client sites and this portfolio.
    </td>
  </tr>
</table>

## What I build with

<picture>
  <source media="(max-width: 640px) and (prefers-color-scheme: dark)" srcset="assets/patch-bay-narrow-dark.svg">
  <source media="(max-width: 640px)" srcset="assets/patch-bay-narrow-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/patch-bay-wide-dark.svg">
  <img src="assets/patch-bay-wide-light.svg" width="1280" alt="A patch bay with cables from ten areas, such as Vega OS, AI, web and Windows, to the products each one went into. One area at a time lights up and lists its tools.">
</picture>

Every SDK in there went into something real. [The full list](https://crestrondude.github.io/portfolio/capabilities/) says what for, where, and how far it got.

## If you write code too

- **[The wiring, the decisions and the tests.](https://crestrondude.github.io/portfolio/developers/)** Ten signal-flow drawings and eight choices I would defend in a review.
- **[One live frame, taken apart.](https://crestrondude.github.io/portfolio/this-site/)** The hall runs on a WebGL 2 engine of my own, in under 20 KB. Drag a line between the mesh, the light, the mirror image and the finished picture.
- **[Bugs worth telling.](https://crestrondude.github.io/portfolio/bugs/)** What went wrong in each product, why, and what stops it coming back.
- **[Answers without a server.](https://crestrondude.github.io/portfolio/lab/#ask)** A language model of 1.8 MB finds them in your browser, and only ever quotes.
- **[A TV for your arrow keys](https://crestrondude.github.io/portfolio/lab/#tv), [a log you can't fake](https://crestrondude.github.io/portfolio/lab/#log) and [an old program that understands you.](https://crestrondude.github.io/portfolio/ai/#try)** The [code and the tests](https://github.com/CrestronDude/portfolio/tree/main/samples) are public.
- **From your own terminal:**

  ```sh
  curl -L https://crestrondude.github.io/portfolio/hi
  ```

- **[From your own assistant.](https://crestrondude.github.io/portfolio/lab/#mcp)** An MCP server in one file: it searches my work, and it can change an old stock program once you say yes.

  ```sh
  curl -O https://crestrondude.github.io/portfolio/mcp.mjs
  claude mcp add crestrondude -- node "$PWD/mcp.mjs"
  ```

## Work with me

| I build | For example |
|---|---|
| [Products that need a real person behind every answer](https://crestrondude.github.io/portfolio/work/humanvault/) | World ID, one account for each person, and files anyone can check |
| [Apps for Amazon's Vega OS](https://crestrondude.github.io/portfolio/vega-os/) | New apps, and moves from Android and Fire OS |
| [AI in the product you already have](https://crestrondude.github.io/portfolio/ai/) | Claude, GPT, Grok or a model on your own machine, beside web apps and old systems |
| [TV and streaming apps](https://crestrondude.github.io/portfolio/services/tv-apps/) | Roku, Fire OS, Android TV, Google TV |
| [AI agents and assistants](https://crestrondude.github.io/portfolio/services/ai-agents/) | Agents that use a browser, ask before anything risky, and leave a record |
| [Web apps and SaaS](https://crestrondude.github.io/portfolio/services/web-and-saas/) | Next.js, NestJS, PostgreSQL, Stripe |
| [AV control and meeting rooms](https://crestrondude.github.io/portfolio/services/av-and-meeting-rooms/) | Crestron, Q-SYS, AMX, RTI, Teams Rooms, Microsoft 365 |
| [Phone, car and desktop apps](https://crestrondude.github.io/portfolio/services/phone-car-desktop/) | iPhone, Android, CarPlay, Android Auto, Windows, macOS |
| [Live video and signage](https://crestrondude.github.io/portfolio/services/live-video-and-signage/) | Streaming engines in Go, signs on the TVs you own |

I work for Canada and the United States. Write to [admin@intelligentai.services](mailto:admin@intelligentai.services), or [sketch your project](https://crestrondude.github.io/portfolio/start/) and send me the drawing. Investing in products? [Here is the state of each one](https://crestrondude.github.io/portfolio/investors/).

My product code is private. I'm happy to walk you through it on a call.
