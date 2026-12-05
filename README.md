> [!IMPORTANT]
> **This project is archived and no longer maintained.** It has been replaced by
> [Open Rescue](https://github.com/leethobbit/open-rescue), a rewrite that covers everything Dragonroost did
> and much more (a species care library, medical scheduling, a volunteer calendar, donations, reports) and runs
> as a single program on Windows without Docker. This repository stays up, read-only, for reference.

<div align="center">
    <img src="dragonroost/static/images/favicons/dragonroost_banner_light.png" width="auto" alt="Dragonroost Logo">
</div>
<h3 align="center">
    Self-hosted Animal Rescue/Shelter Management Software, written in Python with Django and htmx.
</h3>
<br>
<br>

[![Built with Cookiecutter Django](https://img.shields.io/badge/built%20with-Cookiecutter%20Django-ff69b4.svg?logo=cookiecutter)](https://github.com/cookiecutter/cookiecutter-django/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

License: MIT

## Screenshots

![Dragonroost Homepage](example/screenshots/dragonroost-dash-v4.png)
![Dragonroost Animal Detail Page](example/screenshots/dragonroost-animal-detail.png)
![Dragonroost Species List Page](example/screenshots/dragonroost-species-list.png)

## Roadmap

Dragonroost is largely complete and development is paused for now. For a general idea of what is available, please check out the [roadmap](ROADMAP.md).

## Getting Started

Until a proper, simplified deployment is ready, you can use the following to get started testing this application:

- Ensure Docker Desktop and git are installed on your system.
- Clone the repository with `git clone https://github.com/leethobbit/dragonroost.git` and change directories to the newly created folder from the clone command.
- Build the local dev images with `docker-compose -f docker-compose.local.yml build`
- Start the local dev images with `docker-compose -f docker-compose.local.yml up -d`

This project was built with cookiecutter-django, for more information you can view [their documentation](https://cookiecutter-django.readthedocs.io/en/latest/2-local-development/developing-locally-docker.html)

## Settings

Moved to [settings](http://cookiecutter-django.readthedocs.io/en/latest/settings.html).

## Basic Commands

### Setting Up Your Users

- To create a **normal user account**, just go to Sign Up and fill out the form. Once you submit it, you'll see a "Verify Your E-mail Address" page. Go to your console to see a simulated email verification message. Copy the link into your browser. Now the user's email should be verified and ready to go.

- To create a **superuser account**, use this command:

      python manage.py createsuperuser

For convenience, you can keep your normal user logged in on Chrome and your superuser logged in on Firefox (or similar), so that you can see how the site behaves for both kinds of users.

### Type checks

Running type checks with mypy:

    mypy dragonroost

### Test coverage

To run the tests, check your test coverage, and generate an HTML coverage report:

    coverage run -m pytest
    coverage html
    open htmlcov/index.html

#### Running tests with pytest

    pytest

### Live reloading and Sass CSS compilation

Moved to [Live reloading and SASS compilation](https://cookiecutter-django.readthedocs.io/en/latest/developing-locally.html#sass-compilation-live-reloading).

## Deployment

The following details how to deploy this application.

### Docker

See detailed [cookiecutter-django Docker documentation](http://cookiecutter-django.readthedocs.io/en/latest/deployment-with-docker.html).

### Attributions

[Favicon created by max.icons - Flaticon](https://www.flaticon.com/free-icons/dino)
