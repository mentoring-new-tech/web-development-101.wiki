Now we're going to integrate the `add-supplier`, `edit-supplier` and `list-supplier` with the `suppliers` service.

1. First of all, we need a terminal for the server, and other for the client:

**Terminal 1 - Server**
```sh
npm start

> node server.js

Server listening at port 3000.
```

**Terminal 2 - Client**
```sh
cd client; npm start

10% building 3/3 modules 0 active[HPM] Proxy created: /api  ->  http://localhost:3000
[HPM] Subscribed to http-proxy events:  [ 'error', 'close' ]
ℹ ｢wds｣: Project is running at http://localhost:4200/webpack-dev-server/
ℹ ｢wds｣: webpack output is served from /
ℹ ｢wds｣: 404s will fallback to //index.html

chunk {main} main.js, main.js.map (main) 51.4 kB [initial] [rendered]
chunk {polyfills} polyfills.js, polyfills.js.map (polyfills) 268 kB [initial] [rendered]
chunk {runtime} runtime.js, runtime.js.map (runtime) 6.15 kB [entry] [rendered]
chunk {scripts} scripts.js, scripts.js.map (scripts) 469 kB [entry] [rendered]
chunk {styles} styles.js, styles.js.map (styles) 694 kB [initial] [rendered]
chunk {vendor} vendor.js, vendor.js.map (vendor) 4.18 MB [initial] [rendered]
Date: 2020-05-17T22:33:19.844Z - Hash: c1a5aabf2240e3163a02 - Time: 10341ms
** Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/ **
ℹ ｢wdm｣: Compiled successfully.
```


2. Now let's integrate the `list-supplier` component. This component returns a list of all suppliers registered in the system, so it's going to use the `getAll()` and `delete(id)` method of `suppliers.service.ts`:

**list-supplier.component.ts**

```ts
import { Component, OnInit } from '@angular/core';
import { SuppliersService } from '../../services/suppliers.service';

@Component({
  selector: 'app-list-supplier',
  templateUrl: './list-supplier.component.html',
  styleUrls: ['./list-supplier.component.css']
})
export class ListSupplierComponent implements OnInit {

  /**
   * Private attributes of ListSupplierComponent
   * they can only be changed using the public methods of this class
   */
  private isLoadingList: boolean;
  private errorList: boolean;
  private errorListMsg: string;
  private errorDelete: boolean;
  private errorDeleteMsg: string;
  private suppliersList;

  /**
   * Initializing private values
   */
  constructor(private suppliersService: SuppliersService) {
    this.isLoadingList = true; // As it takes a couple of seconds to get all suppliers, we add a loading message to indicate to the user that something is being processed
    this.errorList = false;
    this.errorListMsg = '';
    this.errorDelete = false;
    this.errorDeleteMsg = '';
    this.suppliersList = [];
  }

  /**
   * This function is the first one to be called. A Refresh page or a redirect link will trigger this method
   * Considering it, we should call the getAll() suppliers method here.
   */
  ngOnInit() {
    this.suppliersService.getAll() // The Observer object returns a result and error, so we use the subscribe to handle both cases
      .subscribe(
        result => {
          this.suppliersList = result.data;
          this.isLoadingList = false; // This attribute will only be false if the http request completes
        },
        err => {
          this.errorListMsg = err.error.message? err.error.message: 'Internal Server Error'; // Error Message from the Server. Here you can add your own messages based in the http status codes, or use the message from the Back-end. To investigate more use console.log(err) and open your browser console.
          this.errorList = true; // As an error happened you should set this attribute to true;
          this.isLoadingList = false; // This attribute will only be false if the http request completes
        }
      )
  }

  /**
   * This function will be triggered when the user clicks in the Delete button
   * It confirms if the user really want to do it. If yes it calls the delete()
   * method of the suppliers service.
   */
  deleteSupplier(index: number) {
    const confirm = window.confirm('Do you want to confirm?'); // window.confirm returns true if the user clicks in the OK button, otherwise it returns false
    if (confirm) {
      document.getElementById(`delete-loading-${index}`).hidden = false; // It only shows the Loading button, as it still is processing
      document.getElementById(`delete-${index}`).hidden = true;
      document.getElementById(`edit-${index}`).hidden = true;

      this.suppliersService.delete(this.suppliersList[index].doc._id) // The Observer object returns a result and error, so we use the subscribe to handle both cases
        .subscribe(
          result => {
            /** We're going to use the splice to remove the index from the suppliersList */
            this.suppliersList.splice(index, 1);
          },
          err => {
            this.errorDeleteMsg = `Fail to delete the supplier. Reason: ${err.error.message? err.error.message: 'Internal Server Error'}`; // Error Message from the Server. Here you can add your own messages based in the http status codes, or use the message from the Back-end. To investigate more use console.log(err) and open your browser console.
            this.errorDelete = true; // As an error happened you should set this attribute to true;
          })
    }
  }
}
```

