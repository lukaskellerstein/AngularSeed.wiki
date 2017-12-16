
> https://github.com/valor-software/ngx-bootstrap/blob/development/docs/getting-started/ng-cli.md

Add Bootstrap libraries

```Shell
yarn add ngx-bootstrap
yarn add bootstrap@4.0.0-alpha.6
```

Add into Angular CLI

```Scss
"styles": [
         "../node_modules/bootstrap/dist/css/bootstrap.min.css",
        "styles.css",
      ],
```

## Create Custom Bootstrap Module

```Shell
ng generate module mybootstrap --flat --module=app
```

Insert this into module :

```Typescript
import { NgModule } from '@angular/core';
import {
 AlertModule,
 ButtonsModule,
 BsDropdownModule
} from 'ngx-bootstrap';

@NgModule({
 imports: [
   AlertModule.forRoot(),
   ButtonsModule.forRoot(),
   BsDropdownModule.forRoot()
 ],
 exports: [
   AlertModule,
   ButtonsModule,
   BsDropdownModule
 ]
})
export class MybootstrapModule { }
```