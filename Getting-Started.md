# Getting Started

## Webpack application features

Webpack is a powerful tool that is used in Wonton Plate as both a bundler and a JS library (require, lazy loading...).
One of its usage trade-off is that your application becomes tightly coupled to it.

### Bundling / Chunking

Webpack is used here for bundling all our application into 2 packages:
 * A vendor one, supposedly not changing often
 * An application one, regrouping all the actual application code
  
This is the minimum setup but this could be optimized further. Plus, some of the other elements directly fetched from CDNs, such as the FontAwesome icons, could also benefit from a bit of bundle rethinking.  

There are three Webpack setups, 2 and 3 extend the common one:
 1. [Common](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.common.js)
   * Bundling / chunking definitions
   * Loaders definitions
   * Index.html generation from [template](https://github.com/LamSonFei/wonton-plate/blob/master/src/index.html) + generated bundles
   * PWA setup
   * Roots for the modules - this allows the shortening of imports paths
   * Static assets copying
 2. [Development](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.dev.js)
   * Development server
   * Source map
   * Hot module replacement
 3. [Production](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.prod.js)
   * Tree shaking
   * Final bundle analysis
 4. [Test](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.test.js)
   * Roots for the modules
   * Node.js test context setup
  
### Code splitting with loaders

Webpack is _unfortunately_ used quite intensively in the application code, especially through loaders.
These loaders allow the import of HTML and/or CSS code in the Web Components definitions written in Javascript.

For instance, this allows the import of CSS styling like this:
```
import './styles.css';
```
Or the retrieval of an HTML string:
```
import tpl from './template.html'
```
To import a CSS file as a string, the raw loader needs to be called explicitly:
```
import css from '!!raw-loader!./styles.css';
```
The last one is particularly useful when using Shadow DOM and the style needs to be injected in the HTML template. 

Finally, Webpack allows for dynamic imports on all browsers:
```
import('some.js').then(module => { ... });
```
On a side note, to support this kind of imports:
```
import 'some.js';
```
You need to add this line in the [package.json](https://github.com/LamSonFei/wonton-plate/blob/master/package.json) file:
```
"sideEffects": true,
```

### PWA

Progressive Web App capabilities can be directly coded but Webpack helps generating all the needed files.
All the configuration for PWA is inside the [Common](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.common.js) configuration.
A piece of code is also needed in the [index.js](https://github.com/LamSonFei/wonton-plate/blob/master/src/index.js) file:
```
if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
        navigator.serviceWorker.register('/service-worker.js').then(registration => {
            log.info('SW registered: ', registration);
        }).catch(registrationError => {
            log.warn('SW registration failed: ', registrationError);
        });
    });
}
```
  
### Static assets

Static assets, such as images we would like progressively rendered, are copied over to the bundle target folder by Webpack. The Copy Plugin configuration is in the [Common](https://github.com/LamSonFei/wonton-plate/blob/master/webpack.common.js) file.


## External libraries

The application template and demo uses some libraries for specific purposes.

### RxJS

[RxJS](https://rxjs-dev.firebaseapp.com/) is used for the reactive parts. It can be replaced or completely removed depending on the programmer's needs.
I find it very convenient to create local data stores, broadcasting changes to the whole application, with the [BehaviorSubject](https://rxjs-dev.firebaseapp.com/guide/subject#behaviorsubject).
The operations you can use on the streams out-of-the-box are very convenient and not really showcased in the Wonton application template.

Nevertheless, the i18n module and the stores implementations currently rely on this library for broadcasting events.

### Lodash

[Lodash](https://lodash.com/) is used here for straightforward data manipulation: [get](https://lodash.com/docs/4.17.11#get), [set](https://lodash.com/docs/4.17.11#set) and [cloneDeep](https://lodash.com/docs/4.17.11#cloneDeep). These are the three powerful utilities I wish were already available in ES these days.

### Google Firebase - Firestore

[Firebase](https://firebase.google.com/) is only used by the demo to showcase a bit of "real-life" use case.
The dependency can be removed with a Thanos finger snap.
The demo showcases Firebase authentication, CRUD [Firestore](https://firebase.google.com/docs/firestore/) operations and real-time updates.
The integration is far from perfect though, as it is only meant for the purpose of a demo.

## Application structure

The front-end application template has a unique entry point which is the [index.js](https://github.com/LamSonFei/wonton-plate/blob/master/src/index.js) file.
It resolves the initial imports and this is where you can prefetch resources.

### Components
Components are stateless UI parts whose instances are used to compose widgets and pages.

### Widgets
Widgets are units of display in a page that solve a business issue. They usually aren't stateless as they deliver business value, thus connecting to business data or running business operations.

### Pages
Pages are aggregations of native elements, components and/or widgets that can be accessed through certain routes.
See the [Routing](#Routing) section for more details.

## Mixins
### Why?
Mixins allow us to use composition of features to enhance our components.
Instead of extending from base components which can support all technical aspects by default, such as i18n, we can keep it lightweight by only adding what we need.

### How?
Let us look at the class definition of a simple custom element extending an HTMLElement.
```
class TestComponent extends HTMLElement { ... }
```
If we want to listen to i18n events, we can add the i18n mixin without even touching the "Wonton" mixin which is used throughout the template.
```
class TestInternationalizedComponent extends mix(HTMLElement).with(I18nMixin) {
    i18nFilesPath() {
        return 'someDirectoryContainingMyFiles';
    }
    localeChangedCallback() {
        alert('Locale bundle updated!')
    }
}
```
This allows more flexibility writing components, not forcing us to reuse a whole parent component boilerplate if we do not want to.

## Wonton Template
### Code structure
Frameworks like Polymer propose ways of simplifying the code base to write Custom Elements.
The "Wonton Template" aims for the same.
You do not extend a WontonComponent to achieve this but you can use the WontonMixin and voilà!
Here is how to code your component with a bit more comfort:
```
class MyComponent extends mix(HTMLElement).with(WontonMixin) {
    // Wonton config
    static componentName() {
        return 'my-component';
    }
    useShadowDOM() {
        return false; // default
    }
    template() {
        return '<span class="my-component-text">Hello!</span>';
    }
    references() {
        return {
            'textContainer': '.my-component-text'
        }
    }
    listeners() {
        return {
            'textContainer': {
                'click': () => alert(this.text || 'Hello!')
            }
        }
    }
    propertiesAttributes() {
        return ['text'];
    }
    // Lifecycle
    static get observedAttributes() {
        return ['text'];
    }
    attributeChangedCallback(name, oldValue, newValue) {
        super.attributeChangedCallback(name, oldValue, newValue);
        if (!this.isRendered || oldValue === newValue) return;
        this.getRef('textContainer').textContent = newValue;
    }
}
customElements.define(MyComponent.componentName(), MyComponent);
```
The Wonton configuration provides help for the following:
* Functional rendering through template()
* Children registry through getRef('childIdentifier')
* Usage of Shadow DOM not affecting the getRef utility
* Convenient events listeners management through connected/disconnected callbacks under the hood
* Properties that are mapped to Element attributes with propertiesAttributes()

Of course it does not replace observedAttributes, connectedCallback, disconnectedCallback or attributeChangedCallback.
But since it makes use of connectedCallback / disconnectedCallback, it is good practice to call super.(dis)connectedCallback() when you override them.


### Element rendering and styling
### Shadow DOM and references
### Listeners lifecycle

## Log
### Service
### Level setting

## Internationalization
### Service
### Mixin

## Routing
### Service
### Link

## Browser detection
### Mixin
### NOT FOR FEATURES DETECTION

## Stores
### Simple store
### Local storage store

## Testing
### Mocha / Chai
### Karma / Chrome