# Sem_website

Website for **SEM Group**: exhibition stall design, fabrication, events and interiors.
Built with plain HTML, CSS and JavaScript (no frameworks or build step).

## Structure

```
index.html          Homepage (overview of every section)
about.html          Company story, numbers and how we work
services.html       Each service in detail, stall layout picker and process
projects.html       Exhibition projects page (filterable grid + details for each event)
industries.html     Industries served and what each one needs
infrastructure.html Workshop, machinery, storage and installation
locations.html      One page for all locations; the content comes from js/locations.js
contact.html        Quote form, next steps and FAQ
css/style.css       Styles and responsive layout
js/main.js          Menu, scroll effects, counters, testimonial slider, lightbox, project filter, quote form
js/locations.js     Location data (venues, projects, map, WhatsApp number) and page logic
images/             Site images (WebP); event posters in images/projects/
docs/               Website plan and image prompts
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 5500
```

then visit http://localhost:5500.

## Deploy

Pushing to `main` deploys automatically to two places:

- **semgroup.in**: the server checks GitHub every minute and fast-forwards `/var/www/semgroup.in`
  (`/usr/local/bin/deploy-semgroup.sh`, run by `/etc/cron.d/semgroup-deploy`). Each deploy is logged
  in `/var/log/semgroup-deploy.log`. Don't edit files in that folder directly: a fast-forward can't
  apply on top of local changes, so deploys would stop.
- **GitHub Pages**: https://rawat6262.github.io/Sem_website/

## Quote form

Enquiries are emailed through [Web3Forms](https://web3forms.com). The access key is set in `js/main.js`
(`WEB3FORMS_ACCESS_KEY`). To change the receiving email, update it in the Web3Forms dashboard.

## Still to replace

- Confirm the email address and working hours
- Company story and page copy, to review against what SEM Group actually offers
- Each regional office's address and phone number
- Client logos and testimonials
- Project names, events and photos of real completed work
