# SonarQube Rules Templates

In the [NullnessAnnotationCheck](https://github.com/frieder/sonar-rules/blob/master/java-checks/src/main/java/io/github/frieder/sonar/java/checks/NullnessAnnotationCheck.java)
rule it checks for a list of blacklisted annotations and creates an issue 
whenever any of them are used in code. This rule works just fine but has one 
major disadvantage. Whenever a new annotation should get added to the list it
will require a new version of the plugin. 

Luckily for us SonarQube provides a more generic approach to this problem 
with the use of a rule template called `Track uses of disallowed classes`. 
In the `SonarQube Rules` view filter for `Language = Java` and `Template = 
Show Templates Only`. This will list rule templates among which there is 
also the aforementioned template to track for disallowed classes.

![alt text](assets/template1.png "SonarQube Rules View")
 
Just click on the template to get a list of custom rules based on it. When 
used for the first time the list is empty. Next click on the `Custom 
Rules - Create` button to create a new custom rule. A new dialog shows up 
that allows to define some information regarding the new rule. The 
`className` field takes a regular expression to match the fully qualified 
name of the annotation. In the `Description` field we tell the developer what
he/she has done wrong and how it can be fixed. Fill out the remaining fields 
to your liking. Once all settings are set create the custom rule.

![alt text](assets/template2.png "SonarQube Template Custom Rule")

You will get redirected back to the overview of the rule template and your 
new rule will show up at the bottom of the page. For the 
[Test Project](https://github.com/frieder/sonar-rules/tree/master/test-project)
we will need one more rule. Following is a list of the classNames of the two 
rules. Just repeat the steps for the 2nd custom rule as we did before.

* `javax\.annotation\.(Nonnull|Nullable)`
* `org\.jetbrains\.annotations\.(NotNull|Nullable)`

Now that we have created all the custom rules we need for our test project we
must activate them in the respective quality profile we want to use. Just 
open both custom rules by clicking on the links. A detail view of the rule 
along with the description will show up. At the bottom it will list all the 
quality profiles this particular custom rule is activated for. If your 
quality profile is not listed yet click the `Activate` button and select your
 preferred `Quality Profile` and `Severity`.
 
![alt text](assets/template3.png "Activate custom rule in quality profile")

Once this was done for both rules we are ready to give it a try. Just run 
`mvn sonar:sonar` in the test project and it will run a code scan.

![alt text](assets/template4.png "Project issues")

This approach allows us to add new rules in a flexible way without the need 
to create and update a custom plugin.