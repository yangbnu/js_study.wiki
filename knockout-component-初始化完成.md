ref:

```javascript
// A simple RequireJS plugin that will load a view and view model based on naming convention.
// Once loaded the view is added to the DOM so it can be used with KO templates and the view
// and view model are registered as a KO component.
define('component', ['jquery', 'knockout'], function ($, ko) {
    return {
        load: function (name, parentRequire, onload, config) {
            parentRequire([name, 'text!' + name + '.html'], function (viewModel, view) {

                // Add the view to the DOM
                var template = '<script type="text/template" id="' + name + '">' + view + '</script>';
                $('body').append(template);

                // Register as a KO component
                ko.components.register(name, {
                    viewModel: viewModel,
                    template: { element: name },
                    synchronous: true
                });

                onload(viewModel);
            }, function (err) {
                onload.error(err);
            });
        }
    };
});

```

ref：

https://github.com/knockout/knockout/issues/1533

https://github.com/knockout/knockout/issues/1475


