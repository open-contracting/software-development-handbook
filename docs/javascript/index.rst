JavaScript and TypeScript
=========================

.. note::

   Don't use `CoffeeScript <https://coffeescript.org>`__. Unless the repository is a fork, use `Decaffeinate <https://decaffeinate-project.org>`__ to convert CoffeeScript to ECMAScript.

.. _javascript-license:

License
-------

Use the `MIT license <https://choosealicense.com/licenses/mit/>`__.

Version
-------

ECMAScript
~~~~~~~~~~

Write modern JavaScript. If needed, use a :ref:`bundler<javascript-preferences>` to transpile code for older browsers.

.. dropdown:: Modernizing legacy code

   Use `lebab <https://github.com/lebab/lebab>`__, but be aware of its `bugs <https://github.com/lebab/lebab#unsafe-transforms>`__. There is a lebab `plugin <https://packagecontrol.io/packages/lebab>`__ for `Sublime Text <https://www.sublimetext.com>`__. Use these preferences (*Preferences* > *Package Settings* > *Lebab* > *Settings - User*):

   .. code-block:: json

      {
        "transforms": [
          "arrow",
          "arrow-return",
          "let",
          "for-of",
          "for-each",
          "arg-rest",
          "arg-spread",
          "obj-method",
          "obj-shorthand",
          "no-strict",
          "exponent",
          "class",
          "commonjs",
          "template",
          "default-param",
          "includes"
        ]
      }

Node
~~~~

Applications are written for the latest LTS version of Node. Packages are written for non-end-of-life versions (`see the status of Node versions <https://endoflife.date/nodejs>`__).

To upgrade Node, change the ``node-version`` key in GitHub Actions workflows and the ``node`` (or ``nikolaik/python-nodejs``) image in Dockerfiles. Check the relevant `changelog <https://github.com/nodejs/node/blob/main/CHANGELOG.md>`__ for breaking changes.

.. _javascript-preferences:

Preferences
-----------

Use plain JavasScript:

-  Do not use `lodash <https://lodash.com>`__ or `underscore <https://underscorejs.org>`__.
-  Do not use `axios <https://axios.rest>`__. Use the `Fetch API <https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API>`__.
-  Do not use jQuery, unless existing functionality depends on jQuery plugins. To replace jQuery, refer to `You Might Not Need jQuery <https://youmightnotneedjquery.com>`__.

Package manager
  `pnpm <https://pnpm.io>`__, for its built-in supply-chain protections (`dependency cooldown <https://pnpm.io/settings/dependency-resolution#minimumreleaseage>`__, `trust policy <https://pnpm.io/settings/dependency-resolution#trustpolicy>`__, `build scripts blocked by default <https://pnpm.io/global-packages#build-script-approval>`__) and its improved `node_modules structure <https://pnpm.io/symlinked-node-modules-structure>`__. Do not use `npm <https://docs.npmjs.com>`__ or `yarn <https://yarnpkg.com>`__.
UI framework
  `Vue <https://vuejs.org>`__ or `React <https://react.dev>`__. That said, do not use frameworks for simple interfaces.
Bundler
  `esbuild <https://esbuild.github.io>`__ to bundle assets for a server-rendered application (e.g. assets referenced by ``script`` tags in Django templates) or for an npm package. `Vite <https://vite.dev>`__ for a single-page application.
Sass
  `sass <https://github.com/sass/dart-sass>`__ (dart-sass). Do not use `node-sass <https://github.com/sass/node-sass#node-sass>`__, which is deprecated.
Formatter
  `Biome <https://biomejs.dev>`__. Do not use `Prettier <https://prettier.io>`__.
Linter
  `Biome <https://biomejs.dev>`__. Do not use `ESLint <https://eslint.org>`__.

Requirements
------------

Set the pnpm version in the `packageManager <https://github.com/nodejs/corepack#when-authoring-packages>`__ property of ``package.json``.

List outdated dependencies:

.. code-block:: bash

   pnpm outdated

Upgrade outdated dependencies:

.. code-block:: bash

   pnpm update

Upgrade Vue dependencies:

.. code-block:: bash

   vue upgrade --next

.. _javascript-supply-chain:

Supply chain
~~~~~~~~~~~~

