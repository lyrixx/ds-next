# CHANGELOG

## 4.0.0 (not released yet)

* Tooling
  * Migrate from Invoke to Castor
  * Add `castor symfony` to install a Symfony application
  * Add `castor init` command to initialize a new project
  * `castor init` keeps the CI (GitHub Actions) for the project, without what only tests docker-starter
  * Add a `test` context
  * Add a `prod` context to build, run and push production images
  * `castor docker:push --tag=...` also pushes the images
  * Add the `app_dir` variable to move the application directory (or use the root of the repository)
  * Add the `http_port` variable, the port of the `prod` context
  * The `prod` context picks the optional `docker-compose.prod.override.yml` file
  * Load the committed compose files of the project, `docker-compose.project.yml` and `docker-compose.prod.project.yml`
  * Add the `php_extensions` variable, to install PHP extensions without editing the Dockerfile
  * Add the `system_packages` and `builder_system_packages` variables, to install Debian packages without editing the Dockerfile
  * Add the `nodejs` variable, to pick the version of Node.js, or not to install it
  * Add the `writable_dirs` variable, the directories the production image lets the application write in
  * Add `castor test:starter` to test the castor tasks shared with the projects
  * Move the castor tasks shared with the projects to `.castor/starter/`, which
    can be installed as a Castor remote package (`jolicode/docker-starter`)
  * Add `castor starter:sync` to update the files coming from docker-starter in
    a project (CI workflows included), with a 3-way merge
  * Move PostgreSQL to an extension, and add the `mariadb`, `redis`, `rabbitmq`,
    `meilisearch`, `mailpit`, `cron` and `demo` extensions, added to a project with
    `castor starter:add` and updated by `castor starter:sync`
  * Add the `elasticsearch`, `clickhouse`, `mercure`, `gotenberg`, `chrome`,
    `varnish` and `redirectionio` extensions (`castor chrome` is replaced by the
    `chrome` extension); the reverse proxies of the extensions are chained in
    front of nginx
  * `castor starter:sync` creates the files of the project that docker-starter adds
    (e.g. `app-project.ini`), then never changes them
  * Add the `php_server` variable, to run PHP with FrankenPHP instead of nginx and php-fpm
  * Add the `starter-sync` workflow, which opens a pull request every week with
    `castor starter:sync`, and the `.github/actions/setup` composite action, with
    the steps shared by the jobs of the CI
* Services
  * Upgrade Traefik from v2.7 to v3.0
  * Upgrade to PostgreSQL v18
    * The official image now keeps the data in `/var/lib/postgresql/<major>/docker`: the volume must be mounted at `/var/lib/postgresql` (not `/var/lib/postgresql/data`), and existing databases must be migrated (dump/restore or `pg_upgrade`)
  * Replace maildev with Mailpit
* PHP
  * Drop support for PHP < 8.3
  * Add support for PHP 8.4, 8.5
  * Add support for pie
  * Add some PHP tooling (PHP-CS-Fixer, PHPStan, Twig-CS-Fixer)
  * Add `castor qa:lint`: the YAML and Twig linters of Symfony, and the Doctrine mapping validation
  * `castor qa:install` and `castor qa:update` handle every tool of `tools/`
  * Update Composer to version 2.8
  * Require a minimal patch version of PHP, to force the upgrade after a security release
  * Add `app-project.ini`, the PHP settings of the project, in every image
  * Add `nginx/project.conf`, the nginx directives of the project
* Builder
  * Update NodeJS to version 20.x LTS
  * Add support for autocomplete (composer & symfony)
* Docker:
  * Add a dockerfile linter
  * Do not store certificates in the router image
  * Do not hardcode a user in the Dockerfile (and so the image), map it dynamically
  * Mount the project in `/var/www` instead of `/home/app`
  * Add git worktree support (auto-isolated project name, ports, volumes, networks)
  * Add support for caching image cache in a registry
  * Build (and push the cache of) each service separately, in parallel, so services sharing a stage all reuse their cache
  * Copy the build context files as late as possible, so a checkout with another umask than the CI only rebuilds cheap steps
  * Add production images (`php` and `nginx`): code baked in, non-root, php-fpm on a unix socket
  * Push the production images from the CI only when the `PUSH_PRODUCTION_IMAGES` repository variable is `true`
  * Share php-fpm and nginx configuration between the dev `frontend` container and the production images
  * The `frontend` container now listens on port 8080 and php-fpm on a unix socket
  * Keep the port of the `Host` header in `HTTP_HOST`, dropped by Debian's nginx (absolute URLs on a git worktree stack)
  * Upgrade base to Debian Bookworm (12.5)

## 3.11.0 (2023-05-30)

* Use docker stages to build images

## 3.10.0 (2023-05-22)

* Fix workers detection in docker v23
* Update Invoke to version 2.1
* Update Composer to version 2.5.5
* Upgrade NodeJS to 18.x LTS version
* Migrate to Compose V2

## 3.9.0 (2022-12-21)

* Update documentation cookbook for installing redirection.io and Blackfire to
  remove deprecated apt-key usage
* Update Composer to version 2.5.0
* Increase the number of FPM worker from 4 to 25
* Enabled PHP FPM status page on `/php-fpm-status`
* Added support for PHP 8.2

## 3.8.0 (2022-06-15)

* Add documentation cookbook for using pg_activity
* Forward CI env vars in Docker containers
* Run the npm/yarn/webpack commands on the host for all mac users (even the ones not using Dinghy)
* Tests with PHP 7.4, 8.0, and 8.1

## 3.7.0 (2022-05-24)

* Add documentation cookbook for installing redirection.io
* Upgrade to Traefik v2.7.0
* Upgrade to PostgreSQL v14
* Upgrade to Composer v2.3

## 3.6.0 (2022-03-10)

* Upgrade NodeJS to version 16.x LTS and remove deprecated apt-key usage
* Various fix in the documentation
* Remove certificates when destroying infrastructure

## 3.5.0 (2022-01-27)

* Update PHP to version 8.1
* Generate SSL certificates with mkcert when available (self-signed otherwise)

## 3.4.0 (2021-10-13)

* Fix `COMPOSER_CACHE_DIR` default value when composer is not installed on host
* Upgrade base to Debian Bullseye (11.0)
* Document webpack 5+ integration

## 3.3.0 (2021-06-03)

* Update PHP to version 8.0
* Update Composer to version 2.1.0
* Fix APT key for Sury repository
* Fix the version of our debian base image

## 3.2.0 (2021-02-17)

* Migrate CI from Circle to GitHub Actions
* Add support for `docker-compose.override.yml`

## 3.1.0 (2020-11-13)

 * Fix TTY on all OS
 * Add default vendor installation command with auto-detection in `install()` for Yarn, NPM and Composer
 * Update Composer to version 2
 * Install by default php-uuid extension
 * Update NodeJS from 12.x to 14.x

## 3.0.0 (2020-07-01)

 * Migrate from Fabric to Invoke
 * Migrate from Alpine to Debian for PHP images
 * Add a confirmation when calling `inv destroy`
 * Tweak the PHP configuration
 * Upgrade PostgreSQL from 11 to 12
 * Upgrade Traefik from 2.0 to 2.2
 * Add an `help` task. This is the default one
 * The help command list all HTTP(s) services available
 * The help command list tasks available
 * Fix the support for Mac and Windows
 * Try to map the correct Composer cache dir from the host
 * Enhance the documentation

## 2.0.0 (2020-01-08)

* Better Docker for Windows support
* Add support for running many projects at the same time
* Upgrade Traefik from 1.7 to 2.0
* Add native support for workers

## 1.0.0 (2019-07-27)

* First release
