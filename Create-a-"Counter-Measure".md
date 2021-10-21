<b>Counter Measures</b> are preventive measures that can be applied on "Attack Trees" in order to prevent potential attacks (see Figure 1).

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/Counter_measure_example.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <b> Figure 1 : Example of a Counter-Measure </b>

Add a Counter Measure to your Attack
---------------
Attack Tree Designer allows users to attach counter-measures to certain attacks which represent a set of actions realized to prevent the attack from happening or to counter its damage. Figure 2 show an example of the use of the counter measure tool. We note that when adding <b>Counter Measures</b> to attacks, these attacks are colored with distinctive green color in order to show the attacks that have <b>Counter Measures</b>. Moreover, the counter measure property is propagated to parents according to the following rule: counter measure is propagated to a parent connected with "AND Connection" is countered if there is at least one countered child (see Figure 1), and a parent is connected with "OR Connection" is countered if all its children are countered.

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/counter_measure_gif.gif)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <b> Figure 2 : Create a Counter-Measure </b>

Update the content of the Counter Measure
---------------
The created counter-measure are visible in the property page of the attack tree (see Figure 3) and their content can be modified from the property page or by double clicking the Counter Measure note..

![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/counter-measure-property.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <b> Figure 3 : Property Page of an attack with a counter-measure </b>

Delete a Counter Measure
---------------
As it is the case to almost all Model Elements, you can delete a <b>Counter Measure</b> by selecting the Counter Measure note and pressing the "Delete" button or by right-clicking the element and selecting the Delete Command.

Propagating <b>Counter Measures</b> to the parents
---------------
When you add or delete a <b>Counter Measure</b> to an attack, the background color of the attack changes accordingly to signal to the users the attacks that have been taken care of (countered). The default color of the attacks is a <b>Yellow</b> color. A <b>Counter Measure</b> updates the color of the attack to <b>Green</b>. These changes are propagated to the parents of the attacks up to the Root according to the following rule : 

 * A parent connected with <b>AND</b> connection to its children is considered countered if at least one of its children is countered. 
 * A parent connected with <b>OR</b> connection to its children is considered countered if all of its children are countered.



![](http://forge.modelio.org/attachments/download/22594/Counter_measure_example.png) ![](https://raw.githubusercontent.com/wiki/Modelio-R-D/AttackTreeDesigner/images/Counter_measure_example_with_AND.png)

**Figure 4 : Propagation of Counter Measures to parents**
