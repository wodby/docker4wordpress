# Docker-based WordPress Stack

[![Build Status](https://github.com/wodby/docker4wordpress/workflows/Run%20tests/badge.svg)](https://github.com/wodby/docker4wordpress/actions)

## Introduction

Docker4WordPress is a set of docker images optimized for WordPress. Use `compose.yml` file from this repository to spin
up a local environment for WordPress on Linux, macOS and Windows.

* Read the docs on [**how to use**](https://wodby.com/docs/1.0/stacks/wordpress/local#usage)
* Deploy to production with the [WordPress stack on Wodby](https://wodby.com/deploy-wordpress)
* Ask questions on [Discord](http://discord.wodby.com/)
* Ask questions on [Slack](http://slack.wodby.com/)
* Follow [@wodbycloud](https://twitter.com/wodbycloud) for future announcements

## Stack

The WordPress stack consists of the following containers:

| Container             | Versions               | Image                                     | Enabled by default |
|-----------------------|------------------------|-------------------------------------------|--------------------|
| [Nginx]               | 1.31, 1.30             | [wodby/nginx]                             | ✓                  |
| [Apache]              | 2.4                    | [wodby/apache]                            |                    |
| [WordPress]           | 7                      | [wodby/wordpress]                         | ✓                  |
| [PHP]                 | 8.5, 8.4, 8.3, 8.2     | [wodby/wordpress-php]                     |                    |
| Crond                 |                        | [wodby/wordpress-php]                     | ✓                  |
| [MariaDB]             | 12.3, 11.8, 11.4, 10.11       | [wodby/mariadb]                           | ✓                  |
| [Valkey]              | 9.2, 9.1, 9.0, 8.1, 8.0, 7 | [wodby/valkey]                            |                    |
| [Redis]               | 8.12, 8.10, 8.8, 8.6, 8.4, 8.2, 7.4 | [wodby/redis]                             |                    |
| [Memcached]           | 1                      | [wodby/memcached]                         |                    |
| Vinyl ([Varnish])     | 9.1, 6.0               | [wodby/vinyl]                             |                    |
| [Node.js]             | 26, 24, 22             | [wodby/node]                              |                    |
| [Solr]                | 10, 9                  | [wodby/solr]                              |                    |
| OpenSearch            | 2                      | [opensearchproject/opensearch]            |                    |
| OpenSearch Dashboards | 2                      | [opensearchproject/opensearch-dashboards] |                    |
| Gotenberg             | latest                 | [gotenberg/gotenberg]                     |                    |
| Mailpit               | latest                 | [axllent/mailpit]                         | ✓                  |
| [OpenSMTPD]           | 7                      | [wodby/opensmtpd]                         |                    |
| [Rsyslog]             | latest                 | [wodby/rsyslog]                           |                    |
| [Webgrind]            | 1                      | [wodby/webgrind]                          |                    |
| [XHProf viewer]       | latest                 | [wodby/xhprof]                            |                    |
| Adminer               | 6                      | [wodby/adminer]                           |                    |
| phpMyAdmin            | latest                 | [phpmyadmin/phpmyadmin]                   |                    |
| Traefik               | 3                      | [_/traefik]                               | ✓                  |

## Documentation

Full documentation is available at https://wodby.com/docs/1.0/stacks/wordpress/local.

## Image tags

Wodby images that package upstream software use `[VERSION]-r[N]` tags, for example
`wodby/mariadb:11.4-r0`. `11.4` selects the MariaDB version line and `r0` identifies
the Wodby image revision. Revisions include application updates and image changes;
review the image release notes before upgrading because the revision number does
not indicate compatibility.

Major/minor tags share a revision counter per image repository. Full-version tags,
such as `11.4.2-r0`, start at `r0` again for each exact upstream version. Matching
Git tags identify the source commit for each published revision. Development
variants retain their qualifier, for example `8.5-dev-r0`.

Use the versioned image tags supplied in `.env` instead of floating tags such as
`latest`. Previously published tags remain available. Wodby software such as Backup
uses semantic product versions, and third-party images follow their own tag formats.
See the [image revision policy](https://github.com/wodby/images#image-revisions)
for details.

## Maintenance

We regularly update images used in this stack and release them together,
see [releases page](https://github.com/wodby/docker4wordpress/releases) for full changelog and update instructions. Most
of routine updates for images and this project performed by [the bot](https://github.com/wodbot) via scripts located
at [wodby/images](https://github.com/wodby/images).

## Deploy to production

Docker4WordPress is for local development with Docker Compose. To run the same stack in production, use
the [WordPress stack on Wodby](https://wodby.com/deploy-wordpress).

It runs your Composer-based WordPress repository on Kubernetes with the same `wodby/wordpress-php` image you use
locally, behind Nginx, with MariaDB, Valkey, and Vinyl (Varnish) as optional services. You choose where it runs: Wodby
Cloud, a Kubernetes cluster in your own cloud account, or a single server of your own.

* Start from the Vanilla WordPress boilerplate, or connect your own repository
* The WordPress configuration is generated from the environment, including the site address, keys, and salts
* WordPress content is kept on shared persistent storage
* CI/CD and backups are built in
* A free plan is available, including on a server of your own

Read the [WordPress stack guide](https://wodby.com/docs/2.0/stacks/catalog/wordpress/), or
see [WordPress hosting on Wodby](https://wodby.com/wordpress-hosting) and [pricing](https://wodby.com/pricing).

## Other Docker4x projects

* [docker4php](https://github.com/wodby/docker4php)
* [docker4drupal](https://github.com/wodby/docker4drupal)
* [docker4ruby](https://github.com/wodby/docker4ruby)
* [docker4python](https://github.com/wodby/docker4python)

## License

This project is licensed under the MIT open source license.

[Apache]: https://wodby.com/docs/1.0/stacks/wordpress/containers#apache

[MariaDB]: https://wodby.com/docs/1.0/stacks/wordpress/containers#mariadb

[Memcached]: https://wodby.com/docs/1.0/stacks/wordpress/containers#memcached

[Nginx]: https://wodby.com/docs/1.0/stacks/wordpress/containers#nginx

[Node.js]: https://wodby.com/docs/1.0/stacks/wordpress/containers#nodejs

[OpenSMTPD]: https://wodby.com/docs/1.0/stacks/wordpress/containers#opensmtpd

[PHP]: https://wodby.com/docs/1.0/stacks/wordpress/containers#php

[Rsyslog]: https://wodby.com/docs/1.0/stacks/wordpress/containers#rsyslog

[Solr]: https://wodby.com/docs/1.0/stacks/solr

[Varnish]: https://wodby.com/docs/1.0/stacks/wordpress/containers#varnish

[Valkey]: https://wodby.com/docs/1.0/stacks/wordpress/containers#valkey

[Redis]: https://wodby.com/docs/1.0/stacks/wordpress/containers#redis

[Webgrind]: https://wodby.com/docs/1.0/stacks/wordpress/containers#webgrind

[Wordpress]: https://wodby.com/docs/1.0/stacks/wordpress/containers#php

[XHProf viewer]: https://wodby.com/docs/1.0/stacks/php/containers#xhprof-viewer

[_/traefik]: https://hub.docker.com/_/traefik

[gotenberg/gotenberg]: https://hub.docker.com/r/gotenberg/gotenberg

[axllent/mailpit]: https://hub.docker.com/r/axllent/mailpit

[phpmyadmin/phpmyadmin]: https://hub.docker.com/r/phpmyadmin/phpmyadmin

[wodby/adminer]: https://github.com/wodby/adminer

[wodby/apache]: https://github.com/wodby/apache

[wodby/mariadb]: https://github.com/wodby/mariadb

[wodby/memcached]: https://github.com/wodby/memcached

[wodby/nginx]: https://github.com/wodby/nginx

[wodby/node]: https://github.com/wodby/node

[wodby/opensmtpd]: https://github.com/wodby/opensmtpd

[wodby/valkey]: https://github.com/wodby/valkey

[wodby/redis]: https://github.com/wodby/redis

[wodby/rsyslog]: https://github.com/wodby/rsyslog

[wodby/solr]: https://github.com/wodby/solr

[wodby/vinyl]: https://github.com/wodby/vinyl

[wodby/webgrind]: https://hub.docker.com/r/wodby/webgrind

[wodby/wordpress-php]: https://github.com/wodby/wordpress-php

[wodby/wordpress]: https://github.com/wodby/wordpress

[wodby/xhprof]: https://github.com/wodby/xhprof

[opensearchproject/opensearch]: https://hub.docker.com/r/opensearchproject/opensearch

[opensearchproject/opensearch-dashboards]: https://hub.docker.com/r/opensearchproject/opensearch-dashboards
