# venusian-voyager

**The components of the [Venusian framework](https://github.com/VenusianPHP/framework), one repository each.**

Voyager is the core of Venusian. Every repository in this organization is a read-only split of one of its components, written from [VenusianPHP/framework](https://github.com/VenusianPHP/framework) by the release process and tagged with the framework's version.

## Using a component

Most applications want the whole framework, which already contains every component here:

```shell
composer require venusian/framework
```

A package that needs only part of it can require that part alone. Each repository is published under the `venusian-voyager` vendor:

```shell
composer require venusian-voyager/io-pools
```

## Changing a component

Issues and pull requests go to [VenusianPHP/framework](https://github.com/VenusianPHP/framework). The repositories here are written by the release process, so a pull request opened against one of them can't be merged.

## The components

- **The loop and what runs on it:** [io-pools](https://github.com/venusian-voyager/io-pools) (the event loop, timers and worker pools), [sketches](https://github.com/venusian-voyager/sketches) (programs with a boot step, a frame loop and a shutdown step), [workflows](https://github.com/venusian-voyager/workflows), [concurrency](https://github.com/venusian-voyager/concurrency), [process](https://github.com/venusian-voyager/process), [signals](https://github.com/venusian-voyager/signals), [queue](https://github.com/venusian-voyager/queue), [bus](https://github.com/venusian-voyager/bus), [pipeline](https://github.com/venusian-voyager/pipeline)
- **The application:** [vessel](https://github.com/venusian-voyager/vessel) (the service container), [nuts-and-bolts](https://github.com/venusian-voyager/nuts-and-bolts) (the shared support code), [contracts](https://github.com/venusian-voyager/contracts), [config](https://github.com/venusian-voyager/config), [console](https://github.com/venusian-voyager/console), [log](https://github.com/venusian-voyager/log), [filesystem](https://github.com/venusian-voyager/filesystem), [cache](https://github.com/venusian-voyager/cache)
- **Data:** [database](https://github.com/venusian-voyager/database), [graph](https://github.com/venusian-voyager/graph) (graph databases), [redis](https://github.com/venusian-voyager/redis), [pagination](https://github.com/venusian-voyager/pagination), [collections](https://github.com/venusian-voyager/collections)
- **Network:** [http](https://github.com/venusian-voyager/http), [broadcasting](https://github.com/venusian-voyager/broadcasting)
- **Security:** [encryption](https://github.com/venusian-voyager/encryption), [hashing](https://github.com/venusian-voyager/hashing)
- **Small supports:** [macroable](https://github.com/venusian-voyager/macroable), [conditionable](https://github.com/venusian-voyager/conditionable), [reflection](https://github.com/venusian-voyager/reflection)

Two older repositories, `magic-aliases` and `translation`, are no longer among the components the framework publishes.

## Part of VenusianScrapyard

VenusianScrapyard is one PHP ecosystem for building software that isn't a website: desktop applications, games, embedded devices and AI tooling. It is spread over several organizations, each holding one layer.

**Framework**

- [VenusianPHP](https://github.com/VenusianPHP): the framework, its visual output, widget, web server and game engine packages, the installer and build tooling, and the docs
- [venusian-voyager](https://github.com/venusian-voyager): the framework's components, one read-only repository each ← you are here
- [venusian-surface](https://github.com/venusian-surface): the visual output components, one read-only repository each
- [venusian-mariner](https://github.com/venusian-mariner): the web server's components, one read-only repository each
- [jovian-packages](https://github.com/jovian-packages): drivers that plug windowing toolkits, rendering engines, fonts, audio and video into the framework

**Hardware**

- [ScrapyardIO](https://github.com/ScrapyardIO): the GPIO framework: I2C, SPI, UART, digital pins and PWM behind one API
- [general-purpose-io](https://github.com/general-purpose-io): the GPIO framework's components, as `gpio/*` packages
- [microscrap](https://github.com/microscrap): adapters that connect the GPIO framework to real hardware
- [DeptOfScrapyardRobotics](https://github.com/DeptOfScrapyardRobotics): chip drivers for displays, sensors, inputs and LEDs

**AI**

- [superconductor-mcp](https://github.com/superconductor-mcp): Model Context Protocol servers and clients for Venusian applications
- [superconductor-fabricate](https://github.com/superconductor-fabricate): Superconductor's components, one read-only repository each

**Native extensions**

- [php-io-extensions](https://github.com/php-io-extensions): PHP extensions that bind C libraries and kernel interfaces 1:1, usable with or without the framework

**Applications**

- [venusian-scrapyard-presents](https://github.com/venusian-scrapyard-presents): applications built with all of the above: Stargazer, Tetriminos and MCP Inspector

Documentation for all of it is at [venusian.projectsaturnstudios.com/docs](https://venusian.projectsaturnstudios.com/docs).
