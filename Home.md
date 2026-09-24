# ![Logo](https://github.com/DaveL17/Multitool/wiki/img/img_multitool_logo.png)
# ![shield](https://img.shields.io/github/release/DaveL17/Multitool.svg) ![indigo-version](https://img.shields.io/badge/Indigo-2023.2+-blueviolet.svg) ![python-version](https://img.shields.io/badge/Python-3-darkgreen.svg)

An eclectic set of tools and reports for the Indigo Smart Home Software platform.

#### Usage
The Multitool Plugin provides access to an eclectic array of tools to do such things as print server status
information to the log, or "Object Dictionary" which prints information about the selected object (action, device, etc.)

When installed, the plugin doesn't use any Indigo system resources unless called upon by the user. The plugin may
require access to the Internet depending on the tool used; however, most functions of the plugin don't require it.
The plugin's own shipped dependencies are limited to `lorem` (used by the Lorem Ipsum tool), which Indigo installs
automatically. python-dotenv is a development/testing-only dependency used by the plugin's test suite — it is not
installed with the plugin and has no effect on regular use.
