# Create New Page

In order to create a new page and follow MVVM Design Pattern guides.

You have to do 4 things

* Create `ContentPage` and make sure it inheric from 'BaseContentPage`
* Create `ViewModel` for that page and make it inherit from `BaseViewModel`
* Add `DI` for the `ViewModel`
* Map `ContentPage` with `ViewModel` you have created