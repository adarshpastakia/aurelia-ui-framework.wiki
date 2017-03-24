# UIFieldset
---

###### Usage

* With Label
  ```html
  <ui-fieldset legend="Input Set">
    <ui-input-group> ... </ui-input-group>
    <ui-input-group> ... </ui-input-group>
  </ui-fieldset>
  ```


* Collapsable with Checkbox
  ```html
  <ui-fieldset legend="Input Set" enabled.bind="hasInputSet">
    <ui-input-group> ... </ui-input-group>
    <ui-input-group> ... </ui-input-group>
  </ui-fieldset>
  ```
  > When `enabled=false` fieldset is collapsed and all child inputs disabled
