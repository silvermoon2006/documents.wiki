## What is the best way to declare and access a Global Variable in Angular 7?  

**1) Create Global Variables service file :- “constants.service.ts” **  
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

**2) Add the ConstantService to the providers of app.module.ts **  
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


**3) Access the Constant to use in header component**  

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