
Menubar and Menu listing

###### Usage

```html
<ui-menu click.trigger="fn($event.detail.id)">
  <ui-menu-section label.bind="string">
    <ui-menu id="" href="" active.bind="bool" disabled.bind="bool" click.trigger="fn()">..</ui-menu>
  </ui-menu-section>
</ui-menu>
```

```html
<ui-menubar click.trigger="fn($event.detail.id)">
  <ui-menu-section label.bind="string">
    <ui-menu id="" href="" active.bind="bool" disabled.bind="bool" click.trigger="fn()">..</ui-menu>
  </ui-menu-section>
</ui-menubar>
```
