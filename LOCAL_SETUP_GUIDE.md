# Local Setup Guide for ERPNext

This guide covers how to set up the ERPNext system locally, both for a production-like environment (using Docker) and for test/development environments (using bench).

## Production Setup (Local / Try on your environment)

This setup uses Docker and is intended for a production-like evaluation.

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose v2](https://docs.docker.com/compose/)
- [git](https://docs.github.com/en/get-started/getting-started-with-git/set-up-git)

> For Docker basics and best practices refer to Docker's [documentation](https://docs.docker.com)

### Steps

1. First clone the docker repo:

   ```sh
   git clone https://github.com/frappe/frappe_docker
   cd frappe_docker
   ```

2. Then run:

   ```sh
   docker compose -f pwd.yml up -d
   ```

3. Wait for a couple of minutes for the ERPNext site to be created or check the `create-site` container logs before opening the browser on port `8080`.
   - **username:** `Administrator`
   - **password:** `admin`

*See [Frappe Docker](https://github.com/frappe/frappe_docker/blob/main/docs/01-getting-started/03-arm64.md) for ARM based docker setup, and [Frappe Docker Documentation](https://github.com/frappe/frappe_docker) for full documentation & FAQ.*

> **⚠️ Disposable demo only**
>
> **This setup is intended for quick evaluation. Expect to throw the environment away.** You will not be able to install custom apps to this setup. For production deployments, custom configurations, and detailed explanations, see the full documentation.


## Development / Test Setup (Local)

To setup the repository locally for development and testing, follow the steps mentioned below:

### Manual Install

The Easy Way: our install script for bench will install all dependencies (e.g. MariaDB). See https://github.com/frappe/bench for more details.

New passwords will be created for the ERPNext "Administrator" user, the MariaDB root user, and the Frappe user (the script displays the passwords and saves them to `~/frappe_passwords.txt`).

### Local Steps

1. Setup bench by following the [Installation Steps](https://frappeframework.com/docs/user/en/installation) and start the server:

   ```sh
   bench start
   ```

2. In a separate terminal window, run the following commands to create a new site:

   ```sh
   # Create a new site
   bench new-site erpnext.localhost
   ```

3. Get the ERPNext app and install it:

   ```sh
   # Get the ERPNext app
   bench get-app https://github.com/frappe/erpnext

   # Install the app
   bench --site erpnext.localhost install-app erpnext
   ```

4. Open the URL `http://erpnext.localhost:8000/app` in your browser, you should see the app running.
