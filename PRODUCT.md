# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- People looking for a way to keep track of medication schedules and reminders, or to remember what they cooked and decide what to make next.
- Existing Medicine Reminder and Dish Log users who have a question, found an issue, or want to share feedback.

## Product Purpose

Petrenko Dev Apps is Pavlo Petrenko's official showcase and support site for his independent mobile apps. Visitors can understand what each app does, preview its screens, find it on Google Play, and contact the developer directly.

## Operating Context

- The English-language homepage introduces Petrenko Dev, links to both apps, and provides support contact details.
- Each app page describes the app's features, shows screenshots, and links to its Android listing on Google Play.
- Support is available at petrenko.pavlo.dev@gmail.com. The site asks users reporting an issue to include the app name, their device and operating system version, and a short description.

## Capabilities and Constraints

- Medicine Reminder helps users organize medications and schedules and set reminders. It is built with React Native.
- Dish Log helps users save and tag dishes, see when they last cooked them, and decide what to make next. It is built with Flutter.
- The website is a static Astro project deployed to GitHub Pages.

## Evidence on Hand

- The site brief lives in `tasks/site.md`. The homepage and app pages live in `src/pages/`, and `src/components/ProductPage.astro` contains the app descriptions and Google Play destinations.
- App screenshots are available in `public/images/mr/` and `public/images/dl/`.

## Product Principles

- Describe the everyday task each app helps people accomplish.
- Let visitors preview the apps before opening Google Play.
- Keep direct access to developer support easy to find.
