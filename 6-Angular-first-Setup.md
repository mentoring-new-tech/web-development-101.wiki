Now that our Back-end is basically done, we can go ahead and start our Angular project, in order to start the Front-end development.

Angular is a very used framework for developers that want to create applications for mobile and Desktop. It has a nice `CLI` that allow us to create basically everything using the command line.

The main Angular's structure is the following:
- **Components:** 'Templates' used for a single functionality of the app - Ex.: a form or a header - that together build the web page. The advantage of this approach? You can reuse your component whenever you need, also is easier to support a single component that has 50 lines, than a single page that has 3000 lines 😉.
- **Routes:** Used by Angular to redirect by specific components. Ex.: the route `/create` display the form to create a new Supplier and the route `/list` display all suppliers in a table.
- **Models:** Used to specify what object our components will work. As an example you can use the Supplier model:
```js
{
    name: String,
    cnpj: String,
    address: String,
    tel: String
}
```  
- **Services:** Here is where we integrate the back-end routes of our web app to the Angular project. Ex.:
```
- Component calls a service
- Service calls the back-end route
- Back-end route sends the data back to the Service
- Service parses the data to a Model
- Component uses Model to display the result in the Front-End
```

In order to create the Angular in our project:

1. Go to the project root folder
2. Run `ng new client`:
```sh
? Would you like to add Angular routing? (y/N) y
Which stylesheet format would you like to use? (Use arrow keys) Use CSS
❯ CSS 
  SCSS   [ https://sass-lang.com/documentation/syntax#scss                ] 
  Sass   [ https://sass-lang.com/documentation/syntax#the-indented-syntax ] 
  Less   [ http://lesscss.org                                             ] 
  Stylus [ http://stylus-lang.com                                         ] 
```
3. Run `cd client`
4. Run `ng serve -o`. It will open a new tab in your browser with your Angular app up and running!

![Angular Setup](https://github.com/mentoring-new-tech/web-development-101/blob/master/resources/AngularSetup.png)

**By default Angular runs in the port 4200.** For more information about Angular, you can access [here](https://angular.io/).