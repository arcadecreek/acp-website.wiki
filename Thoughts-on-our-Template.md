I'm not a huge fan of templates necessarily. There are a lot of templates available, and used incorrectly they lead to ugly and unhelpful websites (I'm looking at you, Squarespace). A website can be a lot of fun to build, and plug and chug website templates take a lot of the fun out. However, they can be a great starting point to build from and improve upon. They can also help you improve your own skills, because you can learn how other experienced developers do things (they can also show you how _not_ to do some things too). 

So, because we want a website up and running in relatively short order, and because a lot of you are new to web development, we're starting with a template. This template is made by the same developers who made the UI kit I used to set up the dashboard, so a lot of similarities exist. However, I want to warn you about some of the peculiarities of this template.

* Templates often overdo it.
<br>Since they try to offer a lot of options to cover a lot of different scenarios, they often become bloated with too much code. Lots of the code won't even apply to our project. As we move forward, we will want to try to trim out much of this bloat. (The CSS regarding headers alone in this template was over 300 lines).

* Templates don't always use the best practices (or _your_ best practices).
<br>Template writers write code in their manner. This doesn't always mesh with your code-writing manner (or in fact, best practices). With our template, the developers use a lot of "convenience classes" to quickly add CSS rules. For example, the class "p-t-10" sets the top padding of an element to 10 px. This is handy, but quickly leads to complex and unreadable code. Plus, you have to learn and remember all the convenience classes; easy when you wrote them, harder if you didn't. We would like to (over time) extract out these classes and replace them 

* Specificity conflicts.
<br>A widely held rule of thumb is that CSS selectors should never nest more than 3 levels deep. Ex: `nav > .header > .menu` is ok, `nav > .header > .menu > ul > li > a` is not. Template developers may not always follow this convention, and this may lead to frustration as you can't figure out why your style updates aren't replacing the template's. We fix this by slowly replacing their terrible code with our better code.

We'll cover how we go about improving on the template in more detail soon.