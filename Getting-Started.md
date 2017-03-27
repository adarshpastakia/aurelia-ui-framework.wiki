##### `src/main.ts`

```ts
...
import {UIConfig} from "aurelia-ui-framework";

export function configure(aurelia) {
  aurelia.use
    .standardConfiguration()
    .plugin('aurelia-validation')
    .plugin('aurelia-ui-virtualization')
    .plugin('aurelia-ui-framework', (config: UIConfig) => {
      config
        .title('App Title')
        .subtitle('App Statement')
        .version('0.0.1')
        .appKey('AUAPP')
        .sendAuthHeader(true)
        .apiHeaders({ name: value }),
        .apiUrl('https://api.domain.com/api');

      if (environment.debug)
        config.apiUrl('https://api-staging.domain.com/api');
    })
    .feature('resources');

  ...
}
```

---

##### `src/app.html`

```html
<ui-viewport appready.trigger="fn($event)">
  <ui-app-header>
    <!-- Menu Drawer Toggle -->
    <ui-drawer-toggle drawer.bind="menuDrawer"></ui-drawer-toggle>

    <!-- App Header Title -->
    <ui-app-title src="app logo" class="">
      <h6>
        <span>${app.constants.Title}</span>
        <small>${app.constants.Subtitle}</small>
      </h6>
      <ui-filler></ui-filler>

      <!-- Header right-side options -->
    </ui-app-title>
  </ui-app-header>

  <!-- Side Menu Drawer -->
  <ui-drawer ref="menuDrawer"></ui-drawer>

  <!-- Aurelia Route Container -->
  <ui-router-view></ui-router-view>

  <!-- App Footer -->
  <ui-app-footer>
    <small>Version ${app.constants.Version}</small>
    <small>Copyright ©</small>
  </ui-app-footer>
</ui-viewport>
```


##### `src/app.ts`
```ts
import {autoinject} from "aurelia-framework";
import {Router} from "aurelia-router";
import {UIApplication, AuthInterceptor} from "aurelia-ui-framework";

@autoinject()
export class App {
  router: Router;
  constants = UIConstants;
  configureRouter(config, router: Router) {
    this.router = router;
    config.title = UIConstants.Title;
    config.addPipelineStep('authorize', AuthInterceptor);
    config.map([]);
  }

  constructor(public app:UIApplication) { }
}
```