**list-supplier.component.css**

```css
/* The CSS property margin defines the margin area on the four sides of the element. */
.container-fluid{
    margin-top: 50px;
}
.error {
    color:red;
}
.delete{
    color: white;
    padding: 5px;
    background: red;
    cursor: pointer;
}
.edit{
    margin-left: 5px;
    color: white;
    padding: 5px;
    background: blue;
    cursor: pointer;
}

p {
    text-align: center;
}

#table {
    padding: 50px;
    left: 0;
    height: 500px;
    width: 100%;
    position: fixed;
    top: 160px;
    overflow: auto;
}
```

**list-supplier.component.html**

```html
<!-- Div tag separates groups of related menu items with a divider -->
<div class="container-fluid col-10">
  <!-- Here we are using 10 of 12 columns and centralizing the component -->
  <h3>Suppliers List</h3>

  <!-- The *ngIf is used as a condition structure. If the isLoadingList is true, shows the Loading message, 
    otherwise if isLoadingList is false and the request didn't returned an error it shows other block-->
  <div *ngIf="isLoadingList">
    <p>Loading...</p>
  </div>

  <div id="table" *ngIf="!isLoadingList && !errorList">
    <table class="table">
      <!-- Tag for table creation -->
      <thead>
        <tr>
          <!-- Each table row is defined with the <tr> tag -->
          <!-- A table header is defined with the <th> tag -->
          <th scope="col">Name</th>
          <th scope="col">CNPJ</th>
          <th scope="col">Address</th>
          <th scope="col">Tel</th>
          <th scope="col">Actions</th>
        </tr>
      </thead>
      <tbody>
        <!-- Table body-->
        <!-- The *ngFor is used to iterate the suppliersList array that is populated in the ngOnInit(). 
          The let in = index is used to track the index of the table row in the suppliersList array -->
        <tr *ngFor="let supplier of suppliersList; let in = index">
          <!-- A table data/cell is defined with the <td> tag -->
          <td>{{supplier.doc.name}}</td> <!-- Interpolation of a object in the suppliersList. For each <td> a key -->
          <td>{{supplier.doc.cnpj}}</td>
          <td>{{supplier.doc.address}}</td>
          <td>{{supplier.doc.tel}}</td>
          <td>
            <span class="delete" id="{{'delete-loading-' + in}}" value="Delete" hidden>Deleting...</span>
            <!-- If the user clicks in the Delete button it is going to trigger the deleteSupplier() method,
              with the index of this supplier in the suppliersList index -->
            <span class="delete" id="{{'delete-' + in}}" value="Delete" (click)="deleteSupplier(in)">Delete</span>
            <span class="edit" id="{{'edit-' + in}}" [routerLink]="['/edit-supplier', supplier.doc._id]">Edit</span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

  <!-- If errorList is true, shows the errorListMsg -->
  <div *ngIf="errorList">
    <p class="error">{{errorListMsg}}</p>
  </div>

  <!-- If errorDelete is true, shows the errorDeleteMsg -->
  <div *ngIf="errorDelete">
    <p class="error">{{errorDeleteMsg}}</p>
  </div>

</div>
```

If you've populated your database using the API created previously, when you access the `http://localhost:4200/list-supplier`, you should see the suppliers created in the `Suppliers List`:

![Suppliers List](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/SuppliersListFront.png)

**Go ahead and try to delete a supplier to see what happens.**

3. Now let's integrate our `add-supplier` that is going to use the `create(name, cnpj, address, tel)` method of our `suppliers.service.ts`. Before we do that, we must import the `FormsModule` in the `app.module.ts` as we're going to work with `forms` for now on.

