When you have a foreign key in your table (e.g. users.profile_id) then it is **very important** that it ends with _id.

Why? Because otherwise they take up the name that should be used for the association.

Let's take an example from our codebase:

```
mysql> describe councils;
+-------------------+--------------+------+-----+---------+----------------+
| Field             | Type         | Null | Key | Default | Extra          |
+-------------------+--------------+------+-----+---------+----------------+
| president         | int(11)      | YES  |     | NULL    |                |
```

Do you see the problem? Then we have to do something silly like

```
class Council
  has_one :president_assoc, :class_name => :Profile, :foreign_key => :president
...

council.pressident_assoc
```

Or even worse (this makes eager loading impossible).

```
president = Profile.find_by_id council.president
```

When we would like to just say

```
class Council
  has_one :president, :class_name => :Profile

council.president
```

There is also a second reason which is **because rails**. This is one of many cases where the framework has a strong opinion and it's just not worth it to fight against it.

Therefore, we should move all our foreign key so that they are named assoc_id where assoc is the name of the association.
(Written by @jforberg, #119 https://github.com/fsek/web/issues/119)