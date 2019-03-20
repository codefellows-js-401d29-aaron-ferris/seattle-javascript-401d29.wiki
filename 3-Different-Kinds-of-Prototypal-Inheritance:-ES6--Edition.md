![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript
=============================================================
Written 3/19/2018

### Some may say that one of the best features of js is that you can create and inherit objects without classes and class inheritance. 

### With delegate prototypes, runtime object extension, and closures, three distinct types of Prototypes can be expressed which has certain perks over normal inheritance.

### Do not jump to class inheritance first though, if possible use composition. it is simpler, more expressive and more flexible

## Differential Inheritance
* otherwise known as delegate prototype
* when inherited from delegate prototype new object gets reference to said prototype
* if property isnt found in object's property, it checks prototype
*can preserve memory rescources because one copy of the method is shared by all instances
* bad for storing state as objects or array

## Concatenative Inheritance
* known as cloning or mixins
* utilizes dynamic object extension feature of javascript
* Copying properties from one objet to another
* powerful, but better when combined with disclosures

## Functional Inheritance
* known as functional mixins
* makes use of a factory function, and then tacks on new properties 
*  allows you to use function closure/ can enforce private state

