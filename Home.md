## What is DG?

It's the personal portfolio of Dylan Gattey, accessible at <https://dylangattey.com>. It's gone through a lot of churn over the years as it's transitioned from a Wordpress site to here.

## History

### Initial site

I first made my website by using a Wordpress site with a custom theme, but it
was too cumbersome and hard to edit. When I wanted to tweak styling or content,
I had to log in and change code in different places to accomplish what I
wanted. Additionally, Wordpress is really slow and not worth it for a site
that doesn't change often.

### This repo

Eventually, I moved away from Wordpress and created this repo in March 2016,
where I started implementing a basic site in AngularJS. This was before
Angular2, and it involved a lot of manual setup, routing, weirdness with
Javascript, and too much overhead. I remember having to do a ton with
Webpack/Gulp to get the site to build, and I was constantly updating my npm
packages. Regardless, also not the right approach for a static site.

Before switching away from Javascript, I integrated
[Susy](https://oddbird.net/susy/), a grid system that was easy to use in SCSS.
This was before CSS Grid was implemented, so it was a good solution for the
time. Check out [0.0.1](https://github.com/dgattey/dg/releases/tag/0.0.1) for
the first version with Susy.

### Static site generation

Investigating, either Hugo, Gatsby, or Jekyll looked to be good static site
generators. Jekyll seemed easiest and had a lot of plugins to replace some
of the Gulp functionality, so I integrated that in version
[0.1.0](https://github.com/dgattey/dg/releases/tag/0.1.0). It's turned out
to be a great choice. The site builds and loads fast, I can use Markdown
when I don't need pure HTML, I can automate some build tasks, and it's clean
and clear what's happening.

I kept iterating, simplifying and clarifying until December 2016. I took a
break and continued during May 2017, making a fun grid with random rotations
and bright colors and a bunch of projects. It was a little chaotic, but
nicer than the barebones site I was working with at the time. Then, I largely
abandoned the project since life got busy.

## Getting serious

At the beginning of 2019, I decided to actually work on this site again,
and treat it like an actual project. I migrated my Trello board to Github
Issues in this repo, added milestones, labels, and started using pull
requests to better track my work. Though I added a lot of process, it became
easier and easier to make progress with some guidelines.

To modernize it, I took out Susy since CSS grids have become widely available.
I also simplified the logo and began using simple text instead, along with a
nicer font from Adobe Fonts. I moved the site from manual deployment to
Netlify & Cloudflare to make it way faster, redundant, and simpler. A push
to master meant a deployment, and I could actually focus on getting work done.

Typical me, I had too much fun with optimizations and making perfect code, so
a lot of the content still needs work, but the site is in good shape. There's
a backlog of tasks, it's a simpler site, and it loads blazing fast with a
service worker integrated. Almost there!