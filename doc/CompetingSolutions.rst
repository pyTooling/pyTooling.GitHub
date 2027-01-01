.. _COMPETITORS:

Competing Solutions
###################

Each feature group has competitors solving a part of its task; none of them reads workflow files, action files and
pipeline runs into one model, which a Sphinx domain and the visualizations build on.

Outside Python, :gh:`zizmor <zizmorcore/zizmor>` has typed models of workflows, actions and Dependabot files - the
Rust crate `github-actions-models <https://crates.io/crates/github-actions-models>`__ - and checks a workflow for
security problems, as a template injection or an unpinned action. :gh:`actionlint <rhysd/actionlint>`, written in Go,
checks a file's syntax and expressions, the ``needs`` of its jobs and the inputs of the reusable workflows it calls.
Both are installed from PyPI as command line tools, so a Python program gets their findings, not a model.

A pipeline run becomes a trace by the :gh:`GitHub receiver
<open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/githubreceiver>` of the OpenTelemetry Collector -
fed by GitHub's webhooks, it traces runs as they happen - or by the GitHub Action
:gh:`otel-export-trace-action <inception-health/otel-export-trace-action>`, which exports a finished run to an OTLP
endpoint.


.. _COMPETITORS/Domain:

Workflow Documentation
**********************

.. _COMPETITORS/Domain/sphinx-gha:

sphinx-gha
==========

Source: `sphinx-gha <https://sphinx-gha.readthedocs.io/>`__, on PyPI as
`sphinx-gha <https://pypi.org/project/sphinx-gha/>`__, compared to the :ref:`ghactions domain <GHA>`.

.. rubric:: Disadvantages

* What an action's file can't say - an example, an environment variable - is written into the YAML file, as keys
  prefixed with ``x-``.
* Its documentation names neither a graph of the jobs nor summaries of a workflow's permissions or dependencies.

.. rubric:: Advantages

* It documents actions too - the inputs, outputs and environment variables of an :file:`action.yml` -, and writes a
  usage example.
* It runs on Python 3.10 and Sphinx 7.4 or newer.

.. _COMPETITORS/Domain/github-actions-docs:

github-actions-docs
===================

Source: :gh:`github-actions-docs <rzjfr/github-actions-docs>`, on PyPI as
`github-actions-docs <https://pypi.org/project/github-actions-docs/>`__, compared to the :ref:`ghactions domain <GHA>`.

.. rubric:: Disadvantages

* A command line program writing Markdown - a :file:`README.md` next to an action, and for the reusable workflows
  below :file:`.github/workflows` -, not a part of a Sphinx build.
* It requires ``ruamel.yaml <= 0.18.0``, while this package requires ``ruamel.yaml ~= 0.19.1``.

.. rubric:: Advantages

* The :file:`README.md` is rendered by GitHub itself, next to the action.
