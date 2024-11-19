Welcome to the IrvineHacks website!

# Overview

This monorepo uses [turborepo](https://turbo.build/repo) with [pnpm](https://pnpm.io/) as a package manager. It contains the following applications:

## `apps/site`
A [Next.js](https://nextjs.org/) 13 App Router application that contains the frontend for the IrivneHacks site. At the moment, the site contains the following sections:

- User-facing frontend that contains a home page, a resources page, and a schedule page
- Administration portal where organizers can review applications and check hackathon participants into the hackathon and workshops at the hackathon

The development server runs at `http://localhost:3000`. If this port is taken, the next available port will be used.