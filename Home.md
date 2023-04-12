# Model Viewer (fork) Developer Documentation

## ⚙️ How to run development environment

In the root, run `npm install` and then build all project files with `npm run build`.

After this, run `rpm run serve` and open `localhost:8080`.

The example pages can be found at [http://localhost:8080/packages/modelviewer.dev](http://localhost:8080/packages/modelviewer.dev).

## ✨ How to add new features

### Code

You can keep the server running, but as there is no hot reloading, you have to build the project after every change you wish to test. Luckily, you don't have to build the entire monorepo.

You will be working in:

📁 _packages/modelviewer_

Model Viewer works with mixins – a nifty way of adding new features on top of each other, each inheriting the functions of the former, and the base properties and methods.

Mixins are loaded and inserted in `_packages/modelviewer/src/model-viewer_`. Features are grouped and housed in `_packages/modelviewer/src/features`

Run `nom run build` inside this package to update the dev server.

### Documentation and Example Pages

To be able to play with your feature, you need to create an example page. Those are housed under:

📁 _packages/modelviewer.dev/examples_

Create a new entry in `modelviewer.dev/data/examples.json` to access your new page via the sidebar. `htmlName` refers to the HTML file, `htmlId` refers to the ID of the demo element on the web page.

Docs are generated from `modelviewer.dev/data/docs.json`. Just like in examples.json, `htmlName` refers to the HTML page.

And lastly, make sure there's a `<div id="{FEATURENAME}-docs"></div>` element in `modelviewer.dev/docs/index.html`