**app.module.ts**
```ts
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule }   from '@angular/forms';

import { AppComponent } from './app.component';
import { HomeComponent } from './component/home/home.component';
import { AddSupplierComponent } from './component/add-supplier/add-supplier.component';
import { ListSupplierComponent } from './component/list-supplier/list-supplier.component';
import { routing } from './routes/app.routing';
import { NavbarComponent } from './component/navbar/navbar.component';
import { EditSupplierComponent } from './component/edit-supplier/edit-supplier.component';

import { SuppliersService } from './services/suppliers.service';

@NgModule({
  declarations: [

    /** Here are all components created by angular-cli */
    AppComponent,
    HomeComponent,
    AddSupplierComponent,
    ListSupplierComponent,
    NavbarComponent,
    EditSupplierComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule, /** In Angular, the best practice is to load and configure the router in a separate, top-level module that is dedicated to routing and imported by the root AppModule.  */
    routing, /** const created in app.routing.ts */
    HttpClientModule,
    FormsModule /** Module used to work with forms in the Angular apps */
  ],
  providers: [
    SuppliersService /** Service created for the Suppliers */
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

**add-supplier.component.ts**

```ts
import { Component, OnInit } from '@angular/core';
import { SuppliersService } from '../../services/suppliers.service';


@Component({
  selector: 'app-add-supplier',
  templateUrl: './add-supplier.component.html',
  styleUrls: ['./add-supplier.component.css']
})
export class AddSupplierComponent implements OnInit {

  /**
   * Private attributes of AddSupplierComponent
   * they can only be changed using the public methods of this class
   */
  private isLoadingSubmit: boolean;
  private errorSubmit: boolean;
  private errorMsgSubmit: string;
  private successSubmit: boolean;
  private successMsg: string;
  private supplier;

  /**
   * Initializing private attributes
   */
  constructor(private suppliersService: SuppliersService) {
    this.isLoadingSubmit = false;
    this.errorSubmit = false;
    this.errorMsgSubmit = '';
    this.successSubmit = false;
    this.successMsg = 'Supplier has been registered successfully'
    this.supplier = {
      name: '',
      cnpj: '',
      address: '',
      tel: ''
    }
  }

  ngOnInit() {
    /** Do nothing */
  }

  /**
   * This function will be triggered when the user clicks in the Cancel button
   * It will reset the previous typing of the user to the Form initial state.
   */
  clearForm() {
    this.supplier = {
      name: '',
      cnpj: '',
      address: '',
      tel: ''
    }
  }

  /**
   * This function will be triggered when the user clicks in the Save button.
   * It sets the isLoadingSubmit attribute to true to indicate to the user that the
   * request is being processed in the server side.
   * When it finishes in the Server side, it shows a success message - If the request
   * was completed with a 200 status or an error message for other status.
   */
  submitSupplier() {
    this.errorSubmit = false;
    this.successSubmit = false;
    this.isLoadingSubmit = true;
    this.suppliersService.create(this.supplier.name, this.supplier.cnpj, this.supplier.address, this.supplier.tel)
      .subscribe(
        result => {
          this.isLoadingSubmit = false;
          this.successSubmit = true;
        },
        err => {
          this.errorMsgSubmit = `Fail to register the supplier. Reason: ${err.error.message? err.error.message: 'Internal Server Error'}`; // Error Message from the Server. Here you can add your own messages based in the http status codes, or use the message from the Back-end. To investigate more use console.log(err) and open your browser console.
          this.isLoadingSubmit = false;
          this.errorSubmit = true
        }
      )
  }

}

```

**add-supplier.component.css**
```css
/* The CSS property margin defines the margin area on the four sides of the element. */
.container-fluid {
    margin-top: 50px;
}
.btn{
    width: 100px;
    margin: 5px; /* In this case we have 5px for top, right, bottom and left */
}

