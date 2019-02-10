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
	 
	   //put your jQuery script here
	 
     });
  
  
  }
}
```

### 6) Final Important step.  

Important step, if your angular cli/server is already running then please stop the server and restart again.
 so then you can access jquery through out your angular application.