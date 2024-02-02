A little history of what this site's been through over the years, always meant as a portfolio for my websites/graphic design/apps.

# Wordpress
In ~2011, I started https://dylangattey.com by creating a Wordpress site, mostly to show some of my graphic design/iOS apps, and to have a place to play with online. I used a standard theme, then wrote my own custom theme, but it was cumbersome and hard to edit. When I wanted to tweak styling or content, I had to mess with PHP. Additionally, Wordpress was quite slow and not worth it for a site that didn't change often.

# Angular [with Wordpress]

### Version 0.0.x - 0.1.0
Eventually, I moved away from Wordpress and created this repo in spring 2016,
where I started implementing a basic site in AngularJS. This was before
Angular2, and it involved a lot of manual setup, routing, weirdness with
Javascript, and too much overhead. Lots of specifics with
Webpack and Gulp to get the site to build.

Wordpress JSON was still the content API, which made it simple to try out. The templates were very hand-written, with separate CSS/HTML files. Shockingly, there was some Typescript for the data models, even way back then. RXJS made an appearance for some functional programming!

Before switching away from Javascript, I integrated
[Susy](https://oddbird.net/susy/), a grid system that was easy to use in SCSS.
This was before CSS Grid was implemented, so it was a good solution for the
time. Check out [0.0.1](https://github.com/dgattey/dg/releases/tag/0.0.1) for
the first version with Susy.

# Jekyll
### Version 0.1.x – 0.3.x
Summer 2016 marked me getting fed up with Angular + the delicateness of build systems. Most of the app wasn't JS-necessary, so I started investigating static site generators.

One of Hugo, Gatsby, or Jekyll looked to be good static site
generators. Jekyll seemed easiest and had a lot of plugins to replace some
of the Gulp functionality, so I integrated that in version
[0.1.0](https://github.com/dgattey/dg/releases/tag/0.1.0). It was a good choice. I was able to automate some build tasks and Markdown was useful when I didn't need pure HTML. It was also pretty fast. HTML + Liquid templates powered the app, and content moved into the repo instead of living in Wordpress. Getting things optimized was a little rough, but the plugins made it work. That got me through a few years with mostly content updates.

I kept iterating, simplifying and clarifying until December 2016. I took a
break and continued during May 2017, making a fun grid with random rotations
and bright colors and a bunch of projects. It was a little chaotic, but
nicer than the barebones site I was working with at the time. Then, I largely
abandoned the project since life got busy.

### Version 0.4.x – 1.0.0
At the beginning of 2019, I decided to actually work on this site again,
and treat it like an actual project. I migrated my Trello board to Github
Issues in this repo, added milestones, labels, and started using pull
requests to better track my work. Though I added a lot of process, it became
easier and easier to make progress with some guidelines.

To modernize it, I took out Susy since CSS grids became widely available.
I simplified the logo and began using simple text instead, along with a
nicer font. The design changed cause I got bored of the static grid there once was, and I like tweaking. I focused on speed and added plugins/optimized my way to a good Lighthouse score. But once I started getting an asset pipeline with automatic webp image generation/etc, it got hairy. Getting a service worker actually serving offline data was pretty cool too!

### Version 1.0.x - 2.0.0
In spring 2019, I swapped from a manual script that ran the Jekyll build to Netlify + using an automated deploy. Night and day! Wrapping the site with Cloudflare also made it way faster, redundant, and simpler. A push
to master meant a deployment, and I could actually focus on getting work done.

Integrating Content Security Policy was a fun trial, but I eventually scrapped it because it was so brittle and a headache to work with. I added linters + wrote a little webhook script to automatically bump the version. It was rudimentary but worked. I kept redesigning the grid to make it more interactive + added a more complicated About page. By this point I had multiple layers of caching, JS + HTML + SCSS + a custom image pipeline script. Way too much for Jekyll alone. At the end of 2019 I stopped working on the site for awhile again.

# Gatsby [with Contentful]
### Version 2.0.x - 2.5.0
With a fresh eye, I dove back into the site in spring 2021. This marked me getting semantic-release implemented + swapping to Gatbsy as I converted the site (back) to a React & JS based workflow that used a new content solution, Contentful, to pull data to create the actual site. Switching to an actual CDN worked amazingly to keep the repo cleaner and enhance how simple my code changes could be. There was some Typescript I converted to since types are nice, but I didn't go all the way. I struggled with slow builds and annoyances when bumping package versions with Gatsby for six or eight months. But ultimately Gatbsy was too buggy + tediously slow to use, even though its GraphQL usage was sick.

# Next
### Version 2.5.0
The end of 2021 marked the swap to Next as a framework and Vercel as a new host to deploy it since Netlify had gotten crusty. Also, I made Typescript the language of choice and fully converted, instead of keeping the hybrid mix I'd used with Gatsby. I added features like a map to show my location, light/dark mode (finally), Spotify + Strava to show my latest stats, and new projects I'd worked on since 2019. I released the Next version of the site in spring 2022, with content fully separated from design to make it easier to keep it updated through the years.

To power the Strava/Spotify integrations, I started using PlanetScale (distributed DB on MySQL) and real Oauth flows. Later in 2023, I swapped to pnpm and a real monorepo setup to make it a little faster to get changes implemented and keep code separate.