Sharing state between scenario steps is done with the help of **guice**, **cucumber-guice** and Cucumber [**anonymous parameter types**](https://cucumber.io/docs/cucumber/cucumber-expressions/#parameter-types).  
State is persisted and shared along the steps by using **scenario variables**.  

## How to set and use scenario variables  

- ### using the predefined Cucumber step:
_Given var \<variableName\>="\<value\>"_ 
```gherkin
Scenario: Test scenario variables
  Given var animal="rabbit"
  And var location="forest"
  And the string with scenario properties "The #[animal] is running through the #[location]"
  Then check string equals "The rabbit is running through the forest"
```

A scenario variable with name 'animal' and value 'Rabbit' is set.  
If you want to use this variable further inside the Gherkin scenario, you must call it by using the following syntax: **#[\<variableName\>]**.  

**Under the hood**:  
Cucumber-JUtils uses a custom parameter transformer which parses Gherkin arguments with any scenario variable that matches and the final value is mapped to the corresponding anonymous parameter inside the step definition.

```java/home/florin/IdeaProjects/cucumber/cucumber-utils-tutorial
    @Given("the string with scenario properties \"{}\"")
    public void setString(String str) {
        this.str = str;
        //taking the example above, the 'str' parameter receives the parsed value: "The rabbit is running through the forest"
    }
```
If you want to use inside the code the variable defined inside the Gherkin scenario, then you can access it by injecting ScenarioVars:
```java
@Inject
private ScenarioVars scenarioVars;
...
scenarioVars.get("animal");
```
- ### from resource files, using the predefined Cucumber step:
_* load vars from file "path/to/file.properties"_
           
```gherkin
Scenario: Test scenario variables
  * load vars from file "placeholders/scenario.properties"
  Then COMPARE #[animal] with "Rabbit" 
```
where, *scenario.properties* file contains:
```
animal=Rabbit
```  
    
***Note:***  _Supported file types_ for setting scenario variables:  
* ***.properties***
* ***.yaml***
* ***.yml***
* ***.json***
* ***.xml***
* ***.txt***
* ***.text***
* ***.html***
* ***.csv***
* ***.yang***  
    
If a scenario variable is read from a **.json**, **.xml**, **.html**, **.csv**, **.yang**, **.text** or **.txt** file, then the variable will have the name of the file, without extension:  
```gherkin
Scenario: Load variables from resources
  * load vars from file "placeholders/animal.txt"
  Then Match #[animal] with "Rabbit"
```  
where, *animal.txt* file contains:
```
Rabbit
```  

- ### from resource directory, via the predefined Cucumber step:
_* load vars from dir "path/to/dir"_           
```gherkin
* load vars from dir "placeholders/properties"
Given The string with scenario placeholders "Soda=#[soda], food=#[food], whisky=#[whisky], burger=#[burger] and cheese=#[cheese]"
Then Check filled string equals "Soda=Coca-Cola, food=burger, whisky=Johnny Walker, burger=Cheeseburger and cheese=Mozzarela" 
```
where, inside the *properties* directory are defined several files containing the corresponding variables.    
    
***Note:***  
    The function for reading scenario variables from a directory walks through the whole directory tree structure. It filters only the supported file types.  
    
- ### programmatically, by injecting the *ScenarioVars* class instance via **Guice** and explicitly setting its values:    
```java
    import com.google.inject.Inject;

    @ScenarioScoped
    public class VarSteps {
        
        @Inject
        private ScenarioVars scenarioVars;
        
        public void setVar(String name, String value) {
            scenarioVars.put(name, value);
        }
    }
```
     
- Another way to set scenario variables is from the matching mechanisms:  
Suppose you want to extract a value from the JSON response received after calling the API of an application.  
You compare the actual JSON with an expected one, but inside the expected value you must introduce a special placeholder **~[\<variableName\>]**.  

Example:  

```gherkin
Scenario: Test scenario variables
  * Create user and check response body="{"id":"~[userId]"}" 
```  
If comparison passes, then a new scenario variable will be set, having the name ***userId*** and the value matched from the HTTP response.  
This new variable can be used further inside your test scenario:  

```gherkin
* Get user with id = #[userId] and check response status = 200
```

## Path variables
If a variable points to a JSON, you can access certain nodes by using [Json pointer](https://www.rfc-editor.org/rfc/rfc6901) paths:
```gherkin
* var x=
"""json
{"book":{
   "details":{"title":"Moby Dick"}
 }
}
"""
* Match #[x/book/details/title] with "Moby Dick"
```

