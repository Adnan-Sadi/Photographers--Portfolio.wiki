# Naming Conventions:
## Variable Name:
Variables should use lowerCamelCase naming without spaces. It should be self-explanatory and not shortened beyond recognition, but rather longer if it makes their meaning clearer

**Example:**
* $basePath, 
* $singletonObjectsRegistry
* $argumentsArray
* $aLotOfHtmlCode
* $dbName

## Constants Name:
All constant names are written in UPPERCASE. This includes true, false, and null. Words can be separated by underscores - can also use the underscore to group constants thematically:

**Examples**
* MAX_OVERFLOW
* STUFF_LEVEL
* COOLNESS_FACTOR
* PATTERN_MATCH_EMAILADDRESS

## Method Name:
All method names are written in lowerCamelCase. In order to avoid problems with different filesystems, only the characters a-z, A-Z, and 0-9 are allowed for method names – can’t use special characters.

Method names should be descriptive, but concise at the same time. Constructors must always be called __construct(), cannot use the class name as a method name.


**Example:**
* myMethod()
* someNiceMethodName()
* betterWriteLongMethodNamesThanNamesNobodyUnderstands()
* singYmcaLoudly()
* __construct()


## Class Name:
Class names are always written in UpperCamelCase. Class names must be nouns, never adjectives. The name of abstract classes must start with the word “Abstract”, class names of aspects must end with the word “Aspect”.



**Example**:

* class TheSampleClass
{
    // All contents of class
    // Must be indented four spaces
}


* class TheSampleClass extends AbstractClass implements ClassInterface
{
    // All contents of class
}


## Exception Names:
Exception naming basically follows the rules for naming classes. There are two possible types of exceptions: generic exceptions and specific exceptions. Generic exceptions should be named “Exception” preceded by their namespace. Specific exceptions should reside in their own sub-namespace end with the word “Exception.”

**Indentation**:
Indentation should always reflect logical structure. Real tabs should be used instead of four spaces, as this allows the most flexibility across clients.


**Example**:
* switch ( $type ) {
[tab]case 'foo':
[tab][tab]some_function();
[tab][tab]break;
[tab]case 'bar':
[tab][tab]some_function();
[tab][tab]break;
}

* $my_array = array(
[tab]'foo'   => 'somevalue',
[tab]'foo2'  => 'somevalue2',
[tab]'foo3'  => 'somevalue3',
[tab]'foo34' => 'somevalue3',
);


## Controller Name:
Controller name Name should be in singular form. Should use PascalCase.

**Example**:
* CustomerController.php	




## Model Name:
Model name must be in singular form. It should use PascalCase. Model name must be a singular form or table name.

**Example**: 
* Customer
* CartItems
* StudentCourse

## Route:
 
### URL:
Url should be in plural form. Can use kebab-case if there are two words in a single part For Best Practice.

**Example**: 
* /customers/{customer}	
* /customers/password-reset	

### **Route Name:**
Should use snake_case with dot notation. Better to use the same name as in the URL.

**Example**:
* ->('customers.view')	
* ->('customers.password_reset')