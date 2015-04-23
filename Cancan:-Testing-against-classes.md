Maybe you know this but to be clear:
```
can? :modify, PermissionsPost
```
Means 'is there *some* situation in which user would be able to modify *any* permissionspost'. So as long as the user can modify a single instance, under some set of conditions, this will be true. A common error is to think it means 'can user modify *all* permissionspost'.

It's always better to test against a specific instance if you have one. This is the way cancan is meant to be used. It's OK, even recommended, to make a new object just to test against, e.g. in this situation I would do:
```
can? :modify, PermissionsPost.new(:post => @post)
```
Which then answers the question, 'can user modify a general permissionspost *given* that the post is @post'

This would allow you to restrict access to only specific councils later, without any changes to the views, controllers or anything except Ability. Maybe you never need this flexibility but it's good style and there is no reason not to do it.

**The moral of this story:** Always test against the most specific instance you can think of. Make one up if you don't have one.