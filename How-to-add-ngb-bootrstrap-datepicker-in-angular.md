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
 