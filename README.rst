========
Overview
========

.. start-badges

Documentation
  |docs|

Package
   | |version| |wheel| |supported-versions|
   | |supported-implementations| |commits-since|

.. |docs| image:: https://readthedocs.org/projects/oemof-tools/badge/?style=flat
    :target: https://readthedocs.org/projects/oemof-tools
    :alt: Documentation Status

.. |version| image:: https://img.shields.io/pypi/v/oemof.tools.svg
    :alt: PyPI Package latest release
    :target: https://pypi.org/project/oemof.tools

.. |wheel| image:: https://img.shields.io/pypi/wheel/oemof.tools.svg
    :alt: PyPI Wheel
    :target: https://pypi.org/project/oemof.tools

.. |supported-versions| image:: https://img.shields.io/pypi/pyversions/oemof.tools.svg
    :alt: Supported versions
    :target: https://pypi.org/project/oemof.tools

.. |supported-implementations| image:: https://img.shields.io/pypi/implementation/oemof.tools.svg
    :alt: Supported implementations
    :target: https://pypi.org/project/oemof.tools

.. |commits-since| image:: https://img.shields.io/github/commits-since/oemof/oemof-tools/v0.4.2/dev
    :alt: Commits since latest release
    :target: https://github.com/oemof/oemof-tools/compare/v0.4.2..dev


.. end-badges

Tiny tools used mainly for the development of oemof packages.

* Free software: MIT license

Installation
============

::

    pip install oemof.tools

You can also install the in-development version with::

    pip install https://github.com/oemof/oemof-tools/archive/dev.zip


Documentation
=============


https://oemof-tools.readthedocs.io/


Development
===========

To run the all tests run::

    tox

Note, to combine the coverage data from all the tox environments run:

.. list-table::
    :widths: 10 90
    :stub-columns: 1

    - - Windows
      - ::

            set PYTEST_ADDOPTS=--cov-append
            tox

    - - Other
      - ::

            PYTEST_ADDOPTS=--cov-append tox

