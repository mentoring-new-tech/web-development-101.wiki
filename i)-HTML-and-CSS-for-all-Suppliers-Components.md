## AppRouting 
### app.routing.ts

```ts
import { ModuleWithProviders } from '@angular/core';

import { Routes, RouterModule } from '@angular/router';

import { HomeComponent } from '../component/home/home.component'

import { ListSupplierComponent } from '../component/list-supplier/list-supplier.component'

import { AddSupplierComponent } from '../component/add-supplier/add-supplier.component';

import { EditSupplierComponent } from '../component/edit-supplier/edit-supplier.component';


const APP_ROUTES: Routes =  [

    { path: '', component: HomeComponent },

    { path: 'home', component: HomeComponent }, /** route for HomeComponent */

    { path: 'add-supplier', component: AddSupplierComponent }, /** route for AddSupplierComponent */

    { path: 'list-supplier', component: ListSupplierComponent }, /** route for ListSupplierComponent */

    { path: 'edit-supplier/:id', component: EditSupplierComponent } /** route for EditSupplierComponent */

 
];

export const routing: ModuleWithProviders = RouterModule.forRoot(APP_ROUTES);
```

## Navbar Component

### navbar.component.html

```html
<nav class="nav">
    <a class="nav-link" routerLink="home">Web Development 101</a> <!-- This link sends the user to homepage -->

    <a class="nav-link" routerLink="add-supplier">Add Supplier</a> <!-- This link sends the user to add-supplier component-->

    <a class="nav-link" routerLink="list-supplier">Suppliers List</a> <!-- This link sends the user to supplier-list component -->
</nav>
```

### navbar.component.css

```css
nav{
    background: blue; /* change the color to blue*/
}

nav a{
    color: white; /* change the font color to white*/
}

.container{

    text-align: center; /* centralize text*/

}
```

## Home Component
### home.component.html

```html
<div class="jumbotron jumbotron-fluid">

    <div class="container">

      <h5 class="display-4">Web Development Application 101</h5>

    </div>
</div>
```

## Add Supplier Component

### add-supplier.component.html

```html
<!-- Div tag separates groups of related menu items with a divider -->
<!-- All HTML headings, <h1> through <h6>, are available -->
<!-- Containers are the most basic layout element in Bootstrap and are required when using our default grid system -->
<div class="container-fluid col-4"><!-- Here we are using 4 of 12 columns and centralizing the component-->

    <h3>Add Supplier</h3>
        <form>
            <div class="form-group">
                <label for="name">Name</label>
                <input type="text" class="form-control" id="name">
            </div>
            <div class="form-group">
                <label for="cnpj">CNPJ</label>
                <input type="text" class="form-control" id="cnpj">
            </div>
            <div class="form-group">
                <label for="address">Address</label>
                <input type="text" class="form-control" id="address">
            </div>
            <div class="form-group">
                <label for="tel">Tel</label>
                <input type="text" class="form-control" id="tel">
            </div>
            <button type="submit" class="btn btn-success">Save</button>
        </form>
</div>
```

### add-supplier.component.css

```css
/* The CSS property margin defines the margin area on the four sides of the element. */

.container-fluid {
    margin-top: 50px;
}

.btn{
    width: 100px;
    margin: 5px; /* In this case we have 5px for top, right, bottom and left */
}
```

### add-supplier.component.ts

```ts
import { Component, OnInit } from '@angular/core';

@Component({

  selector: 'app-add-supplier',

  templateUrl: './add-supplier.component.html',

  styleUrls: ['./add-supplier.component.css']

})
export class AddSupplierComponent implements OnInit {

  constructor() { }

  ngOnInit() {
  }

}
```

## Edit Supplier Component

### edit-supplier.component.html

```html
<!-- Div tag separates groups of related menu items with a divider -->

<!-- All HTML headings, <h1> through <h6>, are available -->

<!-- Containers are the most basic layout element in Bootstrap and are required when using our default grid system -->

<div class="container-fluid col-4"><!-- Here we are using 4 of 12 columns and centralizing the component-->`

    <h3>Edit Supplier</h3>
        <form>
            <div class="form-group">
                <label for="name">Name</label>
                <input type="text" class="form-control" id="name">
            </div>
            <div class="form-group">
                <label for="cnpj">CNPJ</label>
                <input type="text" class="form-control" id="cnpj">
            </div>
            <div class="form-group">
                <label for="address">Address</label>
                <input type="text" class="form-control" id="address">
            </div>
            <div class="form-group">
                <label for="tel">Tel</label>
                <input type="text" class="form-control" id="tel">
            </div>
            <button type="submit" class="btn btn-danger">Cancel</button>
            <button type="submit" class="btn btn-primary">Edit</button>
        </form>
</div>
```
### edit-supplier.component.css
```css
/* The CSS property margin defines the margin area on the four sides of the element. */

.container-fluid {

    margin-top: 50px; 

}

.btn{

    width: 100px; 

    margin: 5px; /* In this case we have 5px for top, right, bottom and left */

}
```
### edit-supplier.component.ts

```ts
import { Component, OnInit } from '@angular/core';

@Component({

  selector: 'app-edit-supplier',

  templateUrl: './edit-supplier.component.html',

  styleUrls: ['./edit-supplier.component.css']

})

export class EditSupplierComponent implements OnInit {

  constructor() { }

  ngOnInit() {
    
  }

}
```
## List Supplier Component

### list-supplier.componet.html

```html
<!-- Div tag separates groups of related menu items with a divider -->
<div class="container-fluid col-10"><!-- Here we are using 10 of 12 columns and centralizing the component -->
      
<h3>Suppliers List</h3>

      <table class="table"> <!-- Tag for table creation -->
        <thead>
          <tr><!-- Each table row is defined with the <tr> tag -->
            <th scope="col">#</th> <!-- A table header is defined with the <th> tag -->
            <th scope="col">Name</th>
            <th scope="col">CNPJ</th>
            <th scope="col">Address</th>
            <th scope="col">Tel</th>
            <th scope="col">Actions</th>
          </tr>
        </thead>
        <tbody> <!-- Table body-->
          <tr>
            <th scope="row">1</th>
            <td>Mark</td> <!-- A table data/cell is defined with the <td> tag -->
            <td>555444333222</td>
            <td>@mdo</td>
            <td>9999</td>
            <td><span id="delete" (click)="alertDelete()">Delete</span><span id="edit" [routerLink]="['/edit-supplier', 'test']">Edit</span></td>
          </tr>
        </tbody>
      </table>
</div>
```
### list-supplier.component.css

```css
/* The CSS property margin defines the margin area on the four sides of the element. */

.table{

    margin-top: 50px;

}

.container-fluid{

    margin-top: 50px;

}

#edit{

    margin-left: 5px;

    color: white;

    padding: 5px;

    background: blue;

    cursor: pointer;

}

#delete{

    color: white;

    padding: 5px;

    background: red;

    cursor: pointer;
}
```
### list-supplier.component.ts

```ts
import { Component, OnInit } from '@angular/core';

@Component({

  selector: 'app-list-supplier',

  templateUrl: './list-supplier.component.html',

  styleUrls: ['./list-supplier.component.css']

})
export class ListSupplierComponent implements OnInit {

  constructor() { }

  ngOnInit() {

  }

  alertDelete(){

    let confirm = window.confirm('Do you want to confirm?');
   
  }
}
```

## Challenge
Based in the `suppliers` components, create the `products` components.
