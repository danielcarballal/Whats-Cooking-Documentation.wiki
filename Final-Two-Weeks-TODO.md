So our presentation is on 4-12, and we want some real data, so we should really be done by 2-12 so we can coerce a few friends into using the website. 

# Must do tasks

### FIXED Fix the "Add platter" assignment. Currently new platters are given no platterId.
* David, could you check on this? PlatterId's need to be primary keys, but no other restraints.

###  Fix rating system. Currently new ratings do not seem to be put into the average.
* I will look into this.

###  Add extra input box when rating platter to include more descriptive details, such as sweetness, sourness, bitterness and maybe even things like veggie dish or whether it is meat or fish based.
* David, since you did the UI for the stars, could you add this in? Since you moved all the code for this into returnResults.php, I would continue to work there. POST just like you did with the rating after submission.
* Laura, could you come up with a good schema with representing the dish palettes? We have a palette relation in our DB, but this might get messy since we need palettes for both users and dishes. Maybe make two relations? Also, when a user rates a dish, note that two tuples need to be updated, one for the user and one for the platter.

###  Give platter recommendations on the index.php page
* This should be pretty easy. Look at the user's palette, and find a dish with a similar palette with a high rating. Since we are a bit late in the game to be dealing with image storage, I think a nice touch would be if we included a picture of the dish, but a nice shortcut would be to just return the first hit on a Google Image Search. 
* Margie, it would be great if you could look at this. Tell me if you need any help with the Google element. I might start outlining the HTML.

###  Data visualisation 
* Use D3 to do data viz on the palettes for each user on the profile page.
* Margie, since you said you have used D3, try to come up with a general idea for this. I was thinking some sort of radial chart would look good, but use your best judgement.

### Allow for Costs to have non-integer values.
* Margie, you did the constraints, so could you fix this?

### Review system
* We discussed having some way for users to leave comments on individual dishes. Should be pretty simple stuff, but will require its own file. We have the relation and everything set up, so it should be 90% front end stuff.

### Fixing directions of a lot of buttons.
* A lot of buttons go to pages that don't make sense and/or don't keep PHP parameters properly. I'll start doing this, but fix any bugs you may see.

* Since this is non-essential, anyone can work on it when they have finished their other stuff.

As always, let me know if you are bottlenecked by something. Good luck, and let's get this thing done!
