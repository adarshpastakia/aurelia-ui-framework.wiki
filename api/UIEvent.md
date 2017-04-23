###### Usage

```ts
import {UIEvent} from 'aurelia-ui-framework';

@autoinject()
export class Example {
  constructor() {
    this.observer = UIEvent.subscribe('myEvent', e=>this.handleEvent(e));

    this.obProperty = UIEvent.observe(this, 'myProperty', e=>this.propertyChanged(e));
  }

  detached() {
    this.observer.dispose();
    this.obProperty.dispose();
  }
}
```

###### Methods

* `broadcast(event name, event data)`

* `subscribe(event name, handler):Subscription`

* `observe(object, property name, handler):Subscription`

* `queueTask(callback)`
