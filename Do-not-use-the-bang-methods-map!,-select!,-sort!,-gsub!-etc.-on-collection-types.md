In ruby, unfortunately all collection types are mutable, i.e. arrays, hashes, strings, sets. So for some operations on these types we have bang versions which work by clobbering the object they are working on, sometimes using a little less memory or even going a bit faster.

E.g. ``array.select!{ ... }`` would be the same thing as ``array = array.select{ ... }``. The second version has the same time complexity as the first but may use slightly less memory. Usually this is totally insignificant. Also they can be optimised to exactly the same code, unclear if ruby actually does this but it should.

These methods can cause silly bugs if someone else also has a reference to the object who doesn't expect it to change. Also, since constants are not actually constant in ruby, it's easy to clobber constants by mistake, which will leave you very confused.

In general, avoid the bang methods and instead explicitly assign the object if that's what you want. Unless you are sure you need the performance hack. Hint: you don't.