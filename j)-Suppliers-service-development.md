In order to integrate our Views developed previously with our Back-end, we must create a `service`:

1. In the project's `root` folder, go to your `client/src/app`.
2. Add the `http` lib in the `app.module.ts`:

```js
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { HttpClientModule } from '@angular/common/http';

import { AppComponent } from './app.component';
import { HomeComponent } from './component/home/home.component';
import { AddSupplierComponent } from './component/add-supplier/add-supplier.component';
import { ListSupplierComponent } from './component/list-supplier/list-supplier.component';
import { routing } from './routes/app.routing';
import { NavbarComponent } from './component/navbar/navbar.component';
import { EditSupplierComponent } from './component/edit-supplier/edit-supplier.component';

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
    HttpClientModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
``` 

3. `mkdir services; cd services`
4. To generate the suppliers service, you can run the following command: `ng g s suppliers`. It will create the `suppliers.service.ts` and `suppliers.service.spec.ts` in your services folder.

```js
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http'; // lib used to make http calls to our back-end
import { Observable } from 'rxjs'; // as the HttpClient returns a Observable, we must use this lib too

@Injectable({
  providedIn: 'root'
})
export class SuppliersService {

  constructor(private http: HttpClient) { }

  /**
   * For each endpoint in our Suppliers Back-end, we must create a method to call its respective endpoint
   */

  getAll(): Observable<any> {
    return this.http.get('/api/v1/suppliers/');
  }

  getOne(id: string): Observable<any> {
    return this.http.get(`/api/v1/suppliers/${id}`);
  }

  create(name: string, cnpj: string, address: string, tel: string): Observable<any> {
    let body = {
      name: name,
      cnpj: cnpj,
      address: address,
      tel: tel
    }
    return this.http.post('/api/v1/suppliers/', body);
  }

  update(id: string, name: string, cnpj: string, address: string, tel: string) {
    let body = {
      name: name,
      cnpj: cnpj,
      address: address,
      tel: tel
    }
    return this.http.put(`/api/v1/suppliers/${id}`, body);
  }

  delete(id: string) {
    return this.http.delete(`/api/v1/suppliers/${id}`);
  }

}
```

5. After that, the `suppliers` service must be imported in the `app.module.ts`:

```js 
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { HttpClientModule } from '@angular/common/http';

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
    HttpClientModule
  ],
  providers: [
    SuppliersService /** Service created for the Suppliers */
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }

```

## Challenges

- The `getAll()` implementation doesn't have the possibility to paginate results. Create a condition to make it possible.
- Based in the `suppliers` service, create the service for the `products`.