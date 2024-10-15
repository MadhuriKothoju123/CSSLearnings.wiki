Which Color Will Be Applied?
We need to determine which rule takes precedence for the color property. The rules follow this order:

.dog-name: Applies color: yellow;.
p: Applies color: red;.
p.dog-name: Applies color: green;.
How Specificity Works:
Each selector type carries a specificity weight:

* Element selectors (like p) → 1 point.
Class selectors (like .dog-name) → 10 points.
ID selectors (if any, like #example) → 100 points.
Inline styles (like <p style="color: blue;">) → 1000 points.
When multiple rules apply, the rule with the highest specificity wins.

* Calculating Specificity for Each Rule:
.dog-name → 0-0-1 (1 class selector = 10 points).
p → 0-0-0-1 (1 element selector = 1 point).
p.dog-name → 0-0-1-1 (1 element + 1 class selector = 11 points).
* Who Wins?
p.dog-name { color: green; } wins because it has the highest specificity of 11 points.
.dog-name only has 10 points, and p only has 1 point.
So, the color applied to the <p class="dog-name"> element will be green.
* If two rules have the same specificity, the one that appears last in the CSS file takes precedence.

Example:

css
Copy code
p.dog-name {
  color: green;
}

p.dog-name {
  color: blue;
}
In this case, the second rule wins, and the color will be blue.

