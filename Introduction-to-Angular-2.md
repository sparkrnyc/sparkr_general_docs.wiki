# What is Angular 2?

Angular 2 is a **JavaScript client side framework** for creating web applications. It is created and maintained by Google, and be described as what HTML would be if it were created for dynamic web applications.

# Simple Introduction to Angular 2
The Ionic team created a great tutorial site which can be viewed [here](http://learnangular2.com/). In this Wiki, the goal
is to provide a more comprehensive explanation of the code examples given on the website.

## A Simple Component 
`import { Component } form '@angular/core';`

The `import` statement in JavaScript is used to import functions, objects, or primitives which are defined in and exported by an external module, script, or the like.

    @Component({
      selector: 'my-component',
      template: `
        <div>Hello my name is {{name}}.
          <button (click)="sayMyName()">Say my name</button>
        </div>
       `

    })

The `@Component` decorator provides the Angular metadata for the component.

Having a `selector` of `my-component` means that we can use the `<my-component></my-component>` tag in our HTML to create the component, call its constructor, and render it.

More information about Angular `template` syntax can be found [here.](https://angular.io/guide/template-syntax)

    export class MyComponent {
      name: string,
      constructor() {
        this.name = 'Max'
      }
      sayMyName() {
        console.log('My name is', this.name)
      }
    }

The component class should always be exported because it will always be imported elsewhere.

To be continued...





