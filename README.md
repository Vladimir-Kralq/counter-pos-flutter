# Counter POS

> A real company project I worked on during my internship.

Quick sales for a bar, café or small shop.

Built in **Android Studio** with **Flutter** and **Dart**: one codebase for Android tablets and desktop. The Android-specific part is written in **Kotlin**.

## Tech stack

- **App:** Flutter, Dart, Provider
- **Data:** Drift (SQLite), GetStorage
- **Android:** Kotlin, Gradle (Kotlin DSL), Java 17
- **Integrations:** ERPNext REST API, Datecs fiscal device, printing

## What I built

This was a team project. I redesigned the product catalog and its navigation.

- **Category tabs:** one compact row that scrolls by touch, mouse wheel or dragging, and keeps the selected tab in view.
- **Subcategories:** a dropdown next to the tabs, with a layout measured against the real width of the panel.
- **Fixed header:** search and categories stay in place while only the product grid scrolls. The grid returns to the top when the category changes.
- **Search setting:** the search field can be shown or hidden, and the choice is saved between restarts.
- **Navigation rail:** an updated side menu.
- **Tests:** widget tests for the view modes, scrolling, category selection, resizing and the saved setting.

## Code in this repository

[`catalog-redesign.patch`](changes/catalog-redesign.patch) contains the changes from my commit, including the widget tests. It is not a complete app and does not run on its own.

How to read it: lines that start with `+` are mine. Lines that start with `-` or with a space are the team's existing code, shown only for context.

I left out the generated translation files and replaced one category name. The comments are partly in Bulgarian, as in the original project.

## Note

The project belongs to the company and works with an internal ERP. The rest of the code is not published. This repository contains no customer data, access keys or internal addresses.
