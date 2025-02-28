# Model Viewer (fork) Developer Documentation

## 🎪 Playground

Read the docs and play here [https://london-dynamics.github.io/model-viewer](https://london-dynamics.github.io/model-viewer)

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

Mixins are loaded and inserted in `packages/modelviewer/src/model-viewer`. Features are grouped and housed in `packages/modelviewer/src/features`

Run `nom run build` inside this package to update the dev server.

**Example:**

1) Inside `packages/modelviewer/src/features`, name each mixin with ld- as prefix, i.e. "ld-camera", "ld-lights", "ld-transforms"
2) Load each mixin inside `packages/modelviewer/src/model-viewer.ts`:

```javascript
export const ModelViewerElement =
    LDLightsMixin(LDCameraMixin(LDTransformsMixin(AnnotationMixin(SceneGraphMixin(StagingMixin(EnvironmentMixin(ControlsMixin(
        ARMixin(LoadingMixin(AnimationMixin(ModelViewerElementBase)))))))))));
```

### Documentation and Example Pages

To be able to play with your feature, you need to create an example page. Those are housed under:

📁 _packages/modelviewer.dev/examples_

Create a new entry in `modelviewer.dev/data/examples.json` to access your new page via the sidebar. `htmlName` refers to the HTML file, `htmlId` refers to the ID of the demo element on the web page.

Docs are generated from `modelviewer.dev/data/docs.json`. Just like in examples.json, `htmlName` refers to the HTML page.

And lastly, make sure there's a `<div id="{FEATURENAME}-docs"></div>` element in `modelviewer.dev/docs/index.html`

## ⬆️ How to upgrade to a newer version of model-viewer

Unfortunately, GitHub cannot automatically update this fork without merge conflicts, so we have to do this by hand.

> "I usually just retrieve the latest version of the main branch, then manually move the LD mixin files and update the example files according to the wiki."
> _– Adrian von Gegerfelt_

Make sure these files exist and are updated after fetching the latest version of `<model-viewer>`:

* `/packages/model-viewer/src/features/ld-*`
* `/packages/model-viewer/src/model-viewer.ts`
* `/packages/modelviewer.dev/examples/ld-*`
* `/packages/modelviewer.dev/data/examples.json`
* `/packages/modelviewer.dev/data/docs.json`
* `/packages/modelviewer/package.json` _just make sure **name** and **version** are correct_
* `.github/workflows/release-package.yml`

### Source Hacks

These code modifications need to stay in:

* `packages/model-viewer/src/three-components/ModelScene.ts:560`
* `packages/model-viewer/src/three-components/SmoothControls.ts:294` and `:296`
* `packages/model-viewer/src/features/controls.ts:78` and `:857` and `:925`