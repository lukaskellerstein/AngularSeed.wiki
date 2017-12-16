# New Project

```Shell
ng new AngularSeed --style=scss
cd AngularSeed
yarn
```

# Add Material Design

> https://material.angular.io/guide/getting-started

Add Material design libraries

```Shell
yarn add @angular/material
yarn add @angular/cdk
yarn add @angular/animations
yarn add hammerjs
```

Add into main.ts

```TypeScript
import 'hammerjs';
```

Add into styles.scss`

```scss
@import "~@angular/material/prebuilt-themes/indigo-pink.css";
```

## Create Custom Material Module

Generate a new module

```Shell
ng generate module mymaterial --flat --module=app
```

This copy into mymaterial.module.ts

```TypeScript
import {NgModule} from '@angular/core';
import {
  MatAutocompleteModule,
  MatButtonModule,
  MatButtonToggleModule,
  MatCardModule,
  MatCheckboxModule,
  MatChipsModule,
  MatDatepickerModule,
  MatDialogModule,
  MatExpansionModule,
  MatFormFieldModule,
  MatGridListModule,
  MatIconModule,
  MatInputModule,
  MatListModule,
  MatMenuModule,
  MatPaginatorModule,
  MatProgressBarModule,
  MatProgressSpinnerModule,
  MatRadioModule,
  MatSelectModule,
  MatSidenavModule,
  MatSliderModule,
  MatSlideToggleModule,
  MatSnackBarModule,
  MatSortModule,
  MatTableModule,
  MatTabsModule,
  MatToolbarModule,
  MatTooltipModule,
  MatStepperModule,
} from '@angular/material';
import {MatNativeDateModule, MatRippleModule} from '@angular/material';
import {CdkTableModule} from '@angular/cdk/table';
import {CdkAccordionModule} from '@angular/cdk/accordion';
import {A11yModule} from '@angular/cdk/a11y';
import {BidiModule} from '@angular/cdk/bidi';
import {OverlayModule} from '@angular/cdk/overlay';
import {PlatformModule} from '@angular/cdk/platform';
import {ObserversModule} from '@angular/cdk/observers';
import {PortalModule} from '@angular/cdk/portal';

/**
 * NgModule that includes all Material modules that are required to serve the demo-app.
 */
@NgModule({
  exports: [
    MatAutocompleteModule,
    MatButtonModule,
    MatButtonToggleModule,
    MatCardModule,
    MatCheckboxModule,
    MatChipsModule,
    MatTableModule,
    MatDatepickerModule,
    MatDialogModule,
    MatExpansionModule,
    MatFormFieldModule,
    MatGridListModule,
    MatIconModule,
    MatInputModule,
    MatListModule,
    MatMenuModule,
    MatPaginatorModule,
    MatProgressBarModule,
    MatProgressSpinnerModule,
    MatRadioModule,
    MatRippleModule,
    MatSelectModule,
    MatSidenavModule,
    MatSlideToggleModule,
    MatSliderModule,
    MatSnackBarModule,
    MatSortModule,
    MatStepperModule,
    MatTabsModule,
    MatToolbarModule,
    MatTooltipModule,
    MatNativeDateModule,
    CdkTableModule,
    A11yModule,
    BidiModule,
    CdkAccordionModule,
    ObserversModule,
    OverlayModule,
    PlatformModule,
    PortalModule,
  ]
})
export class MymaterialModule {}
```

Add reference to BrowserAnimationModule

```TypeScript
import { BrowserModule } from '@angular/platform-browser';
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { NgModule } from '@angular/core';

import { MymaterialModule } from './mymaterial.module';
import { AppComponent } from './app.component';


@NgModule({
 declarations: [
   AppComponent
 ],
 imports: [
   BrowserModule,
   **BrowserAnimationsModule,**
   MymaterialModule
 ],
 providers: [],
 bootstrap: [AppComponent]
})
export class AppModule { }
```

# Add Bootstrap

> https://github.com/valor-software/ngx-bootstrap/blob/development/docs/getting-started/ng-cli.md

Add Bootstrap libraries

```Shell
yarn add ngx-bootstrap
yarn add bootstrap@4.0.0-alpha.6
```

Add into Angular CLI

```
"styles": [
         "../node_modules/bootstrap/dist/css/bootstrap.min.css",
        "styles.css",
      ],
```
