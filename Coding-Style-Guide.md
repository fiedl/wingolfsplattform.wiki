
We should define common coding standards aka a coding style guide.
There is quite a complete Ruby Style Guide [here](https://github.com/bbatsov/ruby-style-guide). Unfortunately it has little to say about Rails specifica.

Another one can be found [here](https://github.com/copycopter/style-guide),
but it contradicts the first one on a few points.

JRe: The second style guide linked above avoids rspec DSL elements like `its, specify, subject`, which I'm actually quite fond of. The first google hit to these items paints [another](http://eggsonbread.com/2010/03/28/my-rspec-best-practices-and-tips/) picture. Personally I'd prefer using those. Also all ruby code I've seen adopts the rule mentioned in the copycopter guide where opening parantheses `(` and brackets `[` should not be follwed by a blank ` `, and respectivly the closing elements `),]` should not be preceded by one. I think we should adopt this rule, especially in the open source parts.F