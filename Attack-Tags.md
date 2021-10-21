Each attack in an Attack Tree contains a list of <b>Tags</b> (similar to UML tagged values) which are properties of the model element of the attack that express various characteristics of the attack such as the dangerousness and the likelihood of the attack (See Figure 1).

List of Attack Tags
---------------

There are <b>Default Tags</b> that are predefined by <b>Attack Tree Designer</b> and there are <b>Custom Tags</b> that can be added and modified by users (See Figure 1).
Here is the list of tags that can be found in an attack

* <b>Severity</b> : it represents how dangerous and how much damage could an attack inflict.
* <b>Probability</b> : it reflect how likely can the attack happened.
* <b>Security related</b> : it means if the event is related to malicious attacks (with bad intent from a person).
* <b>Safety related</b> : it means if the event is related to unintentional failures)
* <b>Out of Scope</b>
* <b>Custom Tags</b> : represent customized properties created for specific needs of the designers.

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/attack_tags.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 1 : Attack Tags** 



Update Attack Tags
---------------

Attacks contain a list of tags that can be updated via the property page (See Figure 2). 

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/update_attack_tags.gif)

;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 2 : Update Attack Tags**

### Risk Level

The risk level is calculated based on <b>"Severity"</b> and <b>"Probability"</b> tags of an attack (See Table 1). 

Probability / Severity   |Low|Medium|High
---|---|---|---
Low|Very Low|Low|Medium
Medium|Low|High|Very High
High|Medium|Very High|Catastrophic
**Table 1 : Risk Level calculation rules**   <br>  <br>

### Rules for propagating tags

When you update <b>Severity</b> and <b>Probability</b> tags of an attack, it changes the constraints of these tags for their parents and can modify their content according to the following rules :

#### Propagating Severity Tags to parents

A parent connected with <b>AND</b> connection to its children has a minimum <b>Severity</b> value equal to the maximum value of <b>Severity</b> of its children because the event of the attack cannot be happening unless all of its children events have happened and thus the Severity will be at least equal to the maximum severity value of its children. On the other hand, A parent connected with <b>OR</b> connection to its children has a minimum <b>Severity</b> value equal to the minimum value of <b>Severity</b> of its children because at least one of its children event has happened (See Figure 3). If the Severity tag is updated, the Severity tag of its parent will be updated if it is inferior to the minimum required Severity value.


![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/PropagatingSeverityRules.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 3 : Propagating Severity Tags to parents**


#### Propagating Probability Tags to parents
A parent connected with <b>AND</b> connection to its children has a maximum <b>Probability</b> value inferior to the minimum value of <b>Probability</b> of its children. On the other hand, A parent connected with <b>OR</b> connection to its children has a minimum <b>Probability</b> value superior to the maximum value of <b>Probability</b> of its children (See Figure 4). If the Probability tag is updated, the Probability tag of its parent will be updated if it is inferior to the minimum required or if it is superior to the maximum required Probability value.


![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/PropagatingProbabilityRules.png) <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 4 : Propagating Probability Tags to parents**  <br>  <br>


Attack Custom Tags
---------------

### Add a new Custom Tag

You can add your own Custom Tag property to your attack by clicking the button "Add a new Custom Tag" in the property page of the selected attack (See Figure 5), specify the name and the value of your custom tag and click OK (See Figure 6). The new created Custom Tag is then displayed in the property page of the selected attack and can be modified from the property page as well. 


![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/add1.png) <br

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 5 : Add new Custom Tag Button**  <br>  <br>


![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/add2.png) <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 6 : Add new Custom Tag Dialog**  <br>  <br>

### Remove a Custom Tag

You can remove a Custom Tag property from a selected attack by clicking the button "Remove a Custom Tag" in the property page (See Figure 7), select the custom tags you want to remove from the displayed list and click OK (See Figure 8). 
 

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/remove1.png) <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 7 : Remove a Custom Tag Button**  <br>  <br>


![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/remove2.png) <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Figure 8 : Remove a Custom Tag Dialog**  <br>  <br>

