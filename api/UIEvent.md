# UIEvent
---

###### Usage

```ts
import {UIEvent} from 'aurelia-ui-framework';

@autoinject()
export class Example {
  constructor() {
    UIEvent.subscribe('myEvent', e=>this.handleEvent(e));

    this.obProperty = UIEvent.observe(this, 'myProperty')
      .subscribe(e=>this.propertyChanged(e));
  }

  detached() {
    this.obProperty.dispose();
  }
}
```

###### Methods

* `broadcast(event name, event data)`

* `subscribe(event name, handler):Subscription`

* `observe(object, property name):PropertyObserver`

* `queueTask(callback)`
