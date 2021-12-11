# Unit Testing Framework: PHPUnit

[PHPUnit](https://phpunit.de/) is a programmer-oriented testing framework for PHP. It is an instance of the xUnit architecture for unit testing frameworks. Laravel includes the support for using PHPUnit out of the box([Laravel Testing](https://laravel.com/docs/8.x/testing)). A ‘phpunit.xml’ file is automatically added to every application created in laravel. For this  project we are going to use this built in PHPUnit testing tool in laravel to perform unit testing. Please watch the following video for understanding how use the Unit Testing Tool-[Link](https://youtu.be/UjA-16diixc)
# Creating Tests

To create a new test case run the following command in terminal/command prompt-  
```
php artisan make:test ExampleTest --unit
```  
Here ‘ExampleTest’ is the name of the test case class. After a test class is created we can start defining test methods.

# Running Tests

After we have defined the test methods, we may run the tests by using the following command -
```
php artisan test
```

# Unit Testing Example

## Successful Test
The following example showcases results of a successful unit test
### Source Code:
![](https://github.com/Adnan-Sadi/CSE-327-Project/blob/main/Wiki%20Images/Unit%20Test/unit_test_1.PNG)
### Result:  
![](https://github.com/Adnan-Sadi/CSE-327-Project/blob/main/Wiki%20Images/Unit%20Test/unit_test_2.PNG)

##  Failed Test
The following example showcases results of a failed unit test. We can see from the result, the unit testing tool provides exact information about which test case method failed to validate.
### Source Code:
![](https://github.com/Adnan-Sadi/CSE-327-Project/blob/main/Wiki%20Images/Unit%20Test/unit_test_3.PNG)
### Result: 
![](https://github.com/Adnan-Sadi/CSE-327-Project/blob/main/Wiki%20Images/Unit%20Test/unit_test_4.PNG)