#loading {
    margin-top: 10px;
    text-align: center;
}
#success {
    margin-top: 10px;
    text-align: center;
    color: green;
}
#error {
    margin-top: 10px;
    text-align: center;
    color: red;
}
```

**add-supplier.component.html**

```html
<!-- Div tag separates groups of related menu items with a divider -->
<!-- All HTML headings, <h1> through <h6>, are available -->
<!-- Containers are the most basic layout element in Bootstrap and are required when using our default grid system -->
<div class="container-fluid col-4">
    <!-- Here we are using 4 of 12 columns and centralizing the component-->
    <h3>Add Supplier</h3>
    <!-- We use the supplierForm to receive the ngForm, in order to bind it to our supplier object -->
    <form #supplierForm="ngForm">
        <div class="form-group">
            <label for="name">Name</label>
            <!-- This [(ngModel)]="supplier.name" means that if the user types, or erases something in this field
              it will automatically be changed in the supplier.name that was defined in the add-supplier.component.ts -->
            <input type="text" class="form-control" id="name" [(ngModel)]="supplier.name" name="name" required>
        </div>
        <div class="form-group">
            <label for="cnpj">CNPJ</label>
            <input type="text" class="form-control" id="cnpj" [(ngModel)]="supplier.cnpj" name="cnpj" required>
        </div>
        <div class="form-group">
            <label for="address">Address</label>
            <input type="text" class="form-control" id="address" [(ngModel)]="supplier.address" name="address" required>
        </div>
        <div class="form-group">
            <label for="tel">Tel</label>
            <input type="text" class="form-control" id="tel" [(ngModel)]="supplier.tel" name="tel" required>
        </div>
        <!-- If the user clicks in the Cancel button it will trigger the clearForm() method -->
        <button class="btn btn-danger" (click)="clearForm()">Cancel</button>
        <!-- If the user clicks in the Save button it will trigger the submitSupplier() method -->
        <button type="submit" class="btn btn-primary" (click)="submitSupplier()"
            [disabled]="!supplierForm.form.valid">Save</button>
    </form>

    <!-- Initially the Loading, Error or Success message are not going to appear in the user interface,
        only when the request is being processed and when it comes back to the client side -->

    <div *ngIf="isLoadingSubmit">
        <p id="loading">Loading...</p>
    </div>
    <div *ngIf="successSubmit">
        <p id="success">{{successMsg}}</p>
    </div>
    <div *ngIf="errorSubmit">
        <p id="error">{{errorMsgSubmit}}</p>
    </div>

</div>
```

Open the `http://localhost:4200/add-supplier` route, and test the **Cancel** and **Save** button.

4. Now let's integrate our `edit-supplier` component, that is going to use the `getOne(id)` and `update(id, name, cnpj, address, tel)` methods of `suppliers.service.ts`:

**edit-supplier.component.ts**

```ts
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router'; /** Module to access other routes */
import { ActivatedRoute } from '@angular/router'; /** Module used to extract the route params */

import { SuppliersService } from '../../services/suppliers.service';

@Component({
  selector: 'app-edit-supplier',
  templateUrl: './edit-supplier.component.html',
  styleUrls: ['./edit-supplier.component.css']
})
export class EditSupplierComponent implements OnInit {

  /**
   * Private attributes of AddSupplierComponent
   * they can only be changed using the public methods of this class
   */
  private isLoading: boolean;
  private successSubmit: boolean;
  private successMsg: string;
  private error: boolean;
  private errorMsg: string;
  private supplier;

  constructor(private route: ActivatedRoute, private router: Router, private suppliersService: SuppliersService) {
    this.isLoading = true;
    this.successSubmit = false;
    this.successMsg = 'Supplier has been updated successfully';
    this.error = false;
    this.errorMsg = '';
    this.supplier = {
      id: '',
      name: '',
      cnpj: '',
      address: '',
      tel: ''
    }
    this.route.params.forEach(e => {
      this.supplier.id = e.id;
    });
  }

  /**
 * This function is the first one to be called. A Refresh page or a redirect link will trigger this method
 * Considering it, we should call the getOne() suppliers method here to get the supplier by the id provided
 * in the route
 */
  ngOnInit() {
    this.suppliersService.getOne(this.supplier.id)
      .subscribe(
        result => {
          this.supplier.name = result.data.name;
          this.supplier.cnpj = result.data.cnpj;
          this.supplier.address = result.data.address;
          this.supplier.tel = result.data.tel;
          this.isLoading = false;
        },
        err => {
          this.errorMsg = `Fail to get the supplier. Reason: ${err.error.message ? err.error.message : 'Internal Server Error'}`; // Error Message from the Server. Here you can add your own messages based in the http status codes, or use the message from the Back-end. To investigate more use console.log(err) and open your browser console.
          this.isLoading = false;
          this.error = true;
        }
      )
  }

  /**
   * This function will be triggered when the user clicks in the Cancel button
   * It will redirect the user to the Suppliers List route.
   */
  goBack() {
    this.router.navigateByUrl('/list-supplier');
  }

  /**
 * This function will be triggered when the user clicks in the Edit button.
 * It sets the isLoading attribute to true to indicate to the user that the
 * request is being processed in the server side.
 * When it finishes in the Server side, it shows a success message - If the request
 * was completed with a 200 status or an error message for other status.
 */
  updateSupplier() {
    this.error = false;
    this.successSubmit = false;
    this.isLoading = true;
    this.suppliersService.update(this.supplier.id, this.supplier.name, this.supplier.cnpj, this.supplier.address, this.supplier.tel)
      .subscribe(
        result => {
          this.isLoading = false;
          this.successSubmit = true;
        },
        err => {
          this.errorMsg = `Fail to update the supplier. Reason: ${err.error.message ? err.error.message : 'Internal Server Error'}`; // Error Message from the Server. Here you can add your own messages based in the http status codes, or use the message from the Back-end. To investigate more use console.log(err) and open your browser console.
          this.isLoading = false;
          this.error = true
        }
      )
  }

}
```

**edit-supplier.component.css**

```css
/* The CSS property margin defines the margin area on the four sides of the element. */
.container-fluid {
    margin-top: 50px; 
}
.btn{
    width: 100px; 
    margin: 5px; /* In this case we have 5px for top, right, bottom and left */
}

#loading {
    margin-top: 10px;
    text-align: center;
}
#success {
    margin-top: 10px;
    text-align: center;
    color: green;
}
#error {
    margin-top: 10px;
    text-align: center;
    color: red;
}
```

**edit-supplier.component.html**

```html
<!-- Div tag separates groups of related menu items with a divider -->
<!-- All HTML headings, <h1> through <h6>, are available -->
<!-- Containers are the most basic layout element in Bootstrap and are required when using our default grid system -->
<div class="container-fluid col-4">
    <!-- Here we are using 4 of 12 columns and centralizing the component-->
    <h3>Edit Supplier</h3>
    <!-- We use the supplierForm to receive the ngForm, in order to bind it to our supplier object -->
    <form #supplierForm="ngForm">
        <div class="form-group">
            <label for="name">Name</label>
            <!-- This [(ngModel)]="supplier.name" means that if the user types, or erases something in this field
              it will automatically be changed in the supplier.name that was defined in the add-supplier.component.ts -->
            <input type="text" class="form-control" id="name" [(ngModel)]="supplier.name" name="name" required>
        </div>
        <div class="form-group">
            <label for="cnpj">CNPJ</label>
            <input type="text" class="form-control" id="cnpj" [(ngModel)]="supplier.cnpj" name="cnpj" required>
        </div>
        <div class="form-group">
            <label for="address">Address</label>
            <input type="text" class="form-control" id="address" [(ngModel)]="supplier.address" name="address" required>
        </div>
        <div class="form-group">
            <label for="tel">Tel</label>
            <input type="text" class="form-control" id="tel" [(ngModel)]="supplier.tel" name="tel" required>
        </div>
        <!-- If the user clicks in the Cancel button it will trigger the goBack() method -->
        <button class="btn btn-danger" (click)="goBack()">Cancel</button>
        <!-- If the user clicks in the Save button it will trigger the submitSupplier() method -->
        <button type="submit" class="btn btn-primary" (click)="updateSupplier()" [disabled]="!supplierForm.form.valid">Edit</button>
    </form>

    <!-- Initially the Loading, Error or Success message are not going to appear in the user interface,
        only when the request is being processed and when it comes back to the client side -->

    <div *ngIf="isLoading">
        <p id="loading">Loading...</p>
    </div>
    <div *ngIf="successSubmit">
        <p id="success">{{successMsg}}</p>
    </div>
    <div *ngIf="error">
        <p id="error">{{errorMsg}}</p>
    </div>

</div>
```

Open the http://localhost:4200/edit-supplier route, and test the **Cancel** and **Edit** button.


## Challenges

- Create a `infinite scroll` to use the `getAll()` method with pagination in the `list-supplier` component.
- Create a `delete` button in the `edit-supplier` component.
- Add an input validator for the `CNPJ` and `Address` fields in the `add-supplier` and `edit-supplier`. [Reference](https://www.w3schools.com/tags/att_input_pattern.asp).
- In the `edit-supplier` and `add-supplier` is important to disable the `Save` button while the request is happening, in order to avoid multiple requests at the same time.
- Create the integration for the `products` components.