To protect against supply chain attacks, set in ``pnpm-workspace.yaml``:

.. code-block:: yaml

   minimumReleaseAge: 10080
   trustPolicy: no-downgrade

If ``pnpm install`` reports a trust downgrade for a package, find the package that depends on it (``pnpm why REPORTED-PACKAGE``), and upgrade or downgrade that package to a version whose dependencies have provenance.

Otherwise, exclude the reported package from the trust policy, by name (not version) and with a comment, only if all of these are true:

-  A major organization publishes it.
-  Its recent versions all lack provenance, because of how it's published (not a one-time lapse).
-  Upgrading or downgrading the package that depends on it doesn't avoid the problem, or isn't practical.

For example, Google publishes ``chromium-bidi``, which ``puppeteer`` 25 depends on, from Chromium's infrastructure, without provenance:

.. code-block:: yaml

   trustPolicyExclude:
     - chromium-bidi # Published from Chromium, without provenance

By default, pnpm enables ``minimumReleaseAge`` (1 day) and ``blockExoticSubdeps`` (prevents transitive dependencies from using git or tarballs).

Vulnerabilities
~~~~~~~~~~~~~~~

.. admonition:: Dependabot alerts

   If the Dependabot alert is for a build dependency (like ``node-sass``) or a test dependency (like ``mocha``), you can dismiss it with "Risk is tolerable for this project". The npm ecosystem has `false positives <https://overreacted.io/npm-audit-broken-by-design/>`__.

To check for vulnerable dependencies:

.. code-block:: bash

   pnpm audit --prod

.. note::

   ``pnpm audit`` (without ``--prod``) has `false positives <https://overreacted.io/npm-audit-broken-by-design/>`__ (`Vue example <https://github.com/vuejs/vue-cli/issues/6686>`__).

To upgrade vulnerable dependencies:

.. code-block:: bash

   pnpm audit --fix update

This updates the lockfile to non-vulnerable versions, where the dependency ranges allow it. Check each package's changelog before committing.

Where the dependency ranges don't allow it, ``pnpm audit --fix override`` can add ``overrides`` to ``package.json`` to force non-vulnerable versions, instead.

Linting
~~~~~~~

Use `knip <https://knip.dev>`__ to find unused files, dependencies and exports. Install it as a development dependency, configure it in a ``knip.jsonc`` file, and keep it up-to-date with :ref:`dependabot`:

.. code-block:: yaml
   :caption: .github/dependabot.yml

     - package-ecosystem: "npm"
       directories:
         - "/"
         - "**/*"
       schedule:
         interval: "yearly"
       allow:
         - dependency-name: "knip"
       cooldown:
         default-days: 7

:ref:`javascript-ci` runs knip if you reuse the ``js`` workflow.

Code style
----------

package.json
~~~~~~~~~~~~

-  Do not set the `scripts <https://docs.npmjs.com/cli/v11/using-npm/scripts>`__ property. Instead, document the full commands in the readme, to reduce indirection and obfuscation.

.. _biome:

Biome
~~~~~

.. seealso:: `Biome configuration reference <https://biomejs.dev/reference/configuration/>`__

Check and style `many languages <https://biomejs.dev/internals/language-support/>`__ using `Biome <https://biomejs.dev>`__. For example:

.. code-block:: json
   :caption: biome.json

   {
     "vcs": {
       "enabled": true,
       "clientKind": "git",
       "useIgnoreFile": true,
       "defaultBranch": "main"
     },
     "formatter": {
       "indentStyle": "space",
       "lineWidth": 119
     }
   }

By default, Biome runs the formatter, linter (with recommended preset) and assist (with recommended actions).

Skip formatting of generated files and OCDS schema:


.. code-block:: json
   :emphasize-lines: 4

     "formatter": {
       "indentStyle": "space",
       "lineWidth": 119,
       "includes": ["**", "!path/pattern"]
     },

Skip vendored files and mis-parsed files, like Django and Jinja templates that use ``{% … %}`` tags:

.. code-block:: json

     "files": {
       "includes": ["**", "!path/pattern"]
     }

Run Biome with :ref:`pre-commit<linting-pre-commit>`:

.. code-block:: yaml
   :caption: .pre-commit-config.yaml

   repos:
     - repo: https://github.com/biomejs/pre-commit
       rev: v2.5.2
       hooks:
         - id: biome-check

.. _esbuild:

build.js
~~~~~~~~

Configure esbuild in a ``build.js`` file (or ``build.mjs``, if ``package.json`` doesn't set ``"type": "module"``).

.. code-block:: javascript
   :caption: build.js

   import autoprefixer from "autoprefixer";
   import browserslist from "browserslist";
   import * as esbuild from "esbuild";
   import { esbuildPluginBrowserslist } from "esbuild-plugin-browserslist";
   import { sassPlugin } from "esbuild-sass-plugin";
   import postcss from "postcss";

   const production = process.env.NODE_ENV === "production";

   const options = {
       entryPoints: { // edit as needed
           main: "src/scss/main.scss",
           script: "src/js/main.js",
       },
       bundle: true,
       outdir: "core/static",
       minify: production,
       sourcemap: !production,
       legalComments: "linked",
       logLevel: "info",
       // any other options
       plugins: [
           esbuildPluginBrowserslist(browserslist(), { printUnknownTargets: false }),
           sassPlugin({
               async transform(source) {
                   const { css } = await postcss([autoprefixer]).process(source, { from: undefined });
                   return css;
               },
           }),
       ],
   };

   if (process.argv.includes("--watch")) {
       const context = await esbuild.context(options);
       await context.watch();
       console.log("Watching for changes …");
   } else {
       await esbuild.build(options);
   }

`esbuild-plugin-browserslist <https://www.npmjs.com/package/esbuild-plugin-browserslist>`__ sets esbuild's `target <https://esbuild.github.io/api/#target>`__ from `browserslist <https://github.com/browserslist/browserslist>`__'s `defaults <https://browsersl.ist/#q=defaults>`__ query, so that esbuild transpiles any JavaScript syntax that those browsers don't support.

Compile Sass with `esbuild-sass-plugin <https://github.com/glromeo/esbuild-sass-plugin>`__, adding vendor prefixes with `Autoprefixer <https://github.com/postcss/autoprefixer>`__ (via `PostCSS <https://postcss.org>`__).

Set ``NODE_ENV=production`` in Dockerfiles so that esbuild minifies bundles and omits sourcemaps.

With ``bundle: true``, esbuild resolves each ``url()`` in Sass, to copy and content-hash it. However:

-  An asset from a dependency may not resolve; for example, the dependency points ``url()`` to a path that isn't built yet. If so, configure your application to build and serve that file (for example, add it to Django's ``STATICFILES_DIRS``), and mark the path as ``external``:

   .. code-block:: javascript

      external: ["/static/*"],

-  If a file is used outside Sass (like images in HTML templates), configure as above.
-  If a file is exclusive to Sass, point ``url()`` to its source file with a relative path. If the file is a font or image, map its extension to the ``file`` loader, because esbuild assigns no loader to fonts or images by default:

   .. code-block:: javascript

      loader: {
         ".woff2": "file",
         ".otf": "file",
      },

Vue
~~~

-  When navigating between "pages", respect native browser behaviors (open in new tab, etc.) by using an ``<a>`` link or ``<router-link>``.

.. _javascript-ci:

Continuous integration
----------------------

.. important::

   In GitHub workflows, install project dependencies safely with:

   .. code-block:: yaml

      - run: pnpm install --frozen-lockfile --ignore-scripts

Create a ``.github/workflows/js.yml`` file. In most cases, you can reuse the `js <https://github.com/open-contracting/.github/blob/main/.github/workflows/js.yml>`__ workflow, like:

.. code-block:: yaml

   name: Lint JavaScript
   on:
     push:
       branches: [main]
     pull_request:
   jobs:
     lint:
       uses: open-contracting/.github/.github/workflows/js.yml@main
       permissions:
         contents: read

If you don't use this workflow, and the project uses npm, include this step:

.. code-block:: yaml

   - run: npx lockfile-lint --path package-lock.json --type npm --allowed-hosts npm --validate-https

Reference
---------

-  `MDN Web Docs <https://developer.mozilla.org/en-US/>`__
-  `Can I use... <https://caniuse.com/>`__
