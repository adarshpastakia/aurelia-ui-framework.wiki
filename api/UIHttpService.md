# UIHttpService
---

###### Usage

```ts
import {UIHttpService} from 'aurelia-ui-framework';

@autoinject()
export class Example {
  constructor(public httpService:UIHttpService) { ... }
}
```

###### Methods

* `get(api route | url):Promise<JSON>`

* `text(api route | url):Promise<String>`

* `post(api route | url, body):Promise<JSON>`

* `put(api route | url, body):Promise<JSON>`

* `delete(api route | url):Promise<JSON>`

* `upload(api route | url, form:FormElement):Promise<JSON>`
