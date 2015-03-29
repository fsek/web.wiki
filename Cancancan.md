###Receiving ```ForbiddenAttributesError```
Check to see the name of your strong-parameters method.

Ref:
https://github.com/CanCanCommunity/cancancan/wiki/Strong-Parameters#by-model-name


###Receiving ```RecordNotFound```
Not finding the record - are you using a special action for finding objecs, for example ```find_by_url```?

See this:
https://github.com/ryanb/cancan/wiki/Authorizing-controller-actions#custom-find

###Define Ability with hash of conditions
```can :manage, Candidate, profile_id: user.profile.id```

Ref:
https://github.com/ryanb/cancan/wiki/Defining-Abilities#hash-of-conditions

###Define Ability with block
>Lätt i cancan. Bara skicka en stänging (block) till can och returnera bool.§
```can :modify, Council { |c| user.should_be_able? }```
https://github.com/fsek/web/issues/67