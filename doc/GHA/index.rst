.. _GHA:

Overview
########

The Sphinx domain ``ghactions`` documents **GitHub Actions workflows** - above all reusable workflows, whose inputs,
outputs and secrets are the interface a caller uses. What the workflow file states - an input's type, whether it is
required, its default - is read from the file with :mod:`pyTooling.GitHub.WorkflowFile`, so a page doesn't copy it and
can't drift from it. What the file can't say stays hand-written, as the content of a directive.

The domain is the Sphinx extension :mod:`pyTooling.GitHub.Sphinx`. It builds on
`pyTooling.Sphinx <https://pyTooling.github.io/pyTooling.Sphinx/Extension.html>`__, which it sets up itself, and is
installed with the extra ``sphinx``: ``pyTooling.GitHub[sphinx]``.

.. code-block:: Python

   # doc/conf.py
   extensions = [
     ...,
     "pyTooling.GitHub.Sphinx",
   ]

The domain's directives are described on three pages:

:ref:`GHA/Workflow`
  |rarr| ``ghactions:workflow`` and the entries of its inputs, outputs and secrets, and the roles referring to them.
:ref:`GHA/Summaries`
  |rarr| Tables, the interface, the dependencies and YAML excerpts of a workflow.
:ref:`VIS/PipelineGraph`
  |rarr| ``ghactions:pipeline-graph`` draws a workflow's jobs and their ``needs``.

.. contents:: Contents of this page
   :local:
   :depth: 1


.. _GHA/Config:

Configuration
*************

.. code-block:: Python

   # doc/conf.py
   ghactions_repository =         "pyTooling/Actions"      # the documented repository
   ghactions_workflow_directory = "../.github/workflows"   # relative to the Sphinx source directory
   ghactions_ref =                "r8"                     # the ref the documentation describes

.. confval:: ghactions_workflow_directory

   The directory holding the workflow files, relative to the Sphinx source directory. A ``ghactions:workflow`` without
   ``:file:`` reads ``<name>.yml`` from it. Default: ``None``.

.. confval:: ghactions_repository

   The documented repository, as ``owner/repo``. A job calling ``owner/repo/.github/workflows/X.yml@<ref>`` is resolved
   to ``X.yml`` in :confval:`ghactions_workflow_directory`, whatever the ref. Default: ``None``.

.. confval:: ghactions_ref

   The ref - a branch or tag - of the documented repository the documentation describes, as ``r8``. A job calling a
   workflow of the documented repository at another ref is a warning. ``None`` checks nothing. Default: ``None``.

.. confval:: ghactions_server

   The URL of the GitHub server the links of :rst:dir:`ghactions:yaml`, :rst:dir:`ghactions:interface` and
   :rst:dir:`ghactions:dependencies` point to: ``https://github.com``, or a GitHub Enterprise Server's, as
   ``https://github.example.com``. Default: ``"https://github.com"``.

.. confval:: ghactions_label_prefix

   The root of the ``:ref:`` labels the directives register besides their targets - see
   :ref:`GHA/Labels`. ``None`` registers none. Default: ``"JOBTMPL"``.


.. _GHA/Labels:

Labels of Existing Pages
************************

Besides its target, each directive registers the ``:ref:`` label a page would have declared by hand, so existing
references keep working when a page is converted - :confval:`ghactions_label_prefix` is their root:

.. code-block:: text

   JOBTMPL/Parameters                          .. ghactions:workflow:: Parameters
   JOBTMPL/Parameters/Input/package_name       .. ghactions:input:: package_name
   JOBTMPL/Parameters/Output/python_jobs       .. ghactions:output:: python_jobs
   JOBTMPL/PublishOnPyPI/Secret/PYPI_TOKEN     .. ghactions:secret:: PYPI_TOKEN

A parameter's section carries the anchor of its label, and the anchor docutils derives from its title, so a link into
the hand-written page lands on the same entry. A label still declared by hand next to the directive is a duplicate.


.. _GHA/Warnings:

Warnings
********

The page and the workflow file are compared while the page is read. A difference is a warning of type
``ghactions.drift``, so ``-W`` fails the build, and ``suppress_warnings = ["ghactions.drift"]`` silences it. Where the
problem is in the file, the warning names the place in the file, as ``Package.yml:8``.

