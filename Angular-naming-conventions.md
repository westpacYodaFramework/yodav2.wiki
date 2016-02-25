# Modules

Module naming follows this syntax
```
prefix.module
prefix.module.submodule
prefix.module.submodule.submodule
```
Example in rcc
```
rcc.dashboard
rcc.dashboard.components
```

# Directives

File
```
rcc.commons.components/dropdown/dropdown-directive.js
```
HTML
```
<rcc-dropdown></rcc-dropdown>
```
JavaScript
```
rccDropdown
angular.module('rcc.common.components.dropdown', []).directive('rccDropdown', rccDropdown);
```

# Factories

File
```
rcc.factories/user/user-factory.js
rcc.factories/customer/curstomer-factory.js
```
JavaScript
```
userFactory
angular.module('rcc.services.user', []).directive('userFactory', userFactory);
```
