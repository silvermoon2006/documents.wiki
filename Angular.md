## What is the best way to declare and access a Global Variable in Angular 7?  

### 1) Create Global Variables service file :- “constants.service.ts”   
  The below command will create a service file inside the directory "common/services"
```cmd
    ng g service common/services/Constants
```
```javascript


import { Injectable } from '@angular/core';

@Injectable()
export class ConstantsService{
    readonly baseAppUrl: string = 'http://localhost:3000/';
    readonly distLocation: string = 'MyApplication/';
}

```

### 2) Add the ConstantService to the providers of app.module.ts  
The below command will create a service file inside the directory "common/services"  

```javascript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { ConstantsService } from './common/services/constants.service';
@NgModule({
  declarations: [
    AppComponent,
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
  ],
  providers: [ConstantsService],
  bootstrap: [AppComponent]
})
```


### 3) Access the Constant to use in header component  

```javascript

import { Component, OnInit } from '@angular/core';
import { ConstantsService } from '../services/constants.service';

@Component({
  selector: 'app-header',
  templateUrl: './header.component.html',
  styleUrls: ['./header.component.scss']
})
export class HeaderComponent implements OnInit {
  distFolderLocation:string;	
  constructor(private _constant: ConstantsService) { 
    this.distFolderLocation =this._constant.distFolderLocation;	
  }

  ngOnInit() {

  }

}
```




## How to add ngb-bootrstrap datepicker in angular  
### 1) create component for datepicker
```cmd  
   ng g component common/datepicker-multiple
```
   
### 2) datepicker-multiple.component.ts  

```javascript
    import { Component, OnInit } from '@angular/core';
	import { NgbDatepicker} from '@ng-bootstrap/ng-bootstrap';
	@Component({
	  selector: 'app-datepicker-multiple',
	  templateUrl: './datepicker-multiple.component.html',
	  styleUrls: ['./datepicker-multiple.component.scss']
	})
	export class DatepickerMultipleComponent implements OnInit {
	  ngbDatepicker: NgbDatepicker;
	  displayMonths = 2;
	  navigation = 'select';
	  showWeekNumbers = false;
	  outsideDays = 'visible';
	  constructor() { }

	  ngOnInit() {
	  }

	}
```	
### 3) datepicker-multiple.component.html  
```html
	<form class="form-inline">
		<div class="form-group">
		  <div class="input-group">
			<input class="form-control" placeholder="yyyy-mm-dd"
				   name="dp" [displayMonths]="displayMonths" [navigation]="navigation" [outsideDays]="outsideDays"
				   [showWeekNumbers]="showWeekNumbers" ngbDatepicker #d="ngbDatepicker">
			<div class="input-group-append">
			  <button class="btn btn-outline-secondary calendar" (click)="d.toggle()" type="button"></button>
			</div>
		  </div>
		</div>
	  </form>
```  
### 4) datepicker-multiple.component.scss  
```css
    select.custom-select {
		margin: 0.5rem 0.5rem 0 0;
		width: auto;
	}
```	

### 5) Install ngb-bootstrap:  
```cmd
	npm install --save @ng-bootstrap/ng-bootstrap
```	
### 6) update app.module.ts  

```javascript
    i) import the following two 
		import { FormsModule } from '@angular/forms';
		import {NgbModule} from '@ng-bootstrap/ng-bootstrap'
	
	ii) and add to the app.module.ts
	
	@NgModule({
	  declarations: [
		AppComponent,
		DatepickerMultipleComponent
	  ],
	  imports: [
		BrowserModule,
		FormsModule,
		NgbModule
	  ],
	  providers: [],
	  bootstrap: [AppComponent]
	})
```
### 7) add datepicker component to app.component.html to view the datepicker  

```html
   <app-datepicker-multiple></app-datepicker-multiple>
```  
   
   
   
   
   
   
   
   
## How to add ngb-bootrstrap datepicker in angular  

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
```	





## How to add bootstrap in angular:  

### 1) Install bootstrap using npm  
```cmd
npm install bootstrap --save
```
### 2) Install JQUERY  

```cmd 
npm install jquery --save
```

### 3) Install Popper.js  

```cmd
npm install popper.js --save
```

### 4) add styles and scripts location in angular.json and add in the same order as below  
```css
  "styles": [
	  "src/styles.scss",
	  "./node_modules/bootstrap/dist/css/bootstrap.min.css"
	],
	"scripts": [
	  "./node_modules/jquery/dist/jquery.min.js",  
	  "./node_modules/popper.js/dist/umd/popper.min.js",  
	  "./node_modules/bootstrap/dist/js/bootstrap.min.js" 
	]
```
### 5) import jquery in your component, where you want tou use jquery  

```javascript
import { Component, OnInit } from '@angular/core';
import * as $ from 'jquery';
@Component({
  selector: 'app-menu',
  templateUrl: './menu.component.html',
  styleUrls: ['./menu.component.scss']
})
export class MenuComponent implements OnInit {
  constructor() { }
  ngOnInit() {
     
	 $( document ).ready(function() {
	 
	   //put your java script here
	 
     });
  
  
  }
}
```

##6) Final Important step.  

Important step, if your angular cli/server is already running then please stop the server and restart again.
 so then you can access jquery through out your angular application.