* An input is required and has a default, which is never used - named in the workflow file.
* A ``ghactions:input``, ``ghactions:output`` or ``ghactions:secret`` names a parameter the workflow doesn't have.
* A hand-written *Type*, *Required* or *Default Value* of an input or a secret repeats a fact of the workflow file.
  It is not shown; the file's value is.
* An input has no entry in the document - neither a ``ghactions:input`` nor a ``ghactions:autoinputs`` - reported at the
  ``ghactions:workflow`` when the whole document was read.
* A ``ghactions:yaml`` names a job the workflow doesn't have, or a section the workflow has nothing in.

A workflow file that can't be found or read is a warning of type ``ghactions.workflow``, as is a ``ghactions:input`` or
a summary directive without a preceding ``ghactions:workflow``.


.. _GHA/API:

Extending the Domain
********************

A directive of another module reaches the domain with ``self.env.get_domain("ghactions")``, a
:class:`~pyTooling.GitHub.Sphinx.GitHubActionsDomain`:

* :meth:`~pyTooling.GitHub.Sphinx.GitHubActionsDomain.GetCurrentWorkflow` returns the model of
  the document's current workflow, a :class:`pyTooling.GitHub.WorkflowFile.Workflow`;
* :attr:`~pyTooling.GitHub.Sphinx.GitHubActionsDomain.Resolver` reads the workflows a job calls,
  every file once;
* :meth:`~pyTooling.GitHub.Sphinx.GitHubActionsDomain.ResolveWorkflow` says where a workflow is
  documented;
* :meth:`ParameterDirective.CreateEntry <pyTooling.GitHub.Sphinx.ParameterDirective.CreateEntry>`
  creates a parameter's entry and registers it, as ``ghactions:autoinputs`` does.

A directive is added to the domain with
:meth:`Sphinx.add_directive_to_domain <sphinx.application.Sphinx.add_directive_to_domain>`.


.. _GHA/Competitors:

Competing Solutions
*******************

.. _GHA/Competitors/sphinx-gha:

sphinx-gha
==========

Source: `sphinx-gha <https://sphinx-gha.readthedocs.io/>`__, on PyPI as :pypi:`sphinx-gha`. Version 1.0.1, compared in
January 2027.

.. rubric:: Disadvantages

* The directive of a single input, output or secret doesn't read the file. So an entry written by hand repeats the type
  and the default, and isn't compared with the file.
* The values of its usage example are written into the YAML file, as keys prefixed with ``x-``.
* It has no table of the parameters, no graph of the jobs, and no summary of a workflow's permissions or dependencies.

.. rubric:: Standoff

* It reads the inputs, outputs and secrets of a workflow, with their types and defaults, from the file.
* Workflows and their parameters are referred to by roles.

.. rubric:: Advantages

* It documents actions too - the inputs, outputs and environment variables of an :file:`action.yml` -, and marks a
  deprecated input.
* It writes a usage example, with the tag, the branch or the commit of the repository as ref.
* A description in the file can be Markdown.
* It runs on Python 3.10 and Sphinx 7.4 or newer.


.. _GHA/Competitors/github-actions-docs:

github-actions-docs
===================

Source: :gh:`github-actions-docs <rzjfr/github-actions-docs>`, on PyPI as :pypi:`github-actions-docs`. Version 0.2.4,
compared in January 2027.

.. rubric:: Disadvantages

* It is a command line program writing Markdown - a :file:`README.md` next to an action, and for the reusable workflows
  below :file:`.github/workflows` -, not a part of a Sphinx build.
* An input without the key ``required`` is listed as required, while it's optional for GitHub.
* It requires ``ruamel.yaml <= 0.18.0``, while this package requires ``ruamel.yaml ~= 0.19.1``. So both can't be
  installed in the same environment.

.. rubric:: Standoff

* It reads the inputs, outputs and secrets of a reusable workflow from the file, and writes them as tables.
* Text written by hand is kept beside the generated one.

.. rubric:: Advantages

* The :file:`README.md` is rendered by GitHub itself, next to the action.
* It documents actions, too.
* It writes a usage example.
* It runs as a pre-commit hook, which fails if the documentation is outdated.
