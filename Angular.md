## What is the best way to declare and access a Global Variable in Angular 7?  

1) Create Global Variables service file :- “constants.service.ts”  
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

