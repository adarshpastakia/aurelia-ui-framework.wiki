# UIPage
---

```
The scrolling page content element can contain one of the following
  ui-content, ui-datagrid, ui-tab-panel
```

###### Usage

* Simple Page
```html
<ui-page page-title="" page-class="">
  <ui-content scroll padded> ... </ui-content>
</ui-page>
```


* Page with Toolbars
```html
<ui-page page-title="" page-class="">
  <ui-section column-layout>
    <ui-content padded> <!-- Auto height content --> </ui-content>

    <ui-content scroll padded> ... </ui-content>

    <ui-toolbar> ... </ui-toolbar>
  </ui-section>
</ui-page>
```


* Page with Sidebar
```html
<ui-page page-title="" page-class="">
  <ui-section row-layout>

    <ui-sidebar position="start" padded scroll> ... </ui-sidebar>

    <ui-content scroll padded> ... </ui-content>

  </ui-section>
</ui-page>
```

* Page with Complex Layout
```html
<ui-page page-title="" page-class="">
  <ui-section row-layout>

    <ui-sidebar position="start" padded scroll> ... </ui-sidebar>

    <ui-section column-layout>
      <ui-content padded> <!-- Auto height content --> </ui-content>

      <ui-content scroll padded> ... </ui-content>

      <ui-toolbar> ... </ui-toolbar>
    </ui-section>

  </ui-section>
</ui-page>
```
