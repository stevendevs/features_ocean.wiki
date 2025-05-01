## PART 1


hey what's up everybody welcome back to my channel you're watching Indigo Tech tutorials in this video I'm going to
show you how you can build a chat platform like Discord using Ruby on Rails which is my favorite web
development framework so if you're excited to watch a video like that and to come with me on this journey stay
tuned we're going to get right into it so let's just go right over here onto the desktop I'm going to start off by
opening up the terminal and I'll just zoom in here see can see that and first of all I'm going
to verify that I have Ruby and Ruby on Rails installed so we can do that by typing in

```
ruby -v
```
 and yes I'm on Ruby
3.41 which that's good that's the latest version that came out in December we're
actually right on Christmas now I'm also going to check rails so I'll do rails to check the rails version
```
rails -v
```


 which I looks like we're on reals 8.01 which is also I think the latest
version there might be a newer version but that doesn't really matter as long as you have reals 8 and Ruby 3 and
higher uh you're good to go those are pretty new versions all right so now that we have
that verified let me just clear out of here and let's generate our new rails app so to generate a app using Ruby on
Rails we can use the rails new command so we'll just type in

```
ruby new discord-rails -d postgresql -c tailwind
```

  rails new and then we can put the name of our app so I'm
going to do Discord and actually I'll just say Discord D rails
now we can set any other options that we want to have like CSS framework or database so usually what I do is I'll
set the the CSS to use Tailwind I'll say- C tailwind and then I'll set the
database to post resl you really don't need to use post SQL for database but I
always do because it can come in helpful later like some platforms that you might host on they support postgress right of
the box so it makes it a little bit easier when it comes to deploying your app and hosting It Anyways these are all totally
customizable you could use bootstrap instead if you want but this is the setup that I'm going to go for so now
that we have our options configured I'm going to press enter and this will go and generate our brand new
app so I'll give it a second and let it go through the generation
step and it's going to be installing everything that we need including Tailwind we have the JavaScript library
called stimulus JS look just like that it's totally done oh by the way there's
a new version of twin that came out version 4 so that's what it's going to use out of the box which that's all good
so now that we have our app generated we 

```
cd discord-rails
```

can CD into the app just like this which
oops it's not Discord app it's Discord rails there we go and then what I'll do is I'll just open this up in my text
editor by pressing code dot although actually the first thing
that I'm really going to do so I'll close out of this let's just see if the app works so to test if our app is
working after we've just generated it you're going to want a CD into the app like make sure that you're inside of the folder and then we're going to type bin
slev which will run that command to start our app and the reason why we're
doing 

```
./bin/dev

```
is because I have Tailwind if you didn't do Tailwind it would just be rails s so that's kind of
like an important thing to know if you're new to rails the only reason we do bin dev is because I  use tailwind and
if we actually look at what that command does

```
#!/usr/bin/env sh

if ! gem list foreman -i --silent; then
  echo "Installing foreman..."
  gem install foreman
fi

# Default to port 3000 if not specified
export PORT="${PORT:-3000}"

# Let the debug gem allow remote connections,
# but avoid loading until `debugger` is called
export RUBY_DEBUG_OPEN="true"
export RUBY_DEBUG_LAZY="true"

exec foreman start -f Procfile.dev "$@"
```

 you can go into your code go over to bin in the dev file and what it's
actually doing is it's just like setting a couple variables here and then it's going to start a server with Forman so
Forman is a library that allows you to I guess like run multiple processes at
once so that's why people like to use it and you'll notice that it's using this- F command to set the Pro File d
so that's where all of our like server uh like which that's where our config
for which servers are going to be running when we do Bin/dev so if you want to take a look at that it's going to be
in the main level of your folder and right down here at



```
web: bin/rails server
css: bin/rails tailwindcss:watch
```



 procfile dodev you can take a look at that and we have two
servers so one for web which is just doing rails s and then one for CSS which
is rails tail CSS watch which means whenever you write new new code with Tailwind it's going to automatically
compile it and make it work because that's kind of how Tailwind works is it only includes the classes that you are
using in your app and there's kind of like all this stuff to think about so that's why we end up just putting it in
this proc file but if you already had just run your config you don't even have
to worry about all that stuff because it's already set up now we can go and verify if it works by opening the
browser and then heading over to Local Host col 3000 and the first thing that it usually
says is that you need to create the database

```
rails db:create
```



 and that's because we're using post SQL so first of all we need to
create the database but there's always this useful button right here that says create database so you can just click it
right there and now that you have that completed we should see this rails screen which means that everything's set
up in our app we're ready to start coding
website so usually what I do in these videos is I start off by just building a home page but I don't really feel like
doing that for this video so rather I'm just going to get right into the core
functionality of the app and in this video we're building Discord so Discord
is a chat platform so of course the first thing that you have to do when you go to Discord is you have to sign in or
sign up for an account and then after you get your account you can either join the server or create your own server so
that's the first functionality that we're going to start building so yeah let's just straight up do that so what
we're gonna want to do is the first thing I'm going to add is users and to build a user system like user
authentication user accounts the easiest way to do that is to use a gem called
devis so I've been using devis ever since I started building websites with rails and it works so well it's trusted
by just basically everybody in the rails Community there's a lot of big companies that use it so yeah device is pretty
straightforward and it's super easy to set up I'll show you how to do that so first of all let's
go into the terminal and I'm just going to clear that for a second and let's add the device gem by running bundle ad
device 

```
bundle add devise
```

so once we run this command it's going to install the device Gem and it's usually really fast so the next thing we
can do is 

```
rails g devise:install
```



install which this is going to install all the basic
things for device like adding the initial setup and you'll see what it does just creates two files really the
initializers and then the locals it's also going to tell you that you should do a couple things like you you need to
have a route for your app but we we haven't set a route for our app yet so we're probably going to do that next it
says you all should you also should have flash messages we don't have that set up either I guess we can add these flash
messages because that's pretty easy all we have to do is just copy 
```
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p>
```

this flash message code go into our app and let's
go over to the app views layout and I'm going to create a new partial so to do that I'm going to create a file
and I'll call it uncore alerts. html.erb and the reason why I'm putting this in the partial is just so that the code
will stay pretty clean because now I'm going to go over to the layout's application file and that's where I'm going to actually render the alerts so
usually you put the alerts at the very top of the body so we can just render our partial
right here and we're going to have to specify the full path so it's going to be actually not the full path but
inside of the views whatever the path is so it's inside the layouts folder


``` 
 <body>
  <body>

   <%= render "layouts/alerts" %>
    <main class="">
      <%= yield %>
    </main>
  </body>
```


 and then it's the alerts file so you can
just simply write it like this render layouts alerts and it's going to find that partial and render it into our
app all right so the other thing is that we don't have a homepage we don't have a
route for our app yet so that might be something that we want to think about I think what I'd probably do is I would
just create a dashboard controller so maybe you like when you're signed in you
have a dashboard if you're not signed in it would just automatically redirect but that could still be the route so let's
quickly create our dashboard controller so I'll do this by simply typing BSG
controller dashboard and then I'm going to put a show action so now that we do that we can
just press enter and it's going to create our dashboard controller with the show action


```
rails g controller dashboard show

```

 and then what I'm going to
do is I'm going to go into our code and I'm going to head over to the config routes to
RB and what you'll notice is that it set this get for dashboard SLO but we're not
really going to use that route because that's actually like the full route we don't want to use that instead I'm just
going to delete this

```
  get "dashboard/show"

```

 and I'm going to go down to the route and uncomment this and set this to go to the dashboard
controller and the show action 
```
Rails.application.routes.draw do
  get "dashboard/show"
 
   root "dashboard#show"
end
```


then what I'll do is I'll save
this go back into the terminal and run vdev and now we should be able to go and
reload our app in the browser and you'll notice that we do see the dashboard page


```
  ./bin/dev

```

that's awesome we've already had we already have a dashboard view in our
app all right so now that we have this dashboard page created we're not going
to really mess with that just yet what I'm actually going to do is I'm going to continue on a device
setup so now that we have we finished the Necessities that it needed ex
setting the root adding the alerts now what I'm going to do is I'm going to generate the user model because
we haven't done that yet so to generate that we're going to type 
```
rails g devise User
```
 and
we're going to put the name of the model and I think I'll just call it user just keep it really simple then we can
press enter what this is going to do is it's going to add the route or actually add the routes for signing in as a user
signing up it's also going to add the user model and finally it's going to create the database table for
users so to finalize this all we have to do is migrate the database 
```
rails db:migrate
```


with rails DB
migrate and we now have users in our app okay so now we'll go ahead and
restart the server and we can go back to the browser give it a Reload and you'll notice that nothing has changed but if
we go into the URL and head over to 
```
http://localhost:3000/users/sign_up

```


 in you'll notice that we
do have a sign in page page although one thing is that sign in page is very ugly
by default with theise like you basically can't even tell that this is a sign in page it's just like a bunch of
random text and kind of like invisible Fields so what we can do is I created a
gem to kind of fix this problem and to create a default starting point for
devise user accounts but styling it with tail and CSS so what we can do is let's
go back in the terminal and I'm going to add my gem so we're going to do


```
bundle add tailwind_devise
```



device this is going to add the Tailwind device Gem and then finally we can run
rails G Tailwind device views 




```
rails g tailwind_devise:views
```




