Prior to each commit be sure to obey the n commandments of committing to the Aloha Editor core:

1. obey **coding guidelines** http://aloha-editor.org/builds/development/latest/doc/guides/output/style_guide.html
1. write JSLint compliant code
1. write **JSDoc** for every method you touched during your implementation
1. write a **human-readable :) [[changelog]]** entry that describes your change
1. add a **qunit test** (if it makes sense) and/or document the **steps to manually test it** (in a separate guides page)
1. test your changes in Internet Explorer 7, 8, 9 and the latest Firefox and latest Chrome
1. document your changes in a **guide**
1. include this list in a your **pull request**

# Pull Request Rules

1. Create separate branches from which you create a pull request. This has the advantage that you don't pollute your pull request branch with multiple commits. Once a branch is polluted with many commits it is very hard to merge it. 

We suggest creating branches for hotfixes, docu changes and for each new feature or changed feature a new branch. If possible those branches should always be branched from upstream.

1. Do *not* pull your own pull requests ;)

1. Add the commit checklist at the bottom to your pull request.

1. Avoid merge commits - try to keep your local branches clean and uptodate. Use git rebase if needed.