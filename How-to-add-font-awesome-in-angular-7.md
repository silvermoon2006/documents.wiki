
### 1) install angular-font-awesome  
```cmd
npm install --save font-awesome angular-font-awesome
```

### 2) Import to app.module.ts  

```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AngularFontAwesomeModule } from 'angular-font-awesome';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    AngularFontAwesomeModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule {

 }
 
```

### 3) Add the font-awesome CSS to styles inside the angular.json  

```css
"styles": [
    "styles.css",
    "./node_modules/font-awesome/css/font-awesome.css"
],
```

### 4) Now use the font-awesome in your html pages/Hotels   

```html
<i class="fa fa-calendar" aria-hidden="true"></i>
``