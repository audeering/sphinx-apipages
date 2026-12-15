Changelog
=========

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog`_,
and this project adheres to `Semantic Versioning`_.


Version 0.3.0 (2026-12-15)
--------------------------

* Added: support for Python 3.15
* Changed: mark extension as parallel read safe
* Removed: support for Python 3.10


Version 0.2.0 (2026-04-15)
--------------------------

* Added: support for Python 3.11
* Added: support for Python 3.12
* Added: support for Python 3.13
* Added: support for Python 3.14
* Changed: manage project with ``uv``
* Changed: exclude ``docs/`` folder from the Python package


Version 0.1.3 (2024-01-29)
--------------------------

* Fixed: remove files from API destination folder
  (``docs/api/``)
  that are not listed
  in the API source folder
  (``docs/api-src``)
  before building the docs


Version 0.1.2 (2024-01-10)
--------------------------

* Fixed: taking into account
  ``apipages_hidden_methods``
  config variable


Version 0.1.1 (2024-01-10)
--------------------------

* Added: document all default autosummary templates
* Fixed: handling of custom ``templates_path``
  config entries
  when no templates are provided


Version 0.1.0 (2024-01-10)
--------------------------

* Added: initial release


.. _Keep a Changelog:
    https://keepachangelog.com/en/1.0.0/
.. _Semantic Versioning:
    https://semver.org/spec/v2.0.0.html