to generate those views now if you don't
want to even use Tailwind or you just want to style it yourself there is the option to just run rails G device colon
views this will what it'll do is it'll copy the blank views like for all of
this stuff into your app and then you can Pur L customize it but I think if you're already using Tailwind device or
if you're already using Tailwind you might as well just use my gem because I it saves a lot of steps of having to
customize each of these Pages cool so now that we have that let's just go ahead and restart the
server and we can check out our views for sign in now after adding the tail in
Dev gem so already it looks a whole lot better we have it centered has a border
and everything and a nice button so I think it looks pretty good although one thing is that the fields
are really small that's one thing I noticed is in the new version of Tailwind they don't add the form styling
by default so there's supposed to be this plugin for Tailwind that's called like forms and it makes these fields I
guess like look a little bit better and I was relying on that in the gem so I want to see if I can add that
back so I'm going to look up add forms plugin to tnd for
cuz it looks like it
changed it says it isn't available in V4 that's
silly see let's
see yeah honestly I have no idea how do we do this
everything resides in the app CSS file all right let's see if I could have one of those let's go to app assets we have
a Tailwind application file okay and we're importing Tailwind
CSS oh we also have a Styles Sheets file application that's just blank that's interesting how would I add
the plugin for forms it's saying that you could add it like this at plugin T1 CSS forms so I'll
try to add this into our code although already I'm getting some errors I don't think it likes
that wait but when I reload it actually worked guys it worked see now these fields are way
bigger so I guess that's all you have to do and then you can just ignore the highlighting that happens with vs code
because this does work okay that looks pretty good so now if
we're going to create an account it should work so I'm just going to create a little test account and verify that
this does work so we signed up and then after signing up you get sent over to the dashboard page so that is perfect
that's just how we want it to work although one thing is that there are a few things that Discord has that we
haven't implemented in our app yet for example the biggest thing that I was thinking about is the username of course
you have to set a username when you're setting up for Discord and that's what people are going to see as like your username name they actually have a
display name field too so you might have two like a display name and a username but we could keep it simple and
just use a username for now so I'm actually going to sign out
and to sign out we don't even have an option to sign out so I'm going to quickly add a link so I can sign out so
to do that let's go over to the app views let's just go to the layouts application and let's might as well just
put a little nav bar in real quick what I'll do is I'll render another partial over the or on top of the alerts I'm
going to call this now bar so we're going to render layout SL navbar and
then we're going to need to create that matching partial file so over in the layouts folder I'm going to create a new
file I'll call thisor NAB bar. html. earb and inside of the Navar I'll just
add very very simple code I'll say with full give it like a height of 16 and
I'll give it a dark background just so we can see it right now I'll also do a flex justify
Center then what I'm going to do is I'm going to have a second level div inside of it where we can add a Max width I'll
say like Max width 5xl and I'll do actually we don't need to do MX Auto because we're already using Flex to
Center this div but what we can do is we can add flex and I'll say item Center
and justify between which means whatever elements are inside of this div it's going to push it to opposite sides so
inside of the div what we'll have is we'll first have a link just to like go to the whatever the root path is so
usually that just says like home and this will go to root path or you can just put
slash so if you wanted to do like string slash that would work too or we could just say root path like this and then
I'll add just a little styling and then let's go ahead and reload and make sure that this is even
up correctly all right and it's totally working just like how I expected it so if we click home that would bring us
home and then what I was thinking is for right now I'll just add a little button to sign out so what we'll do is We'll
add a link to say sign out and this going to go to
destroy user session path this will destroy the user session and sign them
out and as far as styling I guess I'll just do like a
little let's do a gray background some
padding rounded although this is definitely extra we don't need all of this because I'm probably just going to get rid of this button anyways once we
continue in the series or continue in the video I guess and then what we're going to need to do is to make this actually create or to
make this send the correct request that device is expecting we have to change
the turbo method to send a delete request instead of the default get request that a link usually would send
so to do that I'm going to set the data to an object and then inside of that I'm
going to set turbo method to use delete as the request type that it's going to
send that's really all we need to do so if we go back in here and then click sign
out it actually did sign us out successfully as you can see on the alert
although the sign out button is still there that's just because we haven't put any like double check that you that we
only show this to users that are signed in but we can quickly add that by adding to the end of this link to we can just say
if current user and then we reload we'll see that the button is not there because it's
only going to show up if there is a current user that's signed
in all right so the next thing that I'm going to do is I'm going to extend the
device form to allow a username as well as the email and then we can even extend
the login section to allow signing in with either username or email that's a
pretty standard thing to do so first of all what we probably want to do is we want to block off or we want to restrict
this dashboard page to only the users that are signed in so we still haven't done that yet and what we can do to fix
that is go into our code and let's go over to the controllers and let's just go to the application controller and I'm
going to add a before action at the top so we say before action authenticate
user just like this and that means that any controller or action inside of our
reals app will now be restricted to only signed in users so if you're not signed in it's going to redirect you to the
signin page and we can take a look at that working by just reloading our app
and you should see immediately we get this message that says you need to sign in or sign up before continuing and it
brings us to the login page so now that we're here I'm going to go over to the sign up page the create an account page
and I'm actually going to modify this to allow a username field as well as the
email so to do this we have to add to the permitted parameters for
device so I'm just going to look that up real quick because probably the easiest way to find that
answer let's look up add device username and this guy seems to have a good
tutorial uh it was a couple years old but things really haven't change that much for
device like not a bit so let me take a look let me scroll through here so this
is the part that we're going to do is this section right here we're going to
actually I'll just copy all this code and drop it into our application controller and then I'll kind of walk you guys through so you can see what's
going on all right so now that we have the code in the controller what we're doing is we're saying a before action we
are doing this custom method that we created but we're only doing it if fits the the device controller so we're not
going to run this on like every action in our app because that's not really necessary it's only needed if it is the
device controller and now another thing to note is that we're putting it inside of a protected method instead of private
that's really important because protected means that the controllers that inherit from this application
controller can access this method but if it was inside of a private they would not be able to access it and it would
just get blocked off so you need to make sure it's only in protected not in private if you're going to have any private methods just make sure to put it
underneath like that but right now we don't need any private methods and yeah
not at this point so now I'm going to check out the code inside of our method so what we're doing is we're permitting
two different things well actually we're permitting the same thing except for
we're doing it for sign up and account update so this sign up is like the initial ual registration of course and
then account update is when you're updating the account and now we can set the keys that you want to permit so
really you just have to add any additional keys that aren't the initial keys so for us we're going to have a
username so I'm going to replace the name with username and now this is what the final code looks like so we're
running this before action which is going to configure our additional settings to set the username now
actually we don't have a username field on our mod model so we're also going to have to add that
username uh and we can go and do that right now by going into our terminal I'm
going to stop the server real quick and I'm going to run a migration command so I'll say realg migration and we're going
to do addore username to users then username will be type
string we could also make this unique right now if we want to make sure that usernames are unique but one thing
that's is actually that that Discord doesn't do unique usernames instead they
give you a I think like a four number digit like some some amount of digits at
the end of your username to make sure that it is unique so that's something that I want to add also so we might want
to add that field too so we could have our username string and then we could do space and add the migration for the
numbers so let's just say like user
user numbers let's just call it that and this could be type I guess
integer and then we're going to have to figure out some way to validate this to make sure that it is unique but for
right now I think this looks pretty good so we're going to add these two Fields the username and the user
numbers and after we've done that oh yeah if you want to check out the migration make sure that everything is
correct you can just C that file real quick and see what we're adding so we're adding a new column there actually two
new columns to the user table we have the username and the user numbers so that looks good to me now we can just do
ldb migrate to migrate the database and we can restart the
server all right and I'm going to go back to our code and still nothing is different but we have the whole setup to
pass a username through the signup form so at this point all we have to do is add an additional field to the form and
it will work CU it's expecting a username now so what we can do is we can
go back into our code editor and I'm just going to close out all the stuff real quick let's head over to the app
views and let's go to devis registrations new and right underneath email I'm
actually just going to copy this field to make it a little bit easier and I'm going change it from email to
username and then for the field it's just going to be a text
field and we don't need autofocus because autofocus is usually just for the first item to tell the browser like
which you know form which field to snap onto when it's loading the page we're also going to change autocomplete to
username and that's really all we have to do that looks pretty good we can reload and now you'll see that we have
the username field on our form so that's awesome and then if you want to make sure that the uh user settings page also
has that we can go go ahead and copy this field over to registrations edit real quick just like that and now you'll
be good to go for signing up and also editing the accounts so what I'll do is I'll come in
here and I'm going to test this out by creating a new
user just going to fill out this information and then for username just do
Indigo and I'm going to fill out my password and sign up boom just like that we've signed up
now I can't really tell if I have a username yet so what we can do is let's put the username up here in the nav bar
to tell if we are signed in and if we have that username so to do that we're
going to go to the Views layout snapbar file again and I'm actually going to
create a div around the sign out link and that'll just hold all of our elements that are on the right side app
bar so we'll just do div I'll give it a flex item Center
Gap four so that should space it out enough and we can just close out that
div and then what I'll do is I'll move this if current user to outside of the link and I'll actually just wrap our
whole div say if current user and I'll indent
this and we'll add the end so we're only going to render this
content if this check passes so this is a cool thing you could do with embedded Ruby where you can you just do a if
statement and then if there's no current User it's not going to show any of the content here and inside of here last
thing I'm going to do is I'm going to add a
span let's do a little bit of stying and then I'll print
out the current user. username I'm going to reload and boom we
got the username showing up so that means it did work we were able bble to create our
account and we have a username so the one thing that we didn't
handle is setting the numbers that's something that I would want to do right away so to set those user numbers uh we
can probably just go to the models user. RB and I can define a method here so I'm
actually going to add a private section now we can create a method that's going
to be set user num and this will get run I
think probably just before validations because I'm probably going to add validations to make sure that the user
numbers are correct so we can say before validation set user numbers and then
inside of here we can say self. user numbers equals well whatever the numbers
would be so we're going to need four different numbers that are unique that
are not taken by anybody else so I don't even know the best way
to do this that's where it becomes kind of tricky because we have to check first of all the
username so what other users have the same username and then what numbers they have so it becomes kind of tricky but I
think we can probably do some sort of query in here I don't even know if this is the most optimal way to do it you
guys are always free to do your own solution but let's just say like
other users so I'm going to create a new variable like other users same
username and I'm going to set this to a query which is going to say user.
whereare username is going to be username all right so we're going to
find other users with same username and what we can do is we can
grab what should we do I guess I'm almost thinking that we could start at like one and then every time a new user
signs up with the same username you just add one to that number that actually might be a great idea now think about it
so all we have to do is do do count on these so the other users with same
username just do do count and we could do plus one that sounds pretty good to me that
seems like a fair way to make sure that you know whenever you create an account you should have the right amount of
usernames or the right amount of uh the right number that's unique so this seems good and what I'll
probably do is I'll do when I'm do when I'm setting this before validation I want to add a if key so we only want to
run this if then we're going to add a I think this is called a Lambda it's
basically just a fancy way to have a little bit of code to determine if it's true or false for the if key so inside
of this the blocks or the the hash Keys whatever the squiggly
brackets we can check so we only think about it we only want to run this method
set user numbers if we don't already have user numbers to find so we'll say
if usern numbers. nil or we could also just saym and I think that's a pretty good
way to do it so now since we already have created the account and we didn't
run this code I'm just going to manually run this method and make sure that it works from the
console so I'll just stop the server real quick and open up the console with realc and I'll just say user. last.
saave and it should automatically try to create or set the user numbers but we
actually got an error undefined method empty for nil so I guess empty doesn't work because it's already like the user
numbers is nil in the database so I guess what we can do is we can we
can say presentent we can say if not so we'll put a exclamation point before we do this
code and it'll just check if not user numbers are present so if it's nil or if
it's blank or if it's anything like that then we can retest this but first we have to reload our console so there's
actually a method that we can run called reload with exclamation point which will reload all of our code so we get the new
stuff without actually leaving the rails console then we can just rerun that same code
Save the Last user and it looks like it did update the user which means that it
probably did work so I just want to check the user. last and see what we have so I'm going to take a look we have
user numbers check it out it actually said it two because we're using count do
count plus one just to be safe and I think that's still a good way of doing it so that's my user numers is two and
yeah that looks pretty good what I'll do is I'll exit out of here restart the server and then I want to display the
user numbers that's usually something to do in Discord so like right next to the username we'll just do pound sign and
then the numbers so I'm going to go and Implement that inside of our code so let's go over to the Views layouts
nowbar again and right here in this span where we're rendering the username I'm
going to go outside of the embedded Ruby for a second and just put a pound sign and I'm going to go back back into
embedded Ruby I'm going to do the current user user numbers just like that and if
we reload we should see our username plus the numbers that we have and I
think if we create a new account it should automatically get a you know a
new number so I'm going to test that out real quick by going to
incognito loading up local host and then creating a new user account
so let's do that real quick I'm going to use the same username
Indigo sign up okay wait that's so weird okay now now
we get the number one which is interesting and I think I know what's
happening because inside the user model we're running before validation so what would happen is that if there's no users
with the same username it would actually come out nil but you guys might be thinking wait it is the same username
Indigo Indigo but there is a slight difference on the left side the I was
capitalized and on the right side it's not capitalized so what in our query we're not handling
capitalization which means that yeah this is not working right now so if you
wanted to handle capitalization we have to do a more fancy query so I'll show you guys how to do that because we
definitely do want to handle capital cap ization I think if you have the same username but different capitalization it
should still be like the same username so let's go ahead and handle that by instead of setting our query
with keys I'm going to set a string and we'll say where username is like and
then we could do a question mark So when you do question mark it
means that you're trying to do interpolation in your query and this
makes your queries way more secure cuz it
prevents uh like some sort of hacking I forgot the word for it now like but basically if we had
just you know rendered username some guy could technically hack the query and get
anything that they want out of this so it's always a good idea to just do this safe interpolation which basically just
means use a question mark then we'll do comma put another string we can put whatever data we want to put into that
query so I'm actually going to do double percents which I think this means like
check from the start to the last like it it makes it more specific I think that's important and inside of it I'm going to
do a string interpolation in Ruby and I'll just pass in username and I actually want to lower
both of these so we can go lowercase for each one and to do that we can just wrap
this in the lower so we do lower username and then lower the question mark and I think this should work pretty
well so I'm going to go ahead and test this in the console so I'm going to open up RC and
I'm going to set username equal to Indigo that's the user that I have and then I'm going to run this query and see
what happens and boom just like that we have the two users even though they had different capitalization our query did
work that is just awesome so I'm going to exit out of here and I think we're good to go guys that
was just like one little small thing that I noticed not a really big deal but
it could be important later yeah I think from now from now on we're good to
go okay so now that we have our user account set up and we're able to sign in
we also have the whole user numbers thing configured that is really awesome
and now we're going to move on to the next step which is going to be users having the ability to create servers so
that's something that we haven't done yet and what I'll probably do is I'll just like change the styling on this dashboard page to make it look a little
bit more like how Discord or like a chat platform might be so I'm almost thinking
we'll have like a sidebar where you can view all your servers and then you'll have kind of the rest of the space will
just be for the active chat that you're inside of yeah this will be really cool
so I'll probably just the first thing I'll do is just create the new server model and to do that I'm going to do a
scaffold because when you scaffold it makes everything way easier it will
generate all the views that you need like the basic views and of course we are going to want to customize them but
I think scaffolding just gives you pretty nice Head Start so let's jump right into the terminal I'm going to
clear this content out and then let's set up our scaffold for the servers model so what we can do is we can run a
reals G scaffold and then you'll put the name of your model that you're going to generate
so I'm going to call this server and a server is going to have all these different attributes that now we're
going to have to think about so the first thing that's really basic is just the name so the name of the server which
will be a string by default and then a server will have an owner so actually
the layout for servers is it's going to be there's an owner of a server and
there's also members of the server but both of those are still going to use the user model and so we're going to have to
use a little bit of rails magic to make that work and I don't want to just say like you know server belongs to user I
want to actually say server belongs to owner just so that's way more readable in the code so let's just add that owner
belongs to just like this and then we'll handle the members later because that's kind of like an additional table that
will add to allow users to join a server so I think this looks good I
don't really think there's much else that we could add to servers right now so what I'm going to do is I'll press
enter to generate this and it's going to do a bunch of stuff it's actually going to create the migrations the model the
routes the controllers and everything so that's what I like about scaffolds but now one quick thing I'm
going to do is I'm going to go and edit the migration because right now it's going to look for an owner model or an
owner database table but we don't have that so we're going to have to slightly change our code so to do that I'm going
to open up our code editor and go over to the DB migrate folder and then we're going to go to the latest migration
where we have this migration setting that belongs to owner no false and really the important thing here is
changing the foreign key so right now we just say foreign key true but what that's going to do is it's going to
create this whole thing where it's looking for an owner's table when we don't have one so instead we can add
some early brackets and inside of here we can say I think it's two table
although I'm not sure it's either on table or two table there's like I can
never remember this I'm going to guess it's two table and then when we migrate it should tell us if that's wrong or not
we're going to say for and key two table users so now it knows that it should look for a user's table instead of an
owner's table now we can go back into the terminal and run reals DB migrate do
migrate the database and there wasn't any errors so I think we did do that correctly so that's perfect so now I'll
just restart the server with b/d and I'm going to quickly go and check out our
app models server. RB and oh yeah there's definitely something that we
have to change here so right now it says server belongs to owner and in reals it's going
to look for an owner like an owner model but we only have a user model so to
switch that up we can say I think class name user so now it knows it's not
looking for an owner model it's actually looking for a user model and now we're going to go over to user.rb and we're
going to add a has many so that we can link the
servers to the users so what I'll actually do is I'll say has many owned
servers so these are the servers that a user has created you could also call it like created servers but I think owned
servers makes sense since we have that owner attribute and we're going to also
have to set the class name here to go to the server model because we're not looking for an own servers model we're
looking for just a server model and then I think sometimes you have to say the
foreign key so like what foreign key did we use and if you guys remember in that
migration the foreign key is owner ID so I think we just say like owner ID possibly
right here um yeah although we can totally
make sure that this works there might be something else that we have to add but I'm going to quickly verify this by stopping the server I'm
going to clear this I'm going to go into rails console and I'm going to go to the last user and I'm going to try to load
up the own servers and see if we get an error so it looks like there's no error
but I think this actually does work although we're going to have to test this out by creating this server so I'm going to restart and go
back into our app and let's go ahead and style this dashboard page a little bit better real quick and then we can add in
the link to creating a new server all right let's go ahead and
start working on the styling for this page so the first thing I'm going to do is just go over
to code I'm going to close all these real quick let's go to the app views
dashboard show page so right now we have this basic little like title and text
that's just default in the dashboard what we can just do is delete this real
quick reload and now we have no content and what I want to do real quick is I'm going to show you how much space this
show page is actually taking so I'm going to quickly add a div and I'm going to try to take up the full space on the
Page by doing width full height screen so H screen and then I'm going to add a background color so let's just say EG
Indigo 500 let's close out the div and then I'm going to go and
reload and as you can see this is how much uh space that dashboard is taking
up so you'll notice that there's a bunch of padding on the edges and that is padding that's added inside of another
file so in the layouts application file we have this main container which is
wrapping the yield and inside the yield that's where all of our views are actually rendered so this is going to
add like some additional padding that we probably don't want cuz it's going to mess with our styling so what I'll do is
I'll just remove that main tag and make sure that this is like this
and also make sure that you have that yield because if you get rid of the yield well things are probably not going to
work and that's reload and now we have the full page you know getting taken up
by that div so that's great so now we can go into the show page and we don't really need this code
anymore what I'll do is I'm going to add a top level div which is going to be full width and why don't we do Min
height screen so it's going to be at least a minimum of the full screen then
we can add a background color so whatever background color you want to have for your site just say it's like BG
gray 700 see how that looks so now we have this nice like gray color although I don't like it that much go with a dark
Indigo instead I mean it's not bad
right it's not terrible it actually does remind me of Discord now that I think about it I think that's the kind of the
theme that they go for and then what I was thinking is we're going to add a sidebar which will take up like a little
bit on the side and that's where we can have the button to create servers and also you know viewing all your servers
that you have so what we can do is inside of this uh show inside of our div
that we created why don't we render a new partial I'm just going to
render I'm going to call this sidebar now I'm we don't have to specifically
set the full path at least not yet because we're rendering this inside of the dashboard folder it's going to
already look for partials that are inside of the same folder uh in contrast to the layouts if
you render anything inside of the layouts application you have have to hardcode the full path otherwise it's
going to try to use whatever path you have when you're rendering that specific controller so that's like one thing that
you you'll learn that as you keep going and developing your apps back to the dashboard show page if
we just say this render sidebar it's going to look for that partial with the same name so let's go ahead and create
that file which will be a partial so we're going to use underscore call it underscore sidebar. html.erb and then
inside of the sidebar file we can add a div class and let's just make this take
up a certain amount of width so it could either be like 64 96 or if you want to
do your own width this is just with Tailwind of course Let's Do height full
and I'm going to give it a background just so we can make sure that it's coming through so let's do BG gray
700 which should stand out from the Indigo so if you reload I don't actually
see anything I think it's because we're just saying height full but we might as well say like Min height screen just
like we did for the other one so it actually shows up so if we do that inight screen boom now we totally do see
it we have this whole like sidebar and I think it is kind of a bit a bit large so
I might reduce this to with 80 a little bit smaller all right there we go then
we can hop right into adding that link to create a new server so that's what I'll probably do right away and yeah I
think what I'll do is I'll on this sidebar I'm going to add Flex Flex call class let's give it a little bit of
padding and then I'm going to add a div for like the top elements although I don't know how many elements we're going
to really have up there doesn't even matter but let's do Flex with full and
then for now I'll just justify it at the end which means it pushes it to the right and inside of here I'm going to
add a link to this is going to be for creating new
server I guess I'll just call it create server as the text and then we're going
to do a comma and we're going to add the path to where that's going to go really that's just going to go to newcore
server path and then we could even add some quick
styling I'm just going to make it so that at least the text is a little bit lighter and boom just like that we have
a link although I might want to turn that into a button just cuz why not so
I'm going to add some padding some rounded and then we'll give it a nice background do blue background and boom
now we have a nice little button to create a server and if we click on that it actually brings us to the new server
form so that's pretty nice although I kind of want to Center this form because
I don't like how that's all the way to the left but that's just a small detail so let's go over to that uh form code so
that's inside the view servers so all of this code was generated by that scaffold that we did
and the page that we're on right now is the new page see new server page this isn't really that important though like
The Styling but it could be nice to fix it I guess if we just say MX Auto on
this div boom it already pushes it into the center a little bit and then if we do
Flex Flex call Item Center it should actually Center all the content inside
of it although that does some weird stuff right off the bat made things a lot smaller so maybe we don't want to do
that at least not yet so I'll just leave it on the MX Auto we can always get back
to this by the way but let's check the flow so when you click create server it brings you to this page and yeah we
don't really have to think about styling it too much because we can always change this in a second but one thing is the
owner field we don't actually want to show that owner field because it's going to be whatever the user who's signed in
and viewing the form is is so we don't actually need to show this on the page
so right away I'm going to go over to the serers form partial and I'm going to remove this owner ID
field reload and now we have this simplified server form which is just asking for the
name so if I wanted to say like this is my Indigo Tech server we should be able
to create it and right away we get an error owner must exist but I am I do exist so I guess there's a
problem in the way that our code is or the way that we're creating the server
in the controller so let's go over there and check that out so let's go to the
app controllers servers controller and I just want to take a look at the create
action because this is where we're creating the server and yeah right now we're just creating the server straight up by saying server. new instead of that
we want to create it off of the current user you could say like current user. owned servers so remember we added that
method and I feel like this should work possible it might not let's see great
server it totally worked so we just created our first server and obviously
with the scaffold we have all this like code that's not really important just
yet but if we go back to the homepage uh we can work on rendering the servers and
then we can handle like cleaning up all of these pages to make this look a little bit
nicer but yeah first I want to keep it simple let's go over to the Views dashboard sidebar and let's render all
of the servers that you own so I'm going to add a div a new div and let's add the flex
Flex call class Gap two then what we'll do is We'll add some
embedded Ruby let say the current user owns servers and let's order them I
created at descending so it means use the newest or show the newest
first like the most latest servers first and let's do a each
do server then we'll end this block and
inside of here we could just simply put this code although we might want to you know refactor this into a partial in a
second I'll just add a div some padding some rounded well actually
I don't know if I'm even add a background color really all we need to do is just straight up render the server
name we say server name just like that and then we could think of any styling
that we want so yeah that is kind of bland I'll probably add some like something at
least I'm going to wrap this the server part in a span now we have something like this and
then I can add styling onto the span at least make the color a little bit lighter and then if we do want to add
like a background this element let's do with full BG gray do a slightly lighter
gray so it sticks out and yeah that's not bad I guess but you know what I want to add some margin between this and the
button do margin top four and boom now we can see that this
is our server that we created right here so I think that looks pretty cool
and obviously if we go create another server it would show up it should show up on top because we're sorting it so
let's create another one say like my Indigo music server and if I press create server go back to home boom now I
have two servers showing up on the left so that's already pretty fun we haven't
even added in any functionality except for creating
servers all right so now that we have this little simple sidebar set up we have the option to create a server just
had an idea of one way that we could already clean up the UI of server form and everything and that's by using a
feature in hot wire called a turbo frame so if we put a turbo frame on our page
what we can do is when we click create server instead of refreshing the whole page going to a new route we can just
render this form right inside of this main dashboard so I'll show you guys how
we could do that so I'm going to go over to the dashboard show page and right next to the sidebar I'm going to add
turbo frame and add turbo frame tag and I'm going to call this
dashboard I'm also going to add a flex class on this top level div just so that
it positions the Side Bar on the left and the dashboard turbo frame on the right and if we reload we shouldn't see
any difference and now to get this button to actually trigger the request inside the
turbo frame we have to go over to the side bar let's go to this link and I'm
going to add a data key and I'm going to set the turbo frame to
dashboard so now when we make the request it is going to uh send the request and now you'll
notice that when we click the create server button it doesn't redirect the whole page but we do get this content
missing error and that's because on that new server form we don't have a a
matching turbo frame of dashboard so we need need to add that what I'll do is I'll go to the view servers new and I'm
going to wrap this whole div inside of a turbo frame let's do turbo frame
tag dashboard and then I'm going to think we have to add a block actually
so I have to add do and I can end it out here and now we've wrapped that form
inside of a turbo frame so when we click create new server it actually renders it
right here ins inside of dashboard so that's pretty awesome although The Styling does get messed up so I think
I'm going to change the styling on this div to just use like a fixed width so we
do Max width 2XL width full and let's see how that looks all right it's a little bit better we could
probably add MX Auto add some margin okay that didn't
work we could probably I mean we could definitely add a div that takes up the full width I
think and we can do Flex justify Center to push this form div into the center
just so we can get that more centered although that didn't work because I think with full it's probably not taking
the full width so maybe what we want to do is right here next to the sidebar add ative
and just make sure that this is actually taking up the full width I'm going to add Flex Flex call
class boom already there we go we get the form right in the center that's
pretty cool then what we could probably do is change this back button to cancel
and instead of going back to servers page because as you can see that causes an error because it's just going back to
the servers index we actually want this back button to go back to the dashboard page so it'll just reset the serbo frame
to an empty frame so to do that I'll go to the new page and then down here at this back to servers going change this
to cancel and I'm going to set this to just I'll do the root path that should
work now when we press cancel it just actually cancels out the server but if we want to create the
server boom we can create it although again it doesn't go to the right place
we actually get content missing error because it's trying to redirect to the server's index and that's because in the
controllers how we're handling the create action so I'm going to go over to the app controllers servers controller
and inside of this def create we have like all this code right here handling all these different
situations which I don't really think is that important because we're not trying to support a Json
API probably just remove all of this stuff and we'll say if it does save just
redirect to the root path simple as that and when we we reload we do see that we
got the server but let me try this again do server two create server and what
happens is oh now we get this eror unknown format that's because we have this in a respond to block so it's it is
expecting you to return some format so I'm actually just going to remove that
and then for the else let's just leave render new this and I'll get rid of the format
HTML and format Json and it should work a lot better now so if I go back to home
create another server press create boom now it goes back to the dashboard and everything kind of works out right the
only thing is on the left side I don't see the new server and that's because since we were navigating inside of a
turbo frame the rest of the content on the page did not get updated when we navigated and that is a feature but at
the same time we don't get to see our new server on the left so one way that we can get around that is is by going
back to the dashboard and what we can do is we can set Target top on the turbo
frame which means all the requests inside of the turbo frame will automatically Target the top level of
our app which means it would when you submit a request and it redirects it's going to redirect the whole page so it
kind of gets rid of like the reason why you might use a turbo frame but at the same time this
will work really well because then we can you know click create server have our form pop up but then if we do need
to create a server do that create server 4 boom now we get it updated on the left so I think
that experience is really
good all right so now that we got that refactoring done
for the create server button that now the UI pops up the form in center of the
page kind of like how we expected uh there's a few tweaks we can make of course because like the text
doesn't really match the background but that's just really small things I think I will do that real quick before we move
on to the next items so let's go back to the server's new form and I'm just going
to make it so that this title is a little bit lighter see all right that's already
better and then I kind of want to push it down too because I don't like how it's just way up at the top so what we can do is we can add some padding top to
this div now it's going to push it down a little bit we could also add a whole
background around these items if we wanted to so now when you click the
button oh the background actually takes up a little bit more space than I was expecting so I
think I want to put it on this bottom level oops let's put our background
color here and yeah now we kind of have like this little mode out kind of vibe but what we
could do is add some padding of course and some rounded just to kind of clean
that up and now when you click create server I think that's a pretty comfortable
UI the last thing that we could kind of add is for this label we can make that text lighter so I'll go over to the form
and on the label class and make this lighter
and boom already we've cleaned up that UI Bunch okay that looks amazing so let's move on to the next
thing which is actually opening up the the server that you created so right now
there's no way to really open up the server well actually there is if we go into the URL and go to like a specific
server you'll see that we can show the server this is just a basic show page that was added through the scaffold but
we really want to have happen is when you click on a server on the left we want to populate this turbo frame with
the server and you know all the content that would be inside of that server so let's see how we could do that
uh let's go over to the dashboard folder in the sidebar partial and let's just take a look at
what's happening right here so we are looping over the users owned servers and
we're just showing like this simple div but if we wanted to let's say link this
to the show page of the server we could easily do that by wrapping this in a
link too and then just passing in server as the object so now when you click on it it
would actually bring you to the show page of the server I'm going go ahead and reload and
now you even notice we have the cursor because uh these are links so if we click on it it actually brings us to the
server but what we probably want to do is just like how we added the turbo frame for the create button
we'll probably do the same thing for the server so when you click server it doesn't actually rerender the whole page it just puts it over here in this turbo
frame so to do that we can just take the same data attribute from our create
server link and add this to our link to I'm going to add a comma here and
then we'll do this data turbo frame dashboard and now back on actually over
on the servers show page we need to add the matching turbo frame so that when you make the request it knows to replace
the content with the matching turbo frame content so we're just going to wrap all of this code inside of a new
turbo frame with the same name as the one from the dashboard which is just
dashboard so me wrap all this code reload and now when we click boom
it actually pops up the server when you click on the server so that's already really cool although obviously this show
page this isn't really the type of stuff that we want to have when you load up a server so if you guys are familiar with
Discord I think when you click into a server it almost changes the
sidebar am I right or maybe there's like an additional sidebar that pops up like a server sidebar so we're going to have
to figure that out but what we can do is totally just go to that server show page
and honestly I think we could just remove all the content so it's just empty cuz we're going to read do a lot
of this so now when you click it is rendering the server but there's just no content yet so let's add some content
for what we're going to show on that server page so let's just start with the width full height
screen I just want to verify that this is showing up so I'm going to do a little basic kind of thing and then
we'll add do H1 for the title and we can put the name of the server here
so I'm just going to render using embedded Ruby we're going to say the server. name so now we can
click and boom as you can see it is loading up the different servers when I click on
it so yeah one thing I might do is we can Center that text real quick doing
text Center and boom now we could totally tell that we're on the right server room
U we can even add some padding we want all right so let's get to the next thing which is in Discord inside of your
servers you're going to have channels so you're going to be able to create channels for the servers and then those
channels are basically just chat rooms that you can have and then there's even
voice channels which we might get to later that's kind of a more advanced thing but I think starting it off with just text channels would be a great
thing to do for this video and then you're basically most of the way there so I can't remember if they do like a
secondary sidebar if they just replace the left sidebar with the channels maybe they do
like a drop- down kind of thing uh so we could do that too maybe when you click on a server It'll like slide out all the
different channels um yeah but let's let's get
into that so right now we don't have any channels for the servers right so that's
the first thing that we're going to kind of have to add and I think what I'll do is I will do another scaffold for channels so let's
go ahead and go back into the terminal we're going to run this new scaffold
Command right now that we're in the terminal let's type in real she
scaffold and we'll put the name of our model that we want to generate so I think we could do Channel but you have
to be careful because there are some words that are reserved in rails and and I think Channel might be reserved
because because of um like action cable channels I'm not sure we can even look
it up like reserved words in ruon rails
scaffolding I wonder if there's just like a list of all the reserved words oh look there is one right here
although this it was a Heroku app and if you remember Heroku got rid of the free
plan so I'm sure site is no longer up it's too
bad let's see oh look these are all the reserved
things so I mean yeah I don't see
Channel this is crazy there's I don't know if this is actually that accurate anyways what we're going to
do all right let me just rerun this command cuz that was
annoying all right so now we're going to generate the scaffold for our channel so I'm going to type in realg scaffold and
what I want to do is I want to namespace the channel inside of server so instead of just Channel it'll be server colon
colon channel so to do that we can just do server SL channel in the scaffold
command and now it's going to create a namespaced channel model and then we we
will probably have is a name and then it is going to belong to a
server so we can add server belongs to and really I think that's all we
really need to do right now so we can press enter to generate this scaffold
now one thing it's going to ask is if you want to overwrite your existing server model and we don't want to do that so you want to type n for no so
it's not going to mess with your existing server model but it's going to generate everything else
all right and then let's just migrate the database with reals DB migrate and
boom we now have server channels in our app so I'm going to restart the server
and I'm actually going to go into the code real quick and just take a look at our new model so if we go to app models
we now have a server folder and inside of it we have a channel so as you can see it's class server colon colon
channel so we kind of name spaced it here and I think that's a good way of doing it so so let's go over to server
so usually when you do a scaffold uh the model that you generate has the association like it knows that it
belongs to a server but the model that is the parent like the server model doesn't know about the children yet so
we actually want to add it has many and let's just say it has many
channels but because the class name is not just channel it's actually server Channel we have to specify our class
name just like we did uh up here so I can say class name to server col col
Channel and we might have to set foring
key uh just to server ID
possibly although I think this should be fine all right cool so now that we got that set up let's go back into our app
and what we'll probably do I guess I guess kind of what I'm thinking is just adding another sidebar cuz we need some
option to create channel so it would be very similar to the one that we already
created so let me see how I could add that if I go over to let's go to the
server show page so I'm going go to the app views servers in the show page and
then what we'll do I'm going to add another div around
our content I'm going to make this Flex so that it positions the items
left to right and we can still have our element for the chat and everything and
then what I'll probably do is I'll render a new partial I'll just call it sidebar again
although that might get confusing because we have a dashboard sidebar and we have a server sidebar
so um but yeah I don't I don't think it's that bad so we can just render sidebar like this and then let's create
that partial so inside the servers folder I'm going to create a new file we're going to call Itor sidebar.
html.erb now inside of the sidebar I'm honestly just going to go
back to the dashboard sidebar and I'll just copy this code it's actually way different
because we're not going to be rendering the own servers uh I just didn't really feel
like doing all this work so now for the link to create server I'm going to
change that to create channel and then for the path it's going to
be it's going to be namespace that's one thing to realize so it's going to be new server undor Channel path and then we
have to pass in the server so we have that server instance variable right
here and as far as the turbo frame we're actually already inside of the turbo
Turbo frame on that show page so we don't even need to specify it here it should already node to navigate that so
now when we click okay that looks pretty cool so we get that secondary sidebar that pops out and one thing we might
want to do is make it a slightly different color just so we know that it's a different sidebar so I'm going to
make it slightly lighter boom now you can see we have the server sidebar here the channel sidebar
here if we click create channel boom it brings us to that new channel
page um interesting one thing is that the we did
get a namespace route but it doesn't really seem like it's set up the right
way oh wait oh wait yeah that is weird so let's go over to
the config routes.rb and I just want to verify that everything looks right okay
so we have a namespace server and resources channel so that's not right actually what I want to do instead is I
want to Nest the routing so instead of doing this namespace let's just delete that and I'm actually going to add a
block to our resources servers just like this and I'll drop in resources channels so now we have a
namespace or now we have a nested route but I actually also do want the namespace because if you just set it up
like this it's going to expect a plain channels controller and it doesn't
expect the namespace servers channels so we have to add is a scope so we say
scope module servers do wrap this and now it should have the
nent routing plus the scoped module namespace so I'm just going to go ahead
and go back to our server show page click create and now we actually get a
new error uninitialized constant servers H so let me go and check out our
controller code let's see what the scaffold generated so if we go to app controllers oh we have a server I
see it was supposed to be plural but it's singular I mean I don't know if it was
supposed to be plural but I'm going to make it plural actually so I'm going to rename this to servers and then inside
of our channels controller I'm going to add an S to make this plural so it's servers colon colon channels controller
I guess I forgot the S inside of the scaffold which that could have caused some problems so now if we try to create it
again again all right now we're missing the template because I think on the views it also has the wrong name so I'm
going to go over to app views and oh look yeah look at that so
we have two folders We have a server singular folder and we have a servers folder but I actually just wanted only
the servers so let's see if we can drag this channels folder into our servers
folder which looks like we can and then I'll just delete the singular server folder
boom and that should fix all those issues yep just like that the URL is correct because it's namespaced so it's
going to be the server this is the ID which is going to allow us to look up that server and then we're going to be
able to create the channel for the server this is really cool it does look
like when we click the link for whatever reason it's not triggering it in the
turbo frame I think it might be because we added that Target top if you guys remember we added Target top to the T to
the turbo frame dashboard show page so if I go to dashboard show page yeah we
have Target top which means when you click a link inside of it it's not going to navigate the turbo frame anymore it's
actually going to navigate the top of the page so we actually want to get rid of this and instead we want to add Target
top to like the reason that we even had that there was because when we were messing
with the servers form uh it had some like unexpected things where it just it would like
redirect but it wouldn't show the new server on the sidebar so I actually wanted to do a full page reload so what
we can do is on the form with let's just add that I think we just add Target top
and that should have the right results let's try it out though uh oh we get an
error uh so we actually need to put that inside of the parenthesis try this again so when I
click new server I'm going to try to create server and oh look so it did it redirected but I mean it navigated the
turbo frame but it didn't pop up the new server here so actually that wasn't right adding Target top but I think we
can add data turbo frame top and it has that same kind of
result we do it like this so it's going to navigate the full page so if I do
server six create new server boom just like that we got the server on the side
so I think that looks pretty good although one thing as you can see
we actually navigated to that was interesting because we
navigated back to the main page but we might actually want to navigate to the server but we can always handle that
later I don't think that's a big deal right now let's just make sure that this create channel is working so if I click
create channel boom now we do get the turbo frame is navigating but we don't
have the matching turbo frame you guys remember we always have to make the matching turbo frame if you want the
content to get replaced so what I'll do is up yeah for creating
Channel I'm going to go over to servers channels new and I'll just wrap this in
a turbo frame do turbo frame tag
dashboard just the same matching turbo frame I'm going to close this out so now
we can click here create the new channel and then we could also fix that back button so that it's it's not just
going back to channels we could say like cancel and then we'll just go back to the server
page so we can just pass in server now if we want to cancel
out technically it should work but for whatever reason it's not me click cancel oh I I don't think
it's going to the right
place oh maybe we don't have server defined in the controller let me go over
to app controllers and then servers channels and let's see if we even have server
toin yeah we don't have any code setting the server so that's something we have to do right away so I'm going to add a
before action to the very top and I'll say set server because since we have that server ID getting passed in
we're going to be able to set that but we have to define the method for this I'm going to add a new method in the private section called set
server and we're going to Define This Server instance variable by finding the
server with the Pam's server ID just like that and that should fix that issue so
we create channel we press cancel and it brings us right back to the server page that's very
cool and then if we wanted to style this like we did the other p page like the create server page that it
looks pretty nice right here in the center uh I do want to do that so I might just go over to the
fuse servers new page and then try to just
copy some of this code so I'm going to copy these two divs and go over to now
the Channel's new page and I'll just replace this top level
div something like this make sure that I have the right amount of closing Dives
let's see how that helps so if I go create channel already it's looking pretty great now one thing is that it's
asking for the server ID in the form which that's something that we don't want to allow we had to remove that from
the other form it's just something that happens when you do scaffolds you can sometimes like add stuff like this in
the form uh so let's go to the channels form and I'm just going to remove server ID
right here we can also add the light text to the label while we're
here and back on the new page for the title for new channel and make this
light just like we did before and you know what I'm going to do also
I'm going to go to controllers and I'm going to remove the uh ability or the
permission the per I'm going to remove server ID from the permitted prams so if
we look down here at channels we have the server Channel prams where we're allowing Only The Trusted parameters now
this is how this is like the reason why your reals app is secure and so that hackers and people they can't just
update all the stuff on the model they can only update the stuff that you do permit so you want to make sure that you
don't have something like server ID because then they could totally hack it and like create a channel with a
different server ID yeah we don't want to allow that so we going to remove server ID from permitted prams and I
think I forgot to do that on the servers controller too so if I go down to servers controller we're allowing the user to pass in the
owner ID which that is a really big security vulnerability so I want to remove that so that instead of them
passing it in it's only going to use the current user and there's no ability to kind of hack it so that's already like
100% more secure if we go back let's see if we can
create a new channel let me just call this like chill chill Lounge just a chat channel
to chill out in I'm going to click create uh oh and we do get an error so it says that the
server must exist so I think what's happening is inside of our channels
controller we're not creating the server we're not creating the Channel with the
server we're actually just creating it by itself so I'll change this to do use
the instance variable that we set so server and say server. channels. new so
now we're going to create channel off the server that we already have and then down here when we're
saving I already know that this is not going to be really correct so what we'll do is I'll just
remove this respond to like I did before on the other page and I'm going to remove the Json
format and I'm just going to slim this down basically just like
this and instead of redirecting the server Channel let's just redirect the server right now CU we know that that's
already set up all right so let's go to the our server six I'm going to create new
channel chill Lounge press create boom I think it did work although we're not
rendering the channels like we are for the server so let me go ahead and add
that let's head over to the app views servers actually where is it uh server
sidebar and inside of here we just need to render all of the channels I'm going
to do some embedded Ruby and we'll just say server. channels. each do
Channel we'll end this out and for now I'm just going to keep it simple go back to the dashboard
sidebar copy this same code drop it in but instead of linking to server we want
to link to actually I'm going to pass in array because we have a nested routee
this is one easy way that you can create the route by just passing it in as an array so first you put the first item
which is server and then you put the second item which is Channel and it'll set up that whole route like you know
server uncore Channel path it's already going to know to look for that so if we
reload uh oh interesting we do get we get an error
because there's like two it says undefined method server underscore server Channel
bth I have no idea why it's saying
that maybe it's just something to do with my nesting I don't
know now it says oh wait hold up hold up we actually had a typo here we're
passing in server name I actually want to pass a channel name don't really think that was a
problem for some reason the the nesting something is messed up I'm not
sure so instead we can just put the path manually which would
be server Channel path then we'll pass in at server and we'll pass the
channel and let's check this out all right so it looks like is showing up now
the background color I guess we need to change that background color so it stands out because it's the same as our
sidebar so I'm going to make it slightly lighter and boom now when we click on
the server we can view the channels and we click on a channel it should actually
bring us to that channel page which would just be the chat room
but right now we are getting an error because I don't know it's like it looks
like it's something with the nesting it's so weird maybe just the way that I wrote
the code I think I messed it up because we did the singular namespace the server
Channel instead of servers channels um I don't even know but we're probably going to get rid
of all the stuff on the show page anyways so let's go to channels show page and this is what it looks like
right now so actually I'm just going to delete that all and I'm going to put a frame tag for
dashboard like this there we go and I'll probably go
over to the servers show page and I'm just going to copy this simple code that
we had for that server show page I'll do the same thing for channel so it's just going to print out the name and of
course I'm going to change the server variable new channel although I think it's server uncore
Channel just how this G set it up and it looks like there was an error oh I forgot to add a do to make this a
block so if you reload boom now we have our chill lounge and if I just go back
to home and click on our chill Lounge boom it's showing up this looks great although we actually probably want to
show that sidebar still looks like it's just closing it out we probably do want to show that
still so I'll actually go back to the server show page and I'll copy all this
code code including the sidebar then drop this into channels show page now
one thing I know already is that we're going to get an error because it's not going to know where the sidebar partial
is if we reload I'll show you that so we get the error it says missing partial
sidebar because that sidebar is actually inside the servers folder and not the channels not the servers channels so
we're going to manually set the path by just saying servers sidebar that should fix that error so
boom now we get the sidebar on the side so if we navigate here again click chill
Lounge huh for some reason it saying server six
it should have actually went into the
lounge uh oh look guys look I've when I recopied the code it's still showing the
server name instead of the channel I want to say channel. name actually not channel name
server channel name so if we click boom now we're inside the channel this is
awesome so yeah now we have all of these know sidebars we're able to click
through our different servers click into a channel the last thing to really do or not the last thing there's there's
actually a bunch of things to do but the next thing we might do is just add in a chat so that we we can chat but we also
could add in the ability to invite other users like add members to your to your server and then the members could chat
inside the channels so I don't know do we do members or chats first I think we'll do
chats first just because you know we can already test it out by ourself and then when we want to invite other users we
can add in that member option
all right so the next thing that I want to do is just add in the chat functionality because then at least we
can test it out chatting with ourself and then we can go to adding in other users to the chat so to do that what we
are going to need I think just one other model which would be the messages it
might be like Channel messages uh so take a look at how we could do that
so if we go to that Channel show page let's see what we're rendering so right now we just have like this whole thing
and really this part is the main section of our chat so where we're just doing like this width full High screen so I'm
going to add Flex Flex call and we can leave like this top XT and we might even
end up putting buttons up here later and let's just go ahead and add another div underneath it which will be for our chat
section just do like right full on this and what we're probably going to
have is like we'll render all of the messages and then at the bottom we'll put the form so we kind of don't even
need to do another scaffold because you'll notice eventually that the scaffolds generate a lot of stuff that we don't even use like I basically end
up just deleting a lot of the stuff so that's one reason not to use scaffolds but they also can be pretty helpful as a
beginner if you don't want to like manually add all these files and it also helps you just learn how the rails
framework usually like works and how people like to build their stuff because it is good to build it in this crud
setup so you don't have like all these additional files that aren't you know
consistent with the edit new show like that kind of vibe although really you can build your apps however you want it
if we're being real so what we'll probably have is something like you know server channel.
messages and we'll Loop through those although we don't have that model yet so let's just go ahead and generate a new
model so I'll go over to the terminal I'm going to clear this out and then I'm going to generate a model so
instead of scaffolding I don't think we really need to do that right now I'm going to generate a new model so do rosg
model and we can do Channel I don't know if we need uh singular or plural I think
I'll just do singular so Channel slash uh messages and it should already
know to do singular cuz usually in reals you don't have plural models but you
might have a plural name space so now on this
message I guess let's just do it singular just to avoid any confusion so we have a channel SL message now as far
as the attributes for a message you guys can probably think about what you'd want for your attributes but the most
simplest thing is just like the body of the text we can say body and then colon text so that could be you know a large
amount of text or a small amount of text and then we're also going to have it belong to a Channel of course I think we
have to do server underscore Channel belongs to because that's the database table that we created with server
underscore channel so I want to make sure that that's set up correctly and then we'll also do the
user belongs to because we're going to have a user that sent the message and I
think that's really all we need for now you can press enter and if you want to take a look at the migration just make
sure that everything looks right we can run a cat on that file and we see that we have the text
body belongs to server Channel and it belongs to user so that looks good so
now I'll migrate the database with reals TP migrate and we now have our new channel messages
model so now I'm going to restart the server Bev and go back to my app
and take a look at this channel right here so now we're going to have to add in the form that's probably the next
thing that we'll do so that we can create the new messages so what I'll do is I'll go into
our servers channels show page and inside of this div right here I'm just
going to get started on the form we do form width and for the URL we
don't have a URL yet because I didn't do the scaffold so actually we're going to need a controller and a URL for this creating
of messages so let's go ahead and head over to the config routes. RB real quick and
I'm going to I guess we could scope it again
inside of here or I don't know if we really want that full URL but I guess it doesn't hurt so
what we could do let's just do another scoping it's going to be a long URL but
that doesn't really matter to me we can do resources du on the channels and I'm
going to do another scope module channels do and finally We'll add
the resources messages and I'm going to do only create because we really don't need
any other routes except for the create for creating new messages so now we have the route set up
we can go back to the show page and actually put in the route and just make sure that it works so I think what we need is server _
channelcore messages path and we have to of course pass in the server and the server
Channel and then I'm just going to do a block and I'm going to reload and just
make sure that everything works so if we reload go back to our Lounge I don't see any issues so I think everything does
work why don't we just quickly before we go and add the controller let's just add some simple content here for the
form so all we really have is like the body text we can do F do text area for
body and then we can do a simple submit
button reload and take a look at this so now we do have our form showing up
although we probably want to put it down at the bottom so that's one thing we can quickly do and also of course make it
look less ugly I think what I'll do is for this form we can give this a fixed
height let's just say we only want it to be like height 40 take up the full width
then we can have another div up here which could
probably I don't know if we can just say like height
full CU that might not actually take up all that space oh wait it totally does
no it totally does so we can say height full it does take up the space and then we leave some room at the bottom so
that's perfect and the only reason I did the pink was just to test that out to make sure that it is taking up the
space that looks pretty good now what I'll probably do is inside of this
Channel show page we can add some styling to this form to make this look a little bit
better so I'm going to go down to this div right here and I'm going to
add div right inside of here we do Flex and then I'm also going to actually add
the relative class because I want to instead of using a submit button I'm going to add like an icon so we don't
just have this text that says save we can actually do a custom icon I'll show you guys how to do that
in a second let's close out this div and make sure that everything's looking good so
we just have this text field right here very small I'm going to try to make it take up the full width real quick so
let's go on the text area I'm going to add a class put with
full and boom just like that we have our text area taking up the full width that
already looks pretty good what we can do is probably add some padding to this element right here and I'm going to add
rounded to our text area also I don't really like the white background I want to make that darker let's do BG gray
700 and we can do light text and um oh we already have rounded
so let's take a look at how that looks boom yeah the Rd is looking really good although one thing I'm noticing is
that it kind of like is out of the scroll width so I realized before I said
like that I was going to use M height screen for our main page but we probably only want it to take
up the you know the original height of the page so there's a
few things that we could change right there if I go back to the dashboard show which that's where all of this content
is even getting rendered you see that on this line I'm setting the Min height to screen instead
I'm going to change this to just use height screen and then I'm going to
reload and it's still taking up kind of more space than we're expecting and
that's because the Navar the nav bar at the top is not actually working like a regular nav bar getting rendered at the
top of the page and it's taking up space so I'm going to go over to the Views later out na bar and I'm going to add
fixed class and then top zero so now it should get out of the way of the rest of
our stuff and yeah that looks pretty good although now some of our content is
getting you know it's not showing up here because this Navar you know it's height 16 and it's
kind of overlaying with our stuff now so to fix that we kind of just have to add the padding if I go over to the
show page uh let's just add padding adding top 16 so that we can get all of our stuff to fit underneath the na bar
but it still should only take up the height of the screen although it looks like the sidebar for whatever reason is
kind of overflowing but we can fix that by adding overflow hidden to this element
and now it should totally just yeah there's not even the option to scroll down so I think that
works and if we go in here click over to our chill Lounge oh one thing I noticed is
our text area is kind of getting pushed under which is not good I'm going have to make sure that
that is working correctly so let's go back to the servers channels show page and I think
I'm going to edit right here so this div where we're taking up the full height we can just add in a custom height so let's
say like 80 view height and see if that gives us enough space no I think that's
perfect it's actually really good but there still is the option to resize the
fields which means that they the user could kind of like stretch it so that the UI does kind of break but what you
can do is you can just remove the option for resize by doing
style then set resize to none and if we come back in here boom we
no longer have that problem although I might even want this text field to be a bit larger cuz it looks pretty small
let's make sure that's taking up the full height doing height fold and then I'm going to increase this from 40 to maybe
64 let's see you know what I'm do I'm going to
add a color on here just so I can make sure that it's taking up the right amount of space on this element where we
have the height I'm going to add a pink background okay so this is the space
that it should be taking up but it looks like our text area is only taking up about half of it even though I have the
height full so maybe it's the div that's in the middle between these think we
need to add height full too um still not really showing up
correctly maybe I have to add Flex to this top level top level oh wow okay that kind of
broke some things that's so weird so maybe I have to add width
full this element now why is this what is happening why did
that go so small it's actually so
Random sometimes there's some weird stuff with like CSS but I think you guys already probably understand
that like what the what is happening all right let's remove the flex class because that obviously didn't help I
want to figure out why this isn't taking up the full height those so you can kind of like
inspect in the HTML and make sure that everything's working so right here this is taking up full height but the form is
not for whatever reason looks like the form is like scoped down so one option is to actually add
the class door form I just set in class right here set
this to height full let's see if that helps so I mean it does kind of help
although now it looks like it's taking up way more space than we have available so I'm going to try to reduce
this height 64 to maybe typ 40 again and see how that looks no it's still not
really working correctly um I wonder if it's because of the height ad VI I'm going to try to
reduce that to 60 just for a second all right already already we're
getting better progress although now it's kind of like there's a little space at the bottom so we could increase this
height of the message section this is where the messages are going to be by the way try to increase this to 70 VI
height and you know what I think this looks perfect right here I'm just going to remove that pink
background and boom we just have the text field right here and we can enter
in our text or whatever message we have so the next thing I'm going to do is I'm going to add a nice little submit button
on the right side and I told you guys I was going to do that trick instead of just saying like
f. submit you can do a button tag you have a button tag type
submit and we can put an icon inside of this like a cool looking icon so I
usually go to Hero icons for my icons because they're all completely free to use and yeah it just works really well
with rails I'm going to go and find this paper airplane I think that's pretty standard icon to
use and I'm going to drop this inside of that button tag and then we can set a width on this
let's say like wids 10 and I'm going to try to make it a little bit smaller I'm I'm going to make it
lighter let's see looks like there was an error because oh I forgot to add the do for
this button tag CU we are trying to pass in content and I have the end so you need to make
sure that you have a do right here and if we reload oh check that out
do have the send icon over there but what I actually want to do is I want to layer it on top so it kind of
looks like it's inside of the text area and to do that I'm going to add an
absolute class to the button and then because we have relative right here on this wrapping element it knows that it's
only going to be absolute relative to this one element so that's a kind of
cool CSS tip that I picked up so we can say absolute top zero and let's do right
zero then if we reload and go back you'll see that it is perfectly inside
the element although the positioning is a little bit messed up I'm going to try to center it in the middle so we can
just add like some custom values say right four top eight give that a
try it's a little better I might increase the right a little bit Let's Do Right six top
team and go back here oh yeah that looks perfect to me so now the other thing is
that when you hover on it you can't really tell it it is icon because there's no effect so I'm going to go to
this button tag and I'm going to add cursor pointer and we can also add
some like I kind of want to make it a round button with a background so let's do GG gray
500 E3 and then rounded full and take a look at how that looks
all right already I think this looks pretty good now because we added the padding I think we could reduce the top
a little bit so we could say top 12 and I think that's perfect and we can
even add a little hover effect on the button so we could say hover PG inteo
500 you totally know when you hover it's like boom are you ready to send a message we could even make it kind of
like increase the size a little bit we say hover scale
105 boom we have a nice fun button all right this is coming along
really well press send oh it looks like we got an error have uninitialized
constant servers Bing colon channels
H that was weird so if we look at the path we're going to server
Channel messages path so that should be fine but I already know we don't have
the controller created yet but I don't know why we're seeing that error we have the scoping it should be
fine I'm not sure come in here oh you know what I
think this error just means that there is no you know servers channels names space so let's just go and add our
controller and I think we should be able to get past that issue so what we need to do is inside of our controllers
servers folder I'm going to create another folder called channels and then inside of there I'm
going to create our messages controller and then let's create our
class by adding these modules we're going to have module servers and module
channels this is just for namespacing and then finally we can add our class
messages controller this is just going to inherit from the application
controller and if you guys remember the only action that we're going to have on this messages controller is for creating
the messages so we can do def create and now we can actually set up our code so
first of all we're probably going to have to set the server and the channel and the message or not the message we're
going to create the message so let's get started with setting the server so we can say server equals server. find
Rams server ID and we're going to do Channel equals off of the server
channels. find grams Channel ID these
are all things that are going to be coming through that URL and then finally we can create the
message by saying message equals channel.
messages create and we pass in our message prams which is going to be a
method that we Define down at the bottom of this controller so I'm going to add a private section and then I'm going to
Define our messages prams it's going to be prams dot now I
know there's a new method that they added so I'm going to go and try to do it that way I'm going to go over to the channels controller and just take a look
at the server Channel prems it looks like the new method is called expect so we can do do expect and then we're going
to expect this namespace and then whatever parameter are getting passed in so I'm going to try to do that same sort
of vibe say expect we're going to expect a message namespace and then we'll
passing an array of all of the parameters so really it's just a body now I don't think we're passing in
the namespace on the form right now
so we can add that by going to use servers
channels and the show page and on this form width we're not setting a model so
I think we can set might be like
as say as message or maybe it's model name or something but I'm trying to set
that you know that nested parameter we can actually go into the
console and look at the request that was sent and see you know what was sent so
right here actually don't see
it so let's go ahead and just try to redo this I'm G to go back to that server
send a new message and boom I'm going to go to the terminal now and I want to see what was
sent if we see this post request right here it looks like we're just passing
the body directly there's no nested like message you know hash which is usually
what will happen uh so another option is just to set the model we can say model
equals server channel. messages. new and now it'll already know to use this you
know that model as the nesting I think that'll bring us to our next error it says we don't have a
messages defined for the server Channel and that goes back to if you guys remember when you generate a new model
or generate a scaffold the the model that you create will know about the parent but the
parent doesn't know about the child until you add that link we have to go and manually add that link to our model
let's go over to the app models and let's look for the channel model oh not this look this is actually
what I was talking about remember how said that channel might be already taken it's literally right here there's
a models Channel and that's just for I guess that's part of uh action
cable or whatever so that's a good thing that we added our own namespace so let's go to models I think
it's Channel message right here so right here this looks good
actually everything's set up here but if we go to server channel here we go
that's where we have to add the link so I'm going to add as many messages and I'm going to specifically
set the class name because again it's not going to know you know what class to
use just going to look for like a regular message model which we don't have we what we do have is this right
here oops so the channel colon colon message so I'm going to put that in the
class name so now we have many messages it already knows to look for this class name and then for the foreign key I
guess we might as well set this it would be whatever we what did we set I don't
remember uh let me go and look so let's go to DV
migrate go to the latest one okay it belongs to server channel so it would be server Channel
ID like this we set that forign key make sure that this everything knows what
we're talking about cool so now if we go back the form does work properly and if I send my
message uh all right here we go so it looks like the parameter missing because
now it's using Channel message instead of message so I guess I'll just update our controller to look for the
new uh parameter so let's go to servers channels messages controller
and instead of looking for a message we're going to look for channel message and we're going to permit these
attributes and then inside of the create action this should be fine so we're going to create that new message we
probably want to do is after we create the message uh actually once one thing I noticed we're not sending the user so
we're creating a message for channel but we're never sending user so we actually want to do is instead of doing create
let's say new and then we'll be able to set that user by saying message. user
equals current user and then we can check if this saved so if message save
let's redirect to actually we since we don't have like a new action we might just want to
redirect anyways even if it doesn't save we can just say redirect to
I think what we want to do is go back to the channel page so let's say redirect to
server Channel path and we'll pass in the server and the
channel I think that should work let me just go back
here and let's try to send a message look it actually sent well I
think it sent because there wasn't any errors but we're not rendering out the messages right now
so that's kind of like the next thing that we'll add so let's just jump straight into that so I'm going to go
over to the app views servers channels show
page and inside of here right in this section with the height 70 view height
that's where I was going to render the messages so let's just go ahead and do that let's say server channel. messages.
each do message like that and we also probably
want to order order them real quick CU I always know that the order gets messed up so let's say order created
at would it be ascending or descending we want to show the latest I
think we want to show the newest ones at the bottom so instead of descending it's actually
ascending I think cre it at but we can always figure that out later so created at
ascending then inside of here let's add or message just I'm going to just do a
simple simple UI for now so let's just I mean it could be as simple as just printing out the
body so let's do sage. body just make sure that this works
before I go into like styling I don't no I don't see any
messages that's weird I'm going to go in the console URC
and I'm going to check Channel message wait Channel colon message.
count we don't have any channel messages so I guess it didn't really go through there must have been some error
where it didn't save what I'll do is I'm going to leave the console open the left
and I'm going to try to go and create a message again and see if there's any errors
so I mean there it didn't look like there was an error but it also didn't save or would whatever
reason so let's go back to this controller let's see what's happening oh look guys I forgot to say save it's
hilarious so yeah of course after we initialize the message model set the user we definitely want to
save so I'm going to reload go back say
hey and oh we do get an error saying missing model class server channel for
the channel message huh server channel oh so I
guess uh the association that it's looking for the model that it's looking for isn't correct it's looking for it
all in one word but we actually separate this with Colin so where we want to look is the
app uh models Channel
message oh right here so we're saying belongs to server Channel but we don't actually have like a server
Channel what they're going to look for is you know server Channel we actually want to look for a server col colon
channel so all we have to do is just set the class name here as well like we've done in those other places so now it's
going to look for the correct namespaced model all right so let's go back in here
we have no messages we should be able to create the first one and say hey check it out we got the
hey message right up here that's incredible next thing we could probably do is just you know add a little bit of
styling whatever let's go to what was it we just put it straight
up on the Channel show page so we might want to even put this into a partial why not let's
render message partiel then we'll pass in message right here then inside of
that servers channels folder I'm going to create a file called undor message.
html.erb we can just drop in this content we have that message body and
then we can do a little bit of styling here so you like padding add a little
background maybe make the text larger and lighter all right check that out we get
our message showing up although usually uh yeah I'm probably going to
add some margin like to the sides and like make it either go to the left or the right think in Discord maybe like your
messages go to the right and the other people's messages go to the left that's usually how it is in chats I don't know
how they do it on Discord I don't really remember they might just put it all on the same side think let's just start by
putting it all on the left side and then we can think if we even want to do that later so inside this message parcel
let's just add Mr Auto so that should add margin to the right so it's not just taking up the full width although it
still looks like it is for whatever reason so I'm going to go back to the show page and what I'll do is on this
div I'm going to add Flex Flex call class I think that should fix it yep
that already helps a lot and I also want to add some padding because I don't like how the message is just right on the
side so let's add PX4 and boom now we at least have some
padding and then we might want to add a Min height or a Min width I mean because
then if someone says like something really short it doesn't just have like this small element we could still have a little bit of space so back on the
message partial we could add Min width and we just say like XL I think
that'll work there we go so at the minimum it's
going to be this XL although we could probably change that to like large we don't need
XL and let's test it out let's test it out if this works again we say yo and it
does show up although we could probably add some padding between these elements so I guess I'll go back to the
show page I I'm going to add margin top on this just so that our messages aren't
directly actually I don't want to mess up the rest of the styling and margin top we'll totally do that let's add padding top instead and then what I'll
do is I'll add gap between each message by just saying Gap four now it should add space between each message that's
already really incredible now one other quick thing is we can add the user who actually sent the message
we can put their username somewhere in this message part so so let's go back to the message uh and I'm going to add a flex
Flex call class and then I'm going to put the body inside of a P tag why not
I'm going to put a Spam tag for the username just say like sent by and we'll
do the mess Mage do user.
username all right we reload boom it says the user who sent it this is
already a great
experience we can basically just keep sending messages although now it gets to the point
where the messages are overflowing so we're going to need this element to be
scrollable let's go back to the Channel show page and let's just say overflow y
scroll we know that that element can definitely be scrolled and boom already
this is a great chill experience I think that's pretty awesome we got chat rooms channels everything
set up only next thing kind of like the last thing I think we had to do is just
add in the ability to invite other people to your room talk to
them this has already been so crazy we've done so much coding I can't
believe we got to this point this is this is beautiful actually know I'm going to create another
channel uh LS room just going to be having for having some fun and I want to
make sure that this works too so it does totally work so we have the chill Lounge
we also have this room and of course we could create as many channels as we want as many servers as we
want yeah it's beautiful
all right so now let's build a feature to allow you to add members to your server so in Discord usually how it goes
is you have the ability to create an invite link for a particular server and
then anybody who gets that invite link can join the server and then be able to talk in it so let's go ahead and add
that feature so we can kind of think like where do we want that button to be I
might just put it straight up on the server show page for now so if we go to
servers uh show page let me close this
out uh right up here we have there the title so like the server show page is actually super super
simple uh I'll probably do is maybe I'll just have a div
underneath we do with full Flex justify
then we can put any options that we want to show only the user CU only or for only the owner because only the owner
should be able to see these buttons anyways so we can just say wrap this div in a check we could
check if at server. owner is equal to the current user and in that case we'll
have any buttons that we want the owner of this server to be able to see and one
of them will just be a link to create invite
link and this is going to go to some path that we are going to generate because we don't have a path for this
yet but let me just style this a little bit I guess I'll turn this into a
button let's go Indigo take a look at this so if we go
to the server that's weird there's like a little UI glitch
okay no problem uh it looks like the button is over here oh I guess we already have a Indigo
background let me just remove that because we don't really need this anymore now that we've figured out those
UI bugs yeah this honestly looks so good we
have this create invite link button now and clicking that should bring us to you
know that page to create the invite links so we don't really have anything
like that now and it's actually I think this would require another model and you know some more
pages so we're going to get to that in just one second so now we have this you know
create invite link button but we don't have the page for actually creating it
and like the form and everything so that's probably the first thing that we can work on
adding so I'm just going to open up the code editor
and now let's go and let's go straight over to config
rout RB and inside of this config R RB we can
figure out where the invite link R should probably be I think it should be inside of servers because you're going
to send invite links to a server so what I'll do is I'll add a resources invite links and then I'm
going to say it's only going to be the new and the creat
action yeah so we're going to have a new page and then a create action oops so now that we have that
route set up what I'm going to do is I'm going to go over to the controllers and then the servers folder and I'm going to
create that new file for invite links controller the
RB we're going to have the module servers and then the class for the
invite links controller and this is going to inherit from application
controller and then we can do def create oh and it's also going to have a new
action so one thing we're probably going to want to get into also is like authorization make sure that nobody else
except for the owner can actually get to this route even if they try to hack the URL
and even though we're hiding the button we only show that to the on the page if
someone's smart enough they could totally back the URL and get around that so we might as well hover that case by
just adding before action say authorized owner and that'll be a method that we Define so just put
this down at the bottom and right here what we'll do is we'll redirect to root path
unless the server. owner is equal to the current user and this will just auor
make sure that only the owner can view these two routes now we also need to set the
server before we do this so I'm just going to add set server as a method to
that we're going to run and this is going to set that server instance variable so we can say server
equals actually another way to kind of make this more secure instead of just setting server by the ID which that's
always way less secure cuz like again if someone's smart enough they can actually hack it so instead we'll say current
user. own servers. fine so we're only going to be able to find servers that a
user owns that's another important thing and then we'll just pass in the pams
server ID and now we should have that server created so the next thing is we're going
to actually have an invite link model which we don't have yet so I think a
server will have many invite links so let's go ahead and generate that new model by going to the
console and I'm just going to zoom in here and let's generate a new model so I'll do realg model and I'm going to go
with the same namespace that we've been doing so I'll do server slash invite link and then we'll just say know this
belongs to server and it's also going to have like any fields that you think you should
have on this invite link I think all we're going to have is like a unique it should have a unique ID
so if you ever been to Discord when you get an invite link it's usually like a URL discord.com invite and then slash
some unique ID for that particular server so we're going to need something
like that so I might just create another field called like
link or we could just even say unique ID and then this is going to be type unique
so instead of string it's actually just type unique like this and I think it's already going to be a string by default
but this is just making sure that it is unique and I'll show you what that means but let's press enter to generate this
model again it's going to ask if you want to override the server don't override it because we have important
code in there already so just say n for no and now let's take a look at that
migration I'm going to C this file and as you can see we're setting up a new table server invite unor links which
belongs to server it has a unique ID and then we also have this index which is
verifying that you know every unique ID is actually unique see unique true so
now let's migrate the database with real DB migrate and boom we now have that server
invite link model so what I'm actually going to do
is uh we also have to go and edit the
app models server invite link so let's take a look at that real quick this is actually set
up correctly so we have a server invite link belongs to server but if you go over to server it doesn't know about the
invite links yet so I'm going to add that has many as many invite
links and then we'll do class name because it doesn't it has to look for
the specific class of course so we say server col in invite
link and then for the foreign key I don't think we have to actually set this CU this is already basic we probably
didn't even need to set this for the channels but yeah whatever I'm just going to leave that now let's go back to
the controller and I'm going to initialize a new invite link on the new actions we can say invite link equals
know server. invit links. new and we're also going to need the
route for this uh but let's get to that so if I reload come back here what I want to do
is I want to change this UR of the create invite link right now we just have a blank URL so I want to change
that to our new path that we added so I'm going to go over to the Views
servers show page and then right here on create invite link we have this
placeholder I'm going to replace that now with our new path is going to be new
server invite link path and then we're going to have to pass in the server right
here and if we reload it looks like that works so we press if we do press the
button so if we do press the button it says that we're missing a template because we have not added this page yet
so we can fix that by adding the page for that path so what we're going to do is go to the Views servers and we need
to create a new folder for invite links so do invite unor links and then I'm
going to create a new file new html.erb and inside of here we'll have the code
for that invite link form so one thing we're going to want to do is add the turbo frame tag dashboard
that's what we're using to kind of like deconstruct our app to make it more like a single page
app and now if you go and click create invite link boom you would see it although we don't have a form yet so we
can just go ahead and add that form so we'll do form width going to set the URL to the server undor invite links path
then pass in the server of course and for the model since we do have an invite link variable that I set we can pass
that into and I'm going do a do F now for the invite link actually now
that I think about it the invite link doesn't really have any attributes but one thing that they
usually do have on a Discord is an expiration so we forgot to add
expiration but that's probably something that we want to have like how long does it expire is it going to be like 7 days
you know two weeks a month uh but honestly that might just be
another feature I guess H I wonder how we're going to do
this so maybe actually to keep it simple maybe we don't even need a new page now that I think about
it maybe this link right here if we like just for just for now right until we
build that feature you can keep it simple Le so when you press create invite link it just creates it
automatically and then it allows you to copy it cuz that's kind of I think that's how they do it in Discord but
then of course they have the option to add the expiration date but I don't really know if I want to build that just
yet we can build that as like an additional feature so yeah now that I think about
it maybe we'll just get rid of this New Path so we can probably delete this whole actually no you know what I'm
going to have a show page so we'll be able to show the invite link allow the user to cop copy it to the clipboard or
something and we don't need this form with anymore and I'm also going to go back to the controllers the servers invite links
controller and let's just get rid of this New Path instead we're going to have def
show and then let's go back to the server show page so right here for create invite link instead of going to
the New Path it can just go to the create path which is server uncore invite unor links path then we
have to make it send a post request instead of the default get request I'm add a data key I'm going to set the
derbo turbo method to post it's going to make a post request to this route and
then inside of our controller right here on create we could just simply say like
invite links. create set this to a variable and then
we'll redirect to the show path pass we say redirect to server in invite link
path pass in server pass in invite link the other place I'm going to change
is in the config routes. RB so right here on the resources for invite links
we're only setting the new and create I also want to set the show actually I want to set the show instead of the new
because we're no longer having that new page so we're just going to go straight
to the create like you press the button it creates the invite link bring you to the show page you copy it after that you
can't really get back to the old invite link that's just kind of the functionality for now because I guess it's easy to
build I think that works with me and then on the show path we're going to need to set our invite link we'll just
say server invite links findind and then we can pass in
pramps ID yeah I think this looks pretty good although when you create an invite link
right now we're not setting that unique ID so that's something we need to do
right away so what I would probably do is go over to the model uh server invite link and I'll add
a before I'll do before validation call back to set the
unique ID so right here and then we can also do
an if so we only want to set it if it's not already set so we can just say if
not if not unique id. present there we go and then I'm going
to put this method in the private section create a set unique ID
method where we can just say self. unique ID we're going to set this to
secur random. uid which is a pretty good way of creating a unique ID although I'm
not sure how this would scale if I'm being real then we just say save so something
like this and I think this should work for now and secure random uu ID it
should be pretty secure because it creates like this really long key that probably will always be unique even when
you get to like millions of users I think companies still use this all the time right that sounds pretty good so
let's see if it works if I go to the server page press create invite link I can't actually tell if it did
work we didn't get any errors at least I didn't see any errors so I want to say
that it did if we look in the console it said it inserted into server invite links so I think it did create it but
we're just not showing anything on that page so let's go over to the page so the
app views servers invite link show page and what we're going to want to do
is just add that section so what I'll do is I'm going to copy code from this server show page
just cuz be easier but I'm going to delete this link right
here then I'll just say like server name invite link as the
title and right underneath it and add a
div add just a little bit of styling here then we could print out whatever
the link for the invite is right now I'm just going to start by printing out invite link. unique
ID this so let's go back try to do this again create invite link and check it
out it actually created the invite link and it gives us the unique ID that's pretty
cool what I'll do I'm going to make this text larger no a little bit lighter add some
padding now we have to think about what what the URL will be so what thinking is
let's just do the same thing that Discord does do like slash invite and then just pass in whatever the ID is and
if our app can find an invite link with that ID then we'll allow you to join that
server so to do something like that what I'll do is I'll go over to the config
routes. RB and I'm going to Define A New Path so let's do we could we could use
resources but I think it's easier to just Define the path manually so it's going to be a get request or a get path
and we'll do slash invite slash and then whatever the ID is we'll just do unique
ID and notice how I'm using a colon so when you do a colon rails knows that this is supposed to be a dynamic path so
whatever is passed in here will get sent over to the prams as this you know value
so we can say prams unique ID now now we just have to set what controller is
going to handle this we can say two and then let's create a new controller
called invitations and then we can just handle this on invitation show
page about that invitations wait am I spelling that
right I think I am all right so let's go inead and
Define that new controller so I'm going to go over to the app controllers create a new file called
invitations controller RB and this is just going to be a
controller on the main level so it's not nested inside of any modules or anything
it's going to inherit from application controller and then it's really just going to have a show page now what we'll
do is we'll try to find an invite link with that unique ID so say invite link
equals invite link. find by
ID and we'll pass in the pams unique ID and then if we can't find an invite
link we can just show like a message like no invite link found with that
ID but why don't we just handle that on the on the page so let's go over to the
app views and we're going to need to create a new folder that matches the name of our controller which is
invitations so we're going to have an invitations folder in the view and this
is going to have a show template so show. HTML
earb and inside of here we can handle the people who are actually going to that invite
URL all right so now we have the ability to create an invite link this is what it
kind of looks like we just are printing the ID but really we already know that the path that we're really looking for
it's going to be our website URL SL invite SL unique ID so all we have to do
is just show that to the user and then they're going to be able to copy it uh themselves so let's go ahead and handle
that real quick by going back to the app views servers invite links show page all
right and then right inside of here this div we're just printing out unique ID so all we have to do is add well the domain
how do we get the domain remember maybe we could do root URL do slash invite and right here this
is just plain text but then the embedded Ruby will actually fill in our
content let's see if that works let's reload go back to the main Server create
invite link oh yeah check it out it does work although there's an additional slash because I guess when you do root
URL it already has a slash so all we have to do is just get rid of that second
slash make sure that that is looking good so we can create invite link oh and this is what the invite link would look
like and what should happen is you should be able to share this with anybody and allow them to join your
Discord server so let's try that out let's go into a new incognito window and
I'm going to paste in this URL now what happens is it does tell me to sign in
which I guess that's fair I think you need to be signed in before you can join server right so let's go ahead and try
to create let's sign up and create a new account so I'm just going to create a little
test account to go oh yeah one thing we didn't set
is I don't think we're handling like spaces and usernames because usually you wouldn't want any spaces or like you
know you might only permit a certain amount of characters uh so we're we're probably
going to want to handle that in a second but for right now I'm just going to put in whatever username I want to go with
let's put in a password all right then we sign sign up and what happens with device is after you sign up it usually
will bring you back to the URL that you were trying to visit before so now we should be on that invitations path but
it looks like we're getting this error and oh it's because uh it's trying to find the invite link but if you guys
remember I did namespace that so that's not really the correct thing so let's go over to the invitations controller
instead of invite link it's actually server colon colon invite link uh so let's go back reload
and I'll actually go back to that URL in the browser so this is what it looks like when somebody goes to your invite
link so obviously it's not very inviting but all we have to do is just add the code here to kind of like
simulate something like Discord like I know in discord's basically just a mode out in the center of the page that says like Do You Want To Join This Server so
that's kind of what we'll do so let's go over to the Views invitation show page
and right here on this invitation show page let's start styling this I'm just going to do with full height screen Flex
Flex call Item Center add some padding and this is basically just going
to Center whatever content we have inside so then I'm going to add div class I'm going to give it a Max width
it's usually what I do for those you know Center elements and we can even give it a background too so let's say
like BG gray 600 and then we're going to put a
title so let's do title with light text and this will just
say like join and then we'll put the server name so we should be able to have
the server from that invite link uh but we have not defined that yet so let's go
ahead and Define it in this action and server is just going to be invite link.
server or I guess actually we don't have to Define this in the controller usually I think it's better to have less to find
in the controller just cuz it'll get messy especially for something that's so simple as just saying you know invite link. server.
name but actually another thing that people usually like is adding delegation
so instead of like all these dots if you add a delegate method you're going to be able to just access uh like an
associations method just straight off of the record and I'll show you what that means so if we go to the models and it's
go to server invite link and if I add a delegate let's say like delegate
um let's do name to uh server this and then I think we say
prefix true we can also say if so if there's
not a server it'll actually throw an error there is a possible way to just say no but I think every invite link is
going to definitely belong to a server so we don't really have to worry about that but if we go back now instead of
saying invite link. server. name we can say invite link. server underscore
name I reload and boom it does work so that's totally good and we'll probably
just do a little bit more styling on this so actually I'm going to give it a fixed height say height 40 view height
and then I'm going to do Flex Flex B Center all the content again and I'm going to add some padding take a look
all right this is already looking a lot better so we have like join server we can even show who it's by if we wanted
to so why don't we do that
so I'm just going to have the second piece of text is going to just say who
owns the server say owned by and then print out
the invite link and this is another thing I guess we could use delegation but it's kind of
it's going to be more tricky so I'm going to say invite link. server. owner.
username that should be fine anyways so see we have this text join server owned
by Inigo and you know I want to have I want to make this join title
larger all right I guess that's not bad and then underneath we're probably just going to have like a big button
that says join let's go ahead and do
that let's have link to join server actually now that I think
about it this title would probably say like you were invited to join
this something like that you were invited to
join a server we do that it might be too large
I think text 5xl is way too large let's make that smaller you invited to join a server and then what I'll do is I'll
have another piece of text I'll just copy
H1 make this a little bit smaller let go just regular XL and then we'll
print out uh the server name and this is going to be a H2 instead of H1 it's cuz
usually you want to make these headers unique you don't want to have more than one H1 it's just like a CSS thing so you
invited to join a server server six owned by Indigo although I might make the server name like the largest
thing yeah obviously this isn't this isn't
beautiful but it's okay this is pretty good for now and then for the join button I want that to definitely be very
obvious so I wonder if I can have like all right let's put a placeholder right now because that's another route that
we're going to have to Define but let's do some padding large I'm also going to make
this text pretty big let's do a blue background let's reload all right it's
not bad we have the this join server button
and I'm going to try to see if I can do Mt or margin top auto push it down okay that totally does
work that's nice and then maybe I'll just make the text like really big like 3XL so we get a big
button and oh yeah what we could do is probably add pading
bottom push it up a little bit yeah that's not bad and then maybe when you hover on it it does some sort of cool
effects we can say like hover scale 105 you can also change the background if we want want let's say we'd go like a
darker blue and then boom you can totally see like when you hover on this link it's
totally saying that you're going to join all right so now for joining the server uh for the route since we already
have an invitations controller but we just have a show action why don't we add
a create action to invitations controller and to do that let's start in the routes so I'll just say like I'll do
resources this time so we can say resource is invitations then we're going to do only
create we don't want to override our show action that we already
had and now back to the invitations controller let's add a create method and
this is going to handle adding so I'm just going to add a comment real quick handle creating
membership so the membership is something that we haven't defined yet we're probably going to need like a
model to store that membership information so that we can tell that a user is a member
of like all these servers so we're probably going to have a membership model and it might even be like a
server colon colon membership I think that's a good way of doing it just in case we ever want to add a different
membership model and I I just kind of like names spacing stuff I think it's pretty
clean all right so yeah cuz right now I'll show you what happens if we do click like join well it actually doesn't
go there so let me fix that button so it does hit the create action so if we go back to invitation
show right here on join server let's change this to go to
invitations path oh right and we're going to have to pass in let's pass in just like the
same unique ID about that or actually we can just pass in invite
link I wonder what's the best way of doing probably with the unique ID so we'll pass in unique ID like this we
can join server uh although usually for like a crate path it's not going to know what
to do with this so let's manually specify the progam that we want set so
unique ID is set to this and then I'm going to make this make a post request instead of the default get I'm going to
add a data key and I'm going to set the turbo method to post all right
so now what'll happen if we click it should actually go to that invitations controller create and as you can see
it's working perfectly so then what I'll probably do is I'll just uh add a before
action to set invite link so that we don't have to you know duplicate code we
can just clean it up by creating one method down here in the private section so now we have the invite link available
in both places so then in create we're going to have to somehow like create a
membership for the server so that's the next thing that we're going to add and I think we're going to need a new model
for this uh so let's go into the terminal I'm going to clear this out and
then let's generate a brand new model for Server memberships so to do that I'm
going to type in RSG model to generate model it's
going to be server SL membership and then a membership is going to belong to a user user col belongs to and it's also
going to belong to a server so server belongs to and that's really all we need I guess for now so I'm going to press
enter to generate this again it's going to ask to override the server do not override the server because we already
have all that custom code and like all of those associations so you don't want to override this make sure that you
press n for no we can even check out the migration although I'm already pretty confident in
it so it looks like we're creating a table server uncore memberships and it's going to belong to a user it's also
going to belong to a server and then we can just migrate the database to add this new table so do reals DV
migrate and perfect so now we can go ahead and start the server again and what I'll probably
do is I'll go and update the models so like always when you do a generation of
a new model uh as you can see we got the new model inside a model server membership and it does know that it
belongs to a user it knows that it belongs to a server but these two models don't know about server membership yet
so let's go over to the user model first of all and let's let's add a thing to
add that Association so let's do has many server memberships and then the class name is
going to be server col membership and I think that's probably
all we need uh we can probably at at that point we can add another method but I don't want to get to that yet let's
let's save that for later just to show like you know the servers that it's joined because you have owned servers we're going to in a second we're going
to add join servers as an association let's just start with this
uh server memberships and then let's go over to the server. RB we also add has
many call it server memberships but since it's already the server model I'm just going to call it
memberships and the class name is going to be server col col membership
ship and I think that's good now let's go over to the invitations controller
and we can handle creating the membership so right here we're just going to say current
user Server membership. create and then of
course we're going to need to pass it into server we say server is invite link. server but one thing we
probably want to handle is this uh before action for invite link it's not checking it's not like redirecting or
anything if we don't find a invite link so we probably want to handle that in the create route you say redirect to
root path unless invite link.
presentes I think that's a good way of checking so if there's no invite link it's just going to redirect to root path we could even add an
alert and say like no you say
invalid invite link all right but in the other case we're
going to create the membership and then let's also just redirect to the root path but we can
add we could add a notice if we want I don't really care about adding a notice just yet let's just keep it really
simple and see if this works uh we might also want to check if
there's already a server membership so maybe instead of saying create we can say find or create by just in case
someone like accidentally know clicks the button twice we don't want to create multiple memberships and have anything
get messed up so let's see if this works try to click join server and I mean nothing
happened so if we look in the terminal though we got an insert into server memberships so it looks like that did
work so the next thing that we' add is yeah that that other Association so
that's what I was talking about let's go back to the user model so so now that you have server memberships let's add
another has many for join servers you have own servers you also have join
servers and join servers are going to be through so in rails you can do something
called has many through so you have a Association through another Association
and it just kind of does like some SQL magic to you know grab that Association
through this joining model so to add that all we have to do is just say
through and server memberships go ahead and do that and now
we should be able to see the join servers and to test that out real quick I'm going to go into the
console I'm going to do real SE again to the console and I'm going to check the user. last and then I'm going to check
join servers and we get an error uh it says could not find the ass The Source
Association join server on join server servers okay so that's where another
thing comes in so they're thinking that we're looking for an association called join server uh but we're just looking
for one called server so we need to set the source explicitly and the reason why we're
doing that is because because I want to use a custom name join servers I don't want to just say like you know has many
servers because we already have owned servers I want to separate them so all we have to do is just say the source so
the source is just the server and then what it's going to do is it's going to look at all of your server
memberships and it's going to pull out the server for each one and then return it for join servers so let's go ahead
and test this again but first we're going to have to reload the console just so we get the new code and then we can
try to run this again user join servers and check it out this is the server that
I joined so yeah that is pretty awesome just flowing we're getting this
app built is beautiful so I mean yeah at this point all we have
to do really is just show the servers that a user in is inside of so right here on the side panel right now we're
only rendering own servers so we also have to render join servers and to do
that we can go over to the Views dashboard show page actually the dashboard sidebar and then what we'll do
is why don't we wrap up this link for Server into a partial let's create a partial inside of
the dashboard Bo folder called underscore server
htmlv then we can just drop this code in this is going to be reused for both cases and we might also want to add like
a check but we can get to that later okay so on the sidebar what we're going to do is instead of even doing the each why
don't we do a little uh quicker way so we can just say render
partial you have to do it this way you have to say partial with the key and then we're going to put the name of the partial which is server now we can set
collection directly and just pass in own servers then what I'll do is I'll copy
this we'll just have two so one for own servers and one for joint
servers boom when we reload we can now see that this is the server that I've joined I can go into it and I can start
talking in chat too and as you can see it has my
username this is pretty awesome now one thing you'll notice is
you kind of have to like scroll down to see the chat that's something that we probably should fix but for right now
this is just so cool so I'm going to try to test it out with two people in the same server so if I go back to the
server six is what I called it I go to the L room
uh that was interesting actually I don't see the message I say hey over here check it out
said by Young Indigo if I reload on the left should see the new
message uh and yeah this is pretty cool not real time just yet right now
we're not really like broadcasting or instantly updating the messages on both sides that's something that you
definitely want to do right away for Discord it's supposed to be a realtime chat but this is already so cool we have
a chat room and it does kind of work you just have to reload that's something that will fix very
soon all right so now that we have the simple chat app set up there are a few
improvements that we could make and I just want to show you guys how to do that and like just add some sprinkles to
make this app a little bit better so the first thing one thing that I just
realized is that we're still showing the create channel button even for users that aren't the owner and we definitely
want to only show that button if you are the owner because you don't want some random guy creating channels
in your server without your permission so let's go ahead and fix that and I'm going to start by going to
the controllers uh let's go to servers channels controller and what we want to
do is we want to add some authorization to this so let's do
authorize owner and if you remember we already made a method called authorized owner and it was inside of the invite
links control controller but I also want to use it inside of the channels controller so probably what we want to
do is move this method into a
shared method so what what usually what we do is we can create a base class
inside of the servers controllers we'll have the servers base class and then we can have all of
these controllers that need to inherit from that inherit from the base
class so I'm going to go ahead and do that by creating a new file inside of the servers folder and I'm
going to call it base controller and then we're going to add the module for
servers and then we're going to add the class base
controller and this is going to inherit from application controller and then what we can do is we can go back to that
invite links controller and grab the authorized owner method and I'll go and put this inside of the base controller
and I'll put it inside of a protected section so the reason that we're use protected is because protected means
that all these methods can get accessed by controllers that inherit from this
class whereas the private method you would not be able to access the method this inside of the other class so make
sure that you're using protected and not private and then let's go back to the channels controller and I'll just make
this inherit from the base controller although I do need to move this servers
into a module just so that it knows about the context of the base
controller I'm just going to indent this and then back to the invite links
instead of inheriting from application controller let's inherit from base controller and then what we can do is we
could even move that authorize owner into base controller but I think it's a better idea just to use the method
because we still have to set the server first before we can check if the server owner is equal to the current
user so now that we got the authorization done I'm going to also hide the link on the page so that when a
user comes into a server they don't see the option to create a channel so that
would be inside of the app views uh servers
channels wherever we had that sidebar so I think it's the server it's probably
the server sidebar so inside of here where we have the link to create channel we just want
to limit this to only show if the user is the owner so we'll check if server.
owner equal to current user otherwise it would just not show this link then we can end this
off so then we'll be reload we no longer see that create channel Button as a
guest in the server but the owner should still be able to see that button so yep
it does work perfectly and we can still create the channel so let's add another one just going to
call this another Channel and boom now we have that another channel here and as
a guest I can go and access this channel although oh it looks like there is an
issue here because when you go to show the channel we're still doing like the authorized owner so let's go back to the
controllers and the servers channels controller and instead of just doing authorized owner for all of the actions
we want to set this to only go to a specific action so let's do before
action uh we're going to do the authorized owner let's only do it
on no I'm going to copy this percent I uh method that we're doing down here
just to make it a little bit easier and I'm going to specify for channels we only want to do
new create uh or actually probably we could just do accept so accept show cu show is
the only one that all of the users are going to be able to view if we reload now we should be able
to go back into the channel and it does work that's good we can send messages but they're
still not getting broadcasted which is that's probably like the biggest thing that you want to do on Discord but the
cool thing is that it's very simple to handle so all we have to do is go over
to that view let's go to the servers channels show page and in inside of this
turbo frame tag we can add a turbo stream frame so let's do turbo stream
from and then we'll just pass it into server channel so everybody who is inside the
channel they're going to be it's going to open up a websocket connection with
this identifier which is just the server channel that you're inside of so that's
great and then all we have to do is go over to the model or actually first we
need to add an ID to this section that rendering the messages so let's just add
like an ID of messages and it's good that we already have it in partial because that'll make
it easier to broadcast into this section so now we can go over to the models and
go to the server actually the channel message model and we could just add an
after create commit and this will be a new method that we create called
broadcast new message and I'm actually going to put this in the private
section and we'll create the method with the broadcast new message name and then
inside of here we are going to broadcast update to we're going to Target self
which is the or actually not self we're going to Target server Channel because that's where the user is streaming from
and then we can set a Target or actually this is this is the streamable so we're
going to broadcast to this identifier then we're also going to set the target which is the ID on the page that you're
going to update actually we're not going to do update we're going to do aent my bad update would replace all the content
inside of the element we just want to add the message to the end of that element so we're going to do broadcast
to pen 2 and we're going to broadcast to a server Channel and we're going to set the target
to messages and then we can set the partial the partial
was is like in the view it's view servers channels uncore message right
here so let's add that path servers channels message then we're going to set
the local so we have the message which is just going to be self because we're inside of this channel message model
already and this right here should actually set up the real time capabilities so let's test it out so if
we go back reload both of these Pages join into the channel we should be able to talk in
real time now if I say yo check it out it shows up on both
sides hey hey this is pretty awesome so now we have a realtime chat
using Hotwire and Ruby on Rails it's pretty
beautiful I know there's definitely a lot more that we need to do especially like the scrolling
functionality but it's really not too bad right now but of course there's always those
sprinkles like what we probably want to do is when a new message comes in we could automatically you know scroll down
to keep keep this scroll at the bottom and then of course in the future we don't want to just render all of the
messages because there might be like hundreds and thousands of messages so we actually just want to limit those and
then like maybe as you scroll up it previous messages so we can do some
sprinkles like that but I think this is a great place to end the first episode in the series because we already built
basically the whole app this has been a crazy video I hope you guys enjoyed it
stay tuned for future episodes in the series I'm really excited to be making these videos and yeah I can't wait to
hear what you guys think about this yeah has been great