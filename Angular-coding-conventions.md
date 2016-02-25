### Scope properties/attributes

Use dashes for HTML attributes and camelCase for directive scope and HTML data bindings.

**HTML attributes**

Dashes for attributes

`<start-property-tile property-value="$1,234,000">`

**Directive**

Camel case for scope object items

    function propertyTile() {
	    var directive = {
		    scope: {
			    propertyValue: '@'
		    }
	    };
    }

**Data binding in HTML**

Camel case for data bindings inside double curly braces.

`<span class="start-property-tile__range-value__money">{{ vm.propertyValue }}</span>`

### controllerAs convention

Use `vm` for dot notation in data binding, where `vm` value assigned to the `controllerAs` property of the directive object.

**HTML**

`{{ vm.propertyValue }}`

**Directive**

    function propertyTile() {
        var directive = {
            controller: Controller,
            controllerAs: 'vm',
            bindToController: true
        };
    }

### Mock data

The relevant property of `scope.mock` must be passed to the corresponding HTML attribute.

    <start-landing-layout
    	property-tiles="mock.property_tiles">
    </start-landing-layout>

### ngRepeat with mock data

The mock data is passed to the corresponding controller property:

    <start-property-tile ng-repeat="tile in vm.propertyTiles track by $index"
    	property-value="{{ tile.property_value.value }}">
    </start-property-tile>

> Note `track by $index` improves ngRepeat performance by limiting DOM changes to only the items that have data changes.

### Module dependency

If a directive uses another directive from a different module, the module must be required in the index.js file and its dependencies included.

    (function moduleInit_startWonder() {
    
    	// Add require for other modules here
    	require('../start.tiles');
    
    	// Grunt browserify-imports require all components with an index.js here
    	// StartRequire
    	require('./landing-layout');
    	var angularModuleDependencies = ["start.wonder.landingLayout"];
    	// EndRequire
    
    	// Add your angular module dependencies here
    	angularModuleDependencies.push('start.tiles');
    
    	angular.module('start.wonder', angularModuleDependencies);
    })();

### Scope binding

A scope property with a value of `@` indicates static binding.

    scope: {
        propertyValue: '@' 
    }

A scope property with a value of `=` indicates dynamic, two-way data binding. This is required for passing values to the `ngRepeat`.

    scope: {
        propertyTiles: '=' 
    }
