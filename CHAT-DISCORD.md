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
back so I'm going to look up add forms plugin to form

try to add this into our code although already I'm getting some errors I don't think it likes
that 

```
@plugin "@tailwindcss/form"; 
```

haven't implemented in our app yet for example the biggest thing that I was thinking about is the username of course
you have to set a username when you're setting up for Discord and that's what people are going to see as like your username name they actually have a
display name field too so you might have two like a display name and a username but we could keep it simple and
just use a username for now so I'm actually going to sign out
and to sign out we don't even have an option to sign out so I'm going to quickly add a link so I can sign out so
to do that let's go over to the app views let's just go to the layouts application and let's might as well just
put a little nav bar `app/views/layout/application.html.erb` 


```
  <body>
   <%= render "layouts/navbar" %>
   <%= render "layouts/alerts" %>
    <main class="">
      <%= yield %>
    </main>
  </body>

```

up correctly all right and it's totally working just like how I expected it so if we click home that would bring us
17:04
home and then what I was thinking is for right now I'll just add a little button to sign out so what we'll do is We'll
17:10
add a link to say sign out and this going to go to
17:15
destroy user session path this will destroy the user session and sign them
17:21
out and as far as styling I guess I'll just do like a
17:26
little let's do a gray background some
17:32
padding rounded although this is definitely extra we don't need all of this because I'm probably just going to get rid of this button anyways once we
17:38
continue in the series or continue in the video I guess and then what we're going to need to do is to make this actually create or to
17:46
make this send the correct request that device is expecting we have to change
17:51
the turbo method to send a delete request instead of the default get request that a link usually would send
17:58
so to do that I'm going to set the data to an object and then inside of that I'm
18:04
going to set turbo method to use delete as the request type that it's going to
18:09


send that's really all we need to do so if we go back in here and then click sign
```


<div class="w-full h-16 bg-gray-500 flex justify-center"> 
  <div class="max-w-5xl w-full flex items-center justify-between"> 
    <%= link_to "Home", root_path, class: "text-xl text-gray-100" %> 
    <%= link_to "Sign out", destroy_user_session_path, 
        method: :delete, 
        class: "text-xl text-gray-100",
        data: { turbo_method: :delete } %> 
  </div> 
</div>


```


out it actually did sign us out successfully as you can see on the alert
18:20
although the sign out button is still there that's just because we haven't put any like double check that you that we
18:27
only show this to users that are signed in but we can quickly add that by adding to the end of this link to we can just say
18:33
if current user and then we reload we'll see that the button is not there because it's
18:38


```


<div class="w-full h-16 bg-gray-500 flex justify-center"> 
  <div class="max-w-5xl w-full flex items-center justify-between"> 
    <%= link_to "Home", root_path, class: "text-xl text-gray-100" %> 
    <%= link_to "Sign out", destroy_user_session_path, 
        method: :delete, 
        class: "text-xl text-gray-100",
        data: { turbo_method: :delete } if current_user %> 
  </div> 
</div>


```


only going to show up if there is a current user that's signed
18:44
in all right so the next thing that I'm going to do is I'm going to extend the
18:50
device form to allow a username as well as the email and then we can even extend
18:57
the login section to allow signing in with either username or email that's a
19:02
pretty standard thing to do so first of all what we probably want to do is we want to block off or we want to restrict
19:09
this dashboard page to only the users that are signed in so we still haven't done that yet and what we can do to fix
19:15
that is go into our code and let's go over to the controllers and let's just go to the application controller and I'm
19:22
going to add a before action at the top so we say before action authenticate
19:27
user just like this


```
class ApplicationController < ActionController::Base
  
  before_action :authenticate_user!
  
  # Only allow modern browsers supporting webp images, web push, badges, import maps, CSS nesting, and CSS :has.
  allow_browser versions: :modern
end



```




 and that means that any controller or action inside of our
19:33
reals app will now be restricted to only signed in users so if you're not signed in it's going to redirect you to the
19:40
signin page and we can take a look at that working by just reloading our app
19:45
and you should see immediately we get this message that says you need to sign in or sign up before continuing and it
19:51
brings us to the login page so now that we're here I'm going to go over to the sign up page the create an account page
19:59
and I'm actually going to modify this to allow a username field as well as the
20:04
email so to do this we have to add to the `permitted parameters for device `so I'm just going to look that up real quick because probably the easiest way to find that
20:17
answer let's look up add device username and this guy seems to have a good
20:23
tutorial uh it was a couple years old but things really haven't change that much for
20:29
device like not a bit so let me take a look let me scroll through here so this
20:34
is the part that we're going to do is this section right here we're going to
20:41
actually I'll just copy all this code and drop it into our application controller and then I'll kind of walk you guys through so you can see what's
20:47
going on all right so now that we have the code in the controller what we're doing is we're saying a before action we
20:54


are doing this custom method that we created but we're only doing it if fits the the device controller so we're not
21:01
going to run this on like every action in our app because that's not really necessary it's only needed if it is the
21:07
device controller and now another thing to note is that we're putting it inside of a protected method instead of private
21:14
that's really important because protected means that the controllers that inherit from this application
21:21
controller can access this method but if it was inside of a private they would not be able to access it and it would
21:27
just get blocked off so you need to make sure it's only in protected not in private if you're going to have any private methods just make sure to put it
21:34
underneath like that but right now we don't need any private methods and yeah

```
 before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:name])
    devise_parameter_sanitizer.permit(:account_update, keys: [:name])
  end



```

21:41
not at this point so now I'm going to check out the code inside of our method so what we're doing is we're permitting
21:48
two different things well actually we're permitting the same thing except for
21:54
we're doing it for sign up and account update so this sign up is like the initial ual registration of course and
22:01
then account update is when you're updating the account and now we can set the keys that you want to permit so
22:07
really you just have to add any additional keys that aren't the initial keys so for us we're going to have a
22:13
username so I'm going to replace the name with username and now this is what the final code looks like


```
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
  # Only allow modern browsers supporting webp images, web push, badges, import maps, CSS nesting, and CSS :has.
  allow_browser versions: :modern

  before_action :configure_permitted_parameters, if: :devise_controller?

  protected

  def configure_permitted_parameters
    devise_parameter_sanitizer.permit(:sign_up, keys: [:username])
    devise_parameter_sanitizer.permit(:account_update, keys: [:username, :avatar])
  end
end
```







 so we're
22:19
running this before action which is going to configure our additional settings to set the username now
22:26
actually we don't have a username field on our mod model so we're also going to have to add that
22:31
username uh and we can go and do that right now by going into our terminal I'm
22:38
going to stop the server real quick and I'm going to run a migration command so I'll say realg migration and we're going
22:45
to do addore username to users then username will be type
22:51
string we could also make this unique right now if we want to make sure that usernames are unique but one thing
22:58
that's is actually that that Discord doesn't do unique usernames instead they
23:05
give you a I think like a four number digit like some some amount of digits at
23:10
the end of your username to make sure that it is unique so that's something that I want to add also so we might want
23:17
to add that field too so we could have our username string and then we could do space and add the migration for the
23:23
numbers so let's just say like user
23:28
user numbers let's just call it that and this could be type I guess
23:34
integer and then we're going to have to figure out some way to validate this to make sure that it is unique but for
23:40
right now I think this looks pretty good so we're going to add these two Fields the username and the user
23:46
numbers
```
rails g migration g migration add_username_to_user username:string user_numbers:integer 
```


 and after we've done that oh yeah if you want to check out the migration make sure that everything is
23:52
correct you can just C that file real quick and see what we're adding

```
 cat

```
 so we're adding a new column there actually two
23:59
new columns to the user table we have the username and the user numbers so that looks good to me now we can just do
24:06
ldb migrate to migrate the database 

```
rails db:migrate


```



and we can restart the
24:13
server all right and I'm going to go back to our code and still nothing is different but we have the whole setup to
24:21
pass a username through the signup form so at this point all we have to do is add an additional field to the form and
24:28
it will work CU it's expecting a username now so what we can do is we can
24:33
go back into our code editor and I'm just going to close out all the stuff real quick let's head over to the app
24:40
views and let's go to devis registrations new and right underneath email I'm
24:48
actually just going to copy this field to make it a little bit easier and I'm going change it from email to
24:54
username and then for the field it's just going to be a text
24:59
field and we don't need autofocus because autofocus is usually just for the first item to tell the browser like
25:06
which you know form which field to snap onto when it's loading the page we're also going to change autocomplete to
25:13
username and that's really all we have to do that looks pretty good


```
      <div class="field mb-4">
          <%= f.label :username, class: "mb-2 text-lg" %><br />
          <%= f.text_field :username, autocomplete: "username", class: "w-full rounded-lg bg-gray-50" %>
        </div>


```




 we can reload and now you'll see that we have
25:19
the username field on our form so that's awesome and then if you want to make sure that the uh user settings page also
25:27
has that we can go go ahead and copy this field over to registrations edit real quick just like that and now you'll
25:34
be good to go for signing up and also editing the accounts 



```
      <div class="field mb-4">
          <%= f.label :username, class: "mb-2 text-lg" %><br />
          <%= f.text_field :username, autocomplete: "username", class: "w-full rounded-lg bg-gray-50" %>
        </div>


```


so what I'll do is I'll come in
25:39
here and I'm going to test this out by creating a new
25:47
user just going to fill out this information and then for username just do
25:52
Indigo and I'm going to fill out my password and sign up boom just like that we've signed up
25:59
now I can't really tell if I have a username yet so what we can do is let's put the username up here in the nav bar
26:05
to tell if we are signed in and if we have that username so to do that we're
26:10
going to go to the Views layout snapbar file again and I'm actually going to
26:16
create a div around the sign out link and that'll just hold all of our elements that are on the right side app
26:22
bar so we'll just do div I'll give it a flex item Center
26:28
Gap four so that should space it out enough and we can just close out that
26:35
div and then what I'll do is I'll move this if current user to outside of the link and I'll actually just wrap our
26:40
whole div say if current user and I'll indent
26:46
this and we'll add the end so we're only going to render this
26:52
content if this check passes so this is a cool thing you could do with embedded Ruby where you can you just do a if
26:58
statement and then if there's no current User it's not going to show any of the content here and inside of here last
27:05
thing I'm going to do is I'm going to add a
27:11
span let's do a little bit of stying and then I'll print
27:18
out the current user. 


```
<div class="w-full h-16 bg-gray-500 flex justify-center"> 
  <div class="max-w-5xl w-full flex items-center justify-between"> 
    <%= link_to "Home", root_path, class: "text-xl text-gray-100" %> 


 <% if current_user %>

 <div class="flex items-center grap-4"> 
 <span class="text-xl text-gray-100 "> <%= current_user.username %>  </span> 

    <%= link_to "Sign out", destroy_user_session_path, 
        method: :delete, 
        class: "text-xl text-gray-100",
        data: { turbo_method: :delete } if current_user %> 
  </div> 
  
 <% end %>

  </div> 
</div>


```



username I'm going to reload and boom we
27:24
got the username showing up so that means it did work we were able bble to create our
27:30
account and we have a username so the one thing that we didn't
27:36
handle is setting the numbers that's something that I would want to do right away so to set those user numbers uh we
27:43
can probably just go to the models user. RB and I can define a method here so I'm
27:49
actually going to add a private section now we can create a method that's going
27:55
to be set user num and this will get run I
28:02
think probably just before validations because I'm probably going to add validations to make sure that the user
28:08
numbers are correct so we can say before validation set user numbers and then
28:15
inside of here we can say self. user numbers equals well whatever the numbers
28:21
would be so we're going to need four different numbers that are unique that
28:27
are not taken by anybody else so I don't even know the best way
28:32
to do this that's where it becomes kind of tricky because we have to check first of all the
28:38
username so what other users have the same username and then what numbers they have so it becomes kind of tricky but I
28:45
think we can probably do some sort of query in here I don't even know if this is the most optimal way to do it you
28:52
guys are always free to do your own solution but let's just say like
28:59
other users so I'm going to create a new variable like other users same
29:04
username and I'm going to set this to a query which is going to say user.
29:10
whereare username is going to be username all right so we're going to
29:16
find other users with same username and what we can do is we can
29:22
grab what should we do I guess I'm almost thinking that we could start at like one and then every time a new user
29:30
signs up with the same username you just add one to that number that actually might be a great idea now think about it
29:37
so all we have to do is do do count on these so the other users with same
29:42
username just do do count and we could do plus one that sounds pretty good to me that
29:48
seems like a fair way to make sure that you know whenever you create an account you should have the right amount of
29:54
usernames or the right amount of uh the right number that's unique so this seems good and what I'll
30:02
probably do is I'll do when I'm do when I'm setting this before validation I want to add a if key so we only want to
30:10
run this if then we're going to add a I think this is called a Lambda it's
30:16
basically just a fancy way to have a little bit of code to determine if it's true or false for the if key so inside
30:24
of this the blocks or the the hash Keys whatever the squiggly
30:30
brackets we can check so we only think about it we only want to run this method
30:35
set user numbers if we don't already have user numbers to find so we'll say
30:42
if usern numbers. nil or we could also just saym and I think that's a pretty good
30:48
way to do it so now since we already have created the account and we didn't
30:55
run this code I'm just going to manually run this method and make sure that it works from the
31:00
console
```

class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable

  before_validation :set_user_numbers, if: -> { !user_numbers.present? }


  has_one_attached :avatar
private

  def set_user_numbers
    other_users_with_same_username = User.where("lower(username) like lower(?)", "%#{username}%")
    self.user_numbers = other_users_with_same_username.count + 1
  end
end
```



 so I'll just stop the server real quick and open up the console with realc and I'll just say user. last.
31:08
saave and it should automatically try to create or set the user numbers but we
31:14
actually got an error undefined method empty for nil so I guess empty doesn't work because it's already like the user
31:22
numbers is nil in the database so I guess what we can do is we can we
31:27
can say presentent we can say if not so we'll put a exclamation point before we do this
31:36
code and it'll just check if not user numbers are present so if it's nil or if
31:42
it's blank or if it's anything like that then we can retest this but first we have to reload our console so there's
31:48
actually a method that we can run called reload with exclamation point which will reload all of our code so we get the new
31:55
stuff without actually leaving the rails console




```
reload!

```



 then we can just rerun that same code
32:01
Save the Last user and it looks like it did update the user which means that it
32:06
probably did work so I just want to check the user. last and see what we have so I'm going to take a look we have
32:14
user numbers check it out 



```
User.last.save

```


```
User.last

```



it actually said it two because we're using count do
32:19
count plus one just to be safe and I think that's still a good way of doing it so that's my user numers is two and
32:27
yeah that looks pretty good what I'll do is I'll exit out of here restart the server and then I want to display the
32:34
user numbers that's usually something to do in Discord so like right next to the username we'll just do pound sign and
32:40
then the numbers so I'm going to go and Implement that inside of our code so let's go over to the Views layouts
32:47
nowbar again and right here in this span where we're rendering the username I'm
32:52
going to go outside of the embedded Ruby for a second and just put a pound sign and I'm going to go back back into
32:58
embedded Ruby I'm going to do the current user user numbers just like that and if
33:05
we reload we should see our username plus the numbers that we have and I
33:11
think if we create a new account it should automatically get a you know a
33:16
new number so I'm going to test that out real quick by going to
33:22
incognito loading up local host and then creating a new user account
33:29
so let's do that real quick I'm going to use the same username
33:35
Indigo sign up 



```

 <span class="text-xl text-gray-100 "> <%= current_user.username %># <%= current_user.user_numbers %>   </span> 

```


okay wait that's so weird okay now now
33:42
we get the number one which is interesting and I think I know what's
33:48
happening because inside the user model we're running before validation so what would happen is that if there's no users
33:55
with the same username it would actually come out nil but you guys might be thinking wait it is the same username
34:02
Indigo Indigo but there is a slight difference on the left side the I was
34:07
capitalized and on the right side it's not capitalized so what in our query we're not handling
34:14
capitalization which means that yeah this is not working right now so if you
34:20
wanted to handle capitalization we have to do a more fancy query so I'll show you guys how to do that because we
34:25
definitely do want to handle capital cap ization I think if you have the same username but different capitalization it
34:32
should still be like the same username so let's go ahead and handle that by instead of setting our query
34:39
with keys I'm going to set a string and we'll say where username is like and
34:46
then we could do a question mark So when you do question mark it
34:52
means that you're trying to do interpolation in your query and this
34:57
makes your queries way more secure cuz it
35:03
prevents uh like some sort of hacking I forgot the word for it now like but basically if we had
35:09
just you know rendered username some guy could technically hack the query and get
35:16
anything that they want out of this so it's always a good idea to just do this safe interpolation which basically just
35:22
means use a question mark then we'll do comma put another string we can put whatever data we want to put into that
35:28
query so I'm actually going to do double percents which I think this means like
35:34
check from the start to the last like it it makes it more specific I think that's important and inside of it I'm going to
35:41
do a string interpolation in Ruby and I'll just pass in username and I actually want to lower
35:49
both of these so we can go lowercase for each one and to do that we can just wrap
35:54
this in the lower so we do lower username and then lower the question mark and I think this should work pretty
36:02
well so I'm going to go ahead and test this in the console so I'm going to open up RC


```
rails c

```

```
User.where("lower(username) like lower(?)", "%#{username}%")
```

```
./bin/dev

```


 and
36:08
I'm going to set username equal to Indigo that's the user that I have and then I'm going to run this query and see
36:14
what happens

```
username = "kevin"

```



 and boom just like that we have the two users even though they had different capitalization our query did
36:22
work that is just awesome 

```

User.where("lower(username) like lower(?)", "%#{username}%")

```


so I'm going to exit out of here and I think we're good to go guys that
36:28
was just like one little small thing that I noticed not a really big deal but
36:34
it could be important later yeah I think from now from now on we're good to
36:42
go okay


```
username 

```




 so now that we have our user account set up and we're able to sign in
36:47
we also have the whole user numbers thing configured that is really awesome
36:53
and now we're going to move on to the next step which is going to be users having the ability to

## create servers
 so that's something that we haven't done yet and what I'll probably do is I'll just like change the styling on this dashboard page to make it look a little
37:08
bit more like how Discord or like a chat platform might be so I'm almost thinking
37:13
we'll have like a sidebar where you can view all your servers and then you'll have kind of the rest of the space will
37:18
just be for the active chat that you're inside of yeah this will be really cool
37:25
so I'll probably just the first thing I'll do is just create the new server model and to do that I'm going to do a
37:31
scaffold because when you scaffold it makes everything way easier it will
37:36
generate all the views that you need like the basic views and of course we are going to want to customize them but
37:43
I think scaffolding just gives you pretty nice Head Start so let's jump right into the terminal I'm going to
37:50
clear this content out and then let's set up our scaffold for the servers model so what we can do is we can run a
37:56
reals G scaffold and then you'll put the name of your model that you're going to generate
38:02
so I'm going to call this server and a server is going to have all these different attributes that now we're
38:07
going to have to think about so the first thing that's really basic is just the name so the name of the server which
38:13
will be a string by default and then a server will have an owner so actually
38:19
the layout for servers is it's going to be there's an owner of a server and
38:25
there's also members of the server but both of those are still going to use the user model and so we're going to have to
38:31
use a little bit of rails magic to make that work and I don't want to just say like you know server belongs to user I
38:38
want to actually say server belongs to owner just so that's way more readable in the code so let's just add that owner
38:45
belongs to just like this and then we'll handle the members later because that's kind of like an additional table that
38:51
will add to allow users to join a server so I think this looks good I
38:58
don't really think there's much else that we could add to servers right now so what I'm going to do is I'll press
39:03
enter



```
rails g scaffold server name owner:belongs_to 

```




 to generate this and it's going to do a bunch of stuff it's actually going to create the migrations the model the
39:10
routes the controllers and everything so that's what I like about scaffolds but now one quick thing I'm
39:17
going to do is I'm going to go and edit the migration because right now it's going to look for an owner model or an
39:23
owner database table but we don't have that so we're going to have to slightly change our code so to do that I'm going
39:30
to open up our code editor and go over to the DB migrate folder and then we're going to go to the latest migration
39:37
where we have this migration setting that belongs to owner no false and really the important thing here is
39:43
changing the foreign key so right now we just say foreign key true but what that's going to do is it's going to
39:48
create this whole thing where it's looking for an owner's table when we don't have one so instead we can add
39:55
some early brackets and inside of here we can say I think it's two table
40:02
although I'm not sure it's either on table or two table there's like I can
40:07
never remember this I'm going to guess it's two table and then when we migrate it should tell us if that's wrong or not
40:13
we're going to say for and key two table users so now it knows that it should look for a user's table instead of an
40:19
owner's table 




```
t.belongs_to :owner, null: false, foreign_key: { to_table: :users }

```



now we can go back into the terminal and run reals DB migrate do
40:25
migrate the database



```
rails db:migrate

```


 and there wasn't any errors so I think we did do that correctly so that's perfect so now I'll
40:32
just restart the server with


```
bin/dev

```

 and I'm going to quickly go and check out our
40:38
app models server. RB and oh yeah there's definitely something that we
40:44
have to change here so right now it says server belongs to owner and in reals it's going
40:50
to look for an owner like an owner model but we only have a user model so to
40:56
switch that up we can say 


```
class Server < ApplicationRecord
  belongs_to :owner, class_name: "User"
end

```


I think class name user so now it knows it's not
41:02
looking for an owner model it's actually looking for a user model and now we're going to go over to user.rb and we're
41:09
going to add a has many so that we can link the
41:14
servers to the users so what I'll actually do is I'll say has many owned
41:19
servers so these are the servers that a user has created you could also call it like created servers but I think owned
41:26
servers makes sense since we have that owner attribute and we're going to also
41:31
have to set the class name here to go to the server model because we're not looking for an own servers model we're
41:38
looking for just a server model and then I think sometimes you have to say the
41:43
foreign key so like what foreign key did we use and if you guys remember in that
41:48
migration the foreign key is owner ID so I think we just say like owner ID possibly
41:58
right here um yeah although we can totally
42:03
make sure

```


class User < ApplicationRecord
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable, :trackable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :validatable

  before_validation :set_user_numbers, if: -> { !user_numbers.present? }

  has_many :owned_servers, class_name: "Server", foreign_key: "owner_id"

private

  def set_user_numbers
    other_users_with_same_username = User.where("lower(username) like lower(?)", "%#{username}%")
    self.user_numbers = other_users_with_same_username.count + 1
  end
end


```








 that this works there might be something else that we have to add but I'm going to quickly verify this by stopping the server I'm
42:11
going to clear this I'm going to go into rails console `


```
rails c
```

```
User.last
```



and I'm going to go to the last user and I'm going to try to load
42:17
up the own servers and see if we get an error so 


```
User.last.owned_servers
```

 it looks like there's no error
42:23
but I think this actually does work although we're going to have to test this out by creating this server so I'm going to restart and go
42:31
back into our app and let's go ahead and style this dashboard page a little bit better real quick and then we can add in
42:37
the link to creating a new server all right let's go ahead and
42:44
start working on the styling for this page so the first thing I'm going to do is just go over
42:51
to code I'm going to close all these real quick let's go to the app views
42:57
dashboard show page so right now we have this basic little like title and text
43:03
that's just default in the dashboard what we can just do is delete this real
43:08
quick reload and now we have no content and what I want to do real quick is I'm going to show you how much space this
43:17
show page is actually taking so I'm going to quickly add a div and I'm going to try to take up the full space on the
43:23
Page by doing width full height screen so H screen and then I'm going to add a background color so let's just say EG
43:30
Indigo 500 let's close out the div and then I'm going to go and
43:37
reload and as you can see this is how much uh space that dashboard is taking
43:43
up so you'll notice that there's a bunch of padding on the edges and that is padding that's added inside of another
43:50
file so in the layouts application file we have this main container which is
43:55
wrapping the yield and inside the yield that's where all of our views are actually rendered so this is going to
44:02
add like some additional padding that we probably don't want cuz it's going to mess with our styling so what I'll do is
44:07
I'll just remove that main tag and make sure that this is like this
44:14
and also make sure that you have that yield because if you get rid of the yield well things are probably not going to
44:20
work and that's reload and now we have the full page you know getting taken up
44:26
by that div so that's great so now we can go into the show page and we don't really need this code
44:33
anymore what I'll do is I'm going to add a top level div which is going to be full width and why don't we do Min
44:40
height screen so it's going to be at least a minimum of the full screen then
44:45
we can add a background color so whatever background color you want to have for your site just say it's like BG
44:52
gray 700 see how that looks so now we have this nice like gray color although I don't like it that much go with a dark
44:59
Indigo instead I mean it's not bad
45:05
right it's not terrible it actually does remind me of Discord now that I think about it I think that's the kind of the
45:11
theme that they go for



```
<div class="w-full min-h-screen bg-indigo-900 ">

</div>


```


 and then what I was thinking is we're going to add a sidebar which will take up like a little
45:16
bit on the side and that's where we can have the button to create servers and also you know viewing all your servers
45:23
that you have so what we can do is inside of this uh show inside of our div
45:30
that we created why don't we render a new partial I'm just going to
45:35
render I'm going to call this sidebar now I'm we don't have to specifically
45:40
set the full path at least not yet because we're rendering this inside of the dashboard folder it's going to
45:47
already look for partials that are inside of the same folder


```

<div class="w-full min-h-screen bg-indigo-900 ">
<%= render "sidebar" %>
</div>

```




 uh in contrast to the layouts if
45:54
you render anything inside of the layouts application you have have to hardcode the full path otherwise it's
45:59
going to try to use whatever path you have when you're rendering that specific controller so that's like one thing that
46:06
you you'll learn that as you keep going and developing your apps back to the dashboard show page if
46:13
we just say this render sidebar it's going to look for that partial with the same name so let's go ahead and create
46:18
that file which will be a partial so we're going to use underscore call it underscore sidebar. html.erb and then
46:26
inside of the sidebar file we can add a div class and let's just make this take
46:32
up a certain amount of width so it could either be like 64 96 or if you want to
46:38
do your own width this is just with Tailwind of course Let's Do height full
46:43
and I'm going to give it a background just so we can make sure that it's coming through so let's do BG gray
46:49
700 which should stand out from the Indigo so if you reload I don't actually
46:54
see anything I think it's because we're just saying height full but we might as well say like Min height screen just
47:02
like we did for the other one so it actually shows up so if we do that inight screen





 boom now we totally do see
47:09
it we have this whole like sidebar and I think it is kind of a bit a bit large so
47:15
I might reduce this to with 80 a little bit smaller all right there we go then
47:22
we can hop right into adding that link to create a new server so that's what I'll probably do right away and yeah I
47:30
think what I'll do is I'll on this sidebar I'm going to add Flex Flex call class let's give it a little bit of
47:36
padding and then I'm going to add a div for like the top elements although I don't know how many elements we're going
47:42
to really have up there doesn't even matter but let's do Flex with full and
47:48
then for now I'll just justify it at the end which means it pushes it to the right and inside of here I'm going to
47:55
add a link to this is going to be for creating new
48:00
server I guess I'll just call it create server as the text and then we're going
48:07
to do a comma and we're going to add the path to where that's going to go really that's just going to go to newcore
48:13
server path and then we could even add some quick
48:18
styling I'm just going to make it so that at least the text is a little bit lighter and boom just like that we have
48:24
a link although I might want to turn that into a button just cuz why not so
48:29
I'm going to add some padding some rounded and then we'll give it a nice background do blue background and boom


```

<div class="w-80 min-h-screen bg-indigo-700 ">
<div class="flex justify-end w-full ">
<%= link_to "Create server", new_server_path, class_"text-lg text-gray-100 p-4 bg-sky-300" %>
</div>
</div>

```





48:36
now we have a nice little button to create a server and if we click on that it actually brings us to the new server
48:42
form so that's pretty nice although I kind of want to Center this form because
48:47
I don't like how that's all the way to the left but that's just a small detail so let's go over to that uh form code so
48:55
that's inside the view servers so all of this code was generated by that scaffold that we did
49:02
and the page that we're on right now is the new page see new server page this isn't really that important though like
49:08
The Styling but it could be nice to fix it I guess if we just say MX Auto on
49:15
this div boom it already pushes it into the center a little bit and then if we do
49:20
Flex Flex call Item Center it should actually Center all the content inside
49:26
of it although that does some weird stuff right off the bat made things a lot smaller so maybe we don't want to do
49:33
that at least not yet so I'll just leave it on the MX Auto we can always get back
49:39
to this by the way but let's check the flow so when you click create server it brings you to this page


```
<% content_for :title, "New server" %>

<div class="md:w-2/3 w-full mx-auto  ">
  <h1 class="font-bold text-4xl">New server</h1>

  <%= render "form", server: @server %>

  <%= link_to "Back to servers", servers_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
</div>


```








 and yeah we
49:45
don't really have to think about styling it too much because we can always change this in a second but one thing is the
49:51
owner field we don't actually want to show that owner field because it's going to be whatever the user who's signed in
49:58
and viewing the form is is so we don't actually need to show this on the page
50:03
so right away I'm going to go over to the serers form partial and I'm going to remove this owner ID
50:10
field reload and now we have this simplified server form which is just asking for the
50:16
name 

```
<%= form_with(model: server_channel, class: "contents") do |form| %>
  <% if server_channel.errors.any? %>
    <div id="error_explanation" class="bg-red-50 text-red-500 px-3 py-2 font-medium rounded-md mt-3">
      <h2><%= pluralize(server_channel.errors.count, "error") %> prohibited this server_channel from being saved:</h2>

      <ul class="list-disc ml-6">
        <% server_channel.errors.each do |error| %>
          <li><%= error.full_message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <div class="my-5">
    <%= form.label :name %>
    <%= form.text_field :name, class: ["block shadow-sm rounded-md border px-3 py-2 mt-2 w-full", {"border-gray-400 focus:outline-blue-600": server_channel.errors[:name].none?, "border-red-400 focus:outline-red-600": server_channel.errors[:name].any?}] %>
  </div>
  
  <div class="inline">
    <%= form.submit class: "w-full sm:w-auto rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white inline-block font-medium cursor-pointer" %>
  </div>
<% end %>

```




so if I wanted to say like this is my Indigo Tech server we should be able
50:23
to create it and right away we get an `error owner must exist` but I am I do exist so I guess there's a
50:30
problem in the way that our code is or the way that we're creating the server
50:35
in the controller so let's go over there and check that out so let's go to the
50:41
app controllers servers controller


```








```
























 and I just want to take a look at the create
50:46
action because this is where we're creating the server and yeah right now we're just creating the server straight up by saying server. new instead of that
50:54
we want to create it off of the current user you could say like current user. owned servers so remember we added that
51:01
method and I feel like this should work possible it might not let's see great
51:09
server it totally worked so we just created our first server


```

class ServersController < ApplicationController
  before_action :set_server, only: %i[ show edit update destroy ]

  # GET /servers or /servers.json
  def index
    @servers = Server.all
  end

  # GET /servers/1 or /servers/1.json
  def show
  end

  # GET /servers/new
  def new
    @server = Server.new
  end

  # GET /servers/1/edit
  def edit
  end

  # POST /servers or /servers.json
  def create
    @server = current_user.owned_servers.new(server_params)

    respond_to do |format|
      if @server.save
        format.html { redirect_to @server, notice: "Server was successfully created." }
        format.json { render :show, status: :created, location: @server }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @server.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /servers/1 or /servers/1.json
  def update
    respond_to do |format|
      if @server.update(server_params)
        format.html { redirect_to @server, notice: "Server was successfully updated." }
        format.json { render :show, status: :ok, location: @server }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @server.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /servers/1 or /servers/1.json
  def destroy
    @server.destroy!

    respond_to do |format|
      format.html { redirect_to servers_path, status: :see_other, notice: "Server was successfully destroyed." }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_server
      @server = Server.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def server_params
      params.expect(server: [ :name, :owner_id ])
    end
end
ms.expect(server: [ :name, :owner_id ])
    end
end






```





 and obviously
51:16
with the scaffold we have all this like code that's not really important just
51:21
yet but if we go back to the homepage uh we can work on rendering the servers and
51:26
then we can handle like cleaning up all of these pages to make this look a little bit
51:31
nicer 


```

<div class="w-80 min-h-screen bg-indigo-700 ">
  <div class="flex justify-end w-full ">
    <%= link_to "Create server", new_server_path, class: "text-lg text-gray-100 p-4 bg-sky-300" %>
  </div>

  <div class="flex flex-col gap-2">

    <% current_user.owned_servers.order(created_at: :desc).each do |server| %>

      <div class="p-2 w-full bg-gray-600">
        <span class="text-xl text-gray-100"><%= server.name %></span> 
      </div>
    <% end %>
  </div>
</div>






```

but yeah first I want to keep it simple let's go over to the Views dashboard sidebar and let's render all
51:38
of the servers that you own so I'm going to add a div a new div and let's add the flex
51:44
Flex call class Gap two then what we'll do is We'll add some
51:50
embedded Ruby let say the current user owns servers and let's order them I
51:57
created at descending so it means use the newest or show the newest
52:05
first like the most latest servers first and let's do a each
52:11
do server then we'll end this block and
52:18
inside of here we could just simply put this code although we might want to you know refactor this into a partial in a
52:24
second I'll just add a div some padding some rounded well actually
52:30
I don't know if I'm even add a background color really all we need to do is just straight up render the server
52:36
name we say server name just like that and then we could think of any styling
52:41
that we want so yeah that is kind of bland I'll probably add some like something at
52:47
least I'm going to wrap this the server part in a span now we have something like this and
52:53
then I can add styling onto the span at least make the color a little bit lighter and then if we do want to add
53:01
like a background this element let's do with full BG gray do a slightly lighter
53:07
gray so it sticks out and yeah that's not bad I guess but you know what I want to add some margin between this and the
53:15
button do margin top four and boom now we can see that this
53:20
is our server that we created right here so I think that looks pretty cool




```

<div class="w-80 min-h-screen bg-indigo-700 ">

<div class="flex justify-end w-full ">
<%= link_to "Create server",
 new_server_path,
  class: "text-white bg-red-700 hover:bg-green-800 focus:outline-none focus:ring-4 focus:ring-green-300 font-medium rounded-full text-sm px-5 py-2.5 text-center me-2 mb-2 dark:bg-green-600 dark:hover:bg-green-700 dark:focus:ring-green-800 my-6",
    data: {turbo_frame: :dashboard} %>
</div>

  <div class="flex flex-col gap-2">

    <% current_user.owned_servers.order(created_at: :desc).each do |server| %>
<%= link_to server,  data: {turbo_frame: :dashboard}  do %>
      <div class="p-2 w-full bg-gray-600">
        <span class="text-xl text-gray-100 my-8"><%= server.name %></span> 
      </div>
    <% end %>
     <% end %>
 
  </div>
</div>



```
















53:27
and obviously if we go create another server it would show up it should show up on top because we're sorting it so

## turbo_frame 




`app\views\dashboard\show.html.erb`

fso now that we have this little simple sidebar set up we have the option to create a server just
53:58
had an idea of one way that we could already clean up the UI of server form and everything and that's by using a
54:05
feature in `hotwire` called a turbo frame so if we put a turbo frame on our page
54:12
what we can do is when we click create server instead of refreshing the whole page going to a new route we can just
54:18
render this form right inside of this main dashboard so I'll show you guys how
54:23
we could do that so I'm going to go over to the dashboard show page and right next to the sidebar I'm going to add
54:30
turbo frame and add turbo frame tag and I'm going to call this
54:36
dashboard I'm also going to add a flex class on this top level div just so that
54:41
it positions the Side Bar on the left and the dashboard turbo frame on the right and if we reload we shouldn't see
54:47
any difference



```



<div class="w-full min-h-screen bg-indigo-900  flex">
<%= render "sidebar" %>

<div class="w-full flex flex-col">
<%= turbo_frame_tag :dashboard, target: "_top" %>
</div>


```



 and now to get this button to actually trigger the request inside the
54:54
turbo frame we have to go over to the side bar let's go to this link and I'm
54:59
going to add a data key and I'm going to set the turbo frame to
55:05
dashboard 


`app\views\dashboard\_sidebar.html.erb`
```
<div class="w-80 min-h-screen bg-indigo-700 ">

<div class="flex justify-end w-full ">
<%= link_to "Create server",
 new_server_path,
  class: "text-white bg-red-700 hover:bg-green-800 focus:outline-none focus:ring-4 focus:ring-green-300 font-medium rounded-full text-sm px-5 py-2.5 text-center me-2 mb-2 dark:bg-green-600 dark:hover:bg-green-700 dark:focus:ring-green-800 my-6",
    data: {turbo_frame: :dashboard} %>
</div>

  <div class="flex flex-col gap-2">

    <% current_user.owned_servers.order(created_at: :desc).each do |server| %>
<%= link_to server,  data: {turbo_frame: :dashboard}  do %>
      <div class="p-2 w-full bg-gray-600">
        <span class="text-xl text-gray-100 my-8"><%= server.name %></span> 
      </div>
    <% end %>
     <% end %>
 
  </div>
</div>



```




so now when we make the request it is going to uh send the request and now you'll
55:12
notice that when we click the create server button it doesn't redirect the whole page but we do get this content
55:17
missing error and that's because on that new server form we don't have a a
55:23
matching turbo frame of dashboard so we need need to add that what I'll do is I'll go to the view servers new and I'm
55:31
going to wrap this whole div inside of a turbo frame let's do turbo frame
55:37
tag dashboard and then I'm going to think we have to add a block actually
55:43
so I have to add do and I can end it out here and now we've wrapped that form
55:50
inside of a turbo frame so when we click create new server it actually renders it
55:55
right here ins inside of dashboard 


`app\controllers\servers_controller.rb`



```<% content_for :title, "New server" %>
<%= turbo_frame_tag :dashboard do  %>
  <div class="w-full flex justify-center bg-lime-500">
<div class="max-w-2xl w-full ">
  <h1 class="font-bold text-4xl">New server</h1>

  <%= render "form", server: @server %>

  <%= link_to "Back to servers", root_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
</div>
</div>
<%  end%>

```








so that's pretty awesome although The Styling does get messed up so I think
56:02
I'm going to change the styling on this div to just use like a fixed width so we
56:08
do Max width 2XL width full and let's see how that looks all right it's a little bit better we could
56:15
probably add MX Auto add some margin okay that didn't
56:21
work we could probably I mean we could definitely add a div that takes up the full width I
56:30
think and we can do Flex justify Center to push this form div into the center
56:37
just so we can get that more centered although that didn't work because I think with full it's probably not taking
56:43
the full width so maybe what we want to do is right here next to the sidebar add ative
56:51
and just make sure that this is actually taking up the full width I'm going to add Flex Flex call
57:00
class boom already there we go we get the form right in the center that's
57:05
pretty cool then what we could probably do is change this back button to cancel
57:11
and instead of going back to servers page because as you can see that causes an error because it's just going back to
57:16
`the servers index we actually want this back button to go back to the dashboard page so it'll just reset the serbo frame
57:22
to an empty frame` so to do that I'll go to the new page and then down here at this back to servers going change this
57:29
to cancel and I'm going to set this to just I'll do the root path that should
57:35
work now when we press cancel it just actually cancels out the server but if we want to create the
57:43
server boom we can create it

```
 <%= link_to "Back to servers", root_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>


```




 although again `it doesn't go to the right place`
57:49
`we actually get content missing error` because it's trying to redirect to the server's index and that's because in the
57:56
controllers how we're handling the create action so I'm going to go over to the app controllers servers controller
58:03
and inside of this def create we have like all this code right here handling all these different
58:09
situations which I don't really think is that important because we're not trying to support a Json
58:16
API probably just remove all of this stuff and we'll say if it does save just
58:21
redirect to the root path simple as that and when we we reload we do see that we
58:27
got the server but let me try this again do server two create server and what
58:32
happens is oh now we get this eror unknown format that's because we have this in a respond to block so it's it is
58:39
expecting you to return some format so I'm actually just going to remove that
58:45
and then for the else let's just leave render new this and I'll get rid of the format
58:53
HTML and format Json and it should work a lot better now 



```

  # POST /servers or /servers.json
  def create
    @server = current_user.owned_servers.new(server_params)

      if @server.save
redirect_to root_path
      else
  render :new, status: :unprocessable_entity

      end
  
  end



```









so if I go back to home
59:00
create another server press create  boom now it goes back to the dashboard and everything kind of works out right the
59:07
only thing is on the left side I don't see the new server and that's because since we were navigating inside of a
59:13
turbo frame the rest of the content on the page did not get updated when we navigated and that is a feature but at
59:20
the same time we don't get to see our new server on the left so one way that we can get around that is is by going
59:27
back to the dashboard and what we can do is we can set `Target top`on the turbo
59:33
frame


```



<%= turbo_frame_tag :dashboard, target: "_top" %>

```




 which means all the requests inside of the turbo frame will automatically Target the top level of
59:39
our app which means it would when you submit a request and it redirects it's going to redirect the whole page so it
59:45
kind of gets rid of like the reason why you might use a turbo frame but at the same time this
59:52
will work really well

















 because then we can you know click create server have our form pop up but then if we do need
59:58
to create a server do that create server 4 boom now we get it updated on the left so I think
1:00:04
that experience is really
1:00:13
good all right so now that we got that refactoring done
1:00:20
for the create server button that now the UI pops up the form in center of the
1:00:27
page kind of like how we expected uh there's a few tweaks we can make of course because like the text
1:00:33
doesn't really match the background but that's just really small things I think I will do that real quick before we move
1:00:40
on to the next items so let's go back to the server's new form and I'm just going
1:00:46
to make it so that this title is a little bit lighter see all right that's already
1:00:52
better and then I kind of want to push it down too because I don't like how it's just way up at the top so what we can do is we can add some padding top to
1:01:00
this div now it's going to push it down a little bit we could also add a whole
1:01:05
background around these items if we wanted to so now when you click the
1:01:11
button oh the background actually takes up a little bit more space than I was expecting so I
1:01:16
think I want to put it on this bottom level oops let's put our background
1:01:24
color here and yeah now we kind of have like this little mode out kind of vibe but what we
1:01:32
could do is add some padding of course and some rounded just to kind of clean
1:01:38
that up and now when you click create server I think that's a pretty comfortable
1:01:43
UI the last thing that we could kind of add is for this label we can make that text lighter so I'll go over to the form
1:01:50
and on the label class and make this lighter
1:01:57
and boom already we've cleaned up that UI Bunch okay that looks amazing so let's move on to the next
1:02:03
thing which is actually opening up the the server that you created so right now
1:02:09
there's no way to really open up the server well actually there is if we go into the URL and go to like a specific
1:02:17
server you'll see that we can show the server this is just a basic show page that was added through the scaffold but
1:02:26
we really want to have happen is when you click on a server on the left we want to populate this turbo frame with
1:02:33
the server and you know all the content that would be inside of that server so let's see how we could do that
1:02:40
uh let's go over to the dashboard folder in the sidebar partial and let's just take a look at
1:02:45
what's happening right here so we are looping over the users owned servers and
1:02:52
we're just showing like this simple div but if we wanted to let's say link this
1:02:58
to the show page of the server we could easily do that by wrapping this in a
1:03:04
link too and then just passing in server as the object so now when you click on it it
1:03:10
would actually bring you to the show page of the server I'm going go ahead and reload and
1:03:15
now you even notice we have the cursor because uh these are links so if we click on it it actually brings us to the
1:03:22
server 
`app\views\dashboard\_sidebar.html.erb`
```
<%= link_to server do %>

```

`but what we probably want to do is just like how we added the turbo frame for the create button`
1:03:28
we'll probably do the same thing for the server so when you click server it doesn't actually rerender the whole page it just puts it over here in this turbo
1:03:35
frame so to do that we can just take the same data attribute from our create
1:03:41
server link and add this to our link to I'm going to add a comma here and
1:03:47
then we'll do this data turbo frame dashboard


```
<%= link_to server,  data: {turbo_frame: :dashboard}  do %>

```




 and now back on actually over
1:03:53
on the servers show page we need to add the matching turbo frame so that when you make the request it knows to replace
1:04:01
the content with the matching turbo frame content so we're just going to wrap all of this code inside of a new
1:04:07
turbo frame with the same name as the one from the dashboard which is just
1:04:12
dashboard so me wrap all this code reload

`app\views\servers\show.html.erb`
```

<% content_for :title, "Showing server" %>

<%= turbo_frame_tag :dashboard do %>



<div class="flex">
<%= render "sidebar" %>
<div class="md:w-2/3 w-full">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>

  <h1 class="font-bold  p-4 text-2xl"> 
  <%= @server.name %>
   </h1>


</div>

</div>
  <% end %>



```




 and now when we click boom
1:04:19
it actually pops up the server when you click on the server so that's already really cool although obviously this show
1:04:27
page this isn't really the type of stuff that we want to have when you load up a server so if you guys are familiar with
1:04:33
Discord I think when you click into a server it almost changes the
1:04:38
sidebar am I right or maybe there's like an additional sidebar that pops up like a server sidebar so we're going to have
1:04:44
to figure that out but what we can do is totally just go to that server show page
1:04:50
and honestly I think we could just remove all the content so it's just empty cuz we're going to read do a lot
1:04:56
of this so now when you click it is rendering the server but there's just no content yet so let's add some content
1:05:03
for what we're going to show on that server page so let's just start with the width full height
1:05:10
screen I just want to verify that this is showing up so I'm going to do a little basic kind of thing and then
1:05:17
`turbo_frame_tag :dashboard` para  server show @server.name

```
<% content_for :title, "Showing server" %>

<%= turbo_frame_tag :dashboard do %>



<div class="flex">
<%= render "sidebar" %>
<div class="md:w-2/3 w-full">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>

  <h1 class="font-bold  p-4 text-2xl"> 
  <%= @server.name %>
   </h1>


</div>

</div>
  <% end %>


```

 
we'll add do H1 for the title and we can put the name of the server here
1:05:27
so I'm just going to render using embedded Ruby we're going to say the server. name so now we can
1:05:35
click and boom as you can see it is loading up the different servers when I click on
1:05:41
it so yeah one thing I might do is we can Center that text real quick doing
1:05:47
text Center and boom now we could totally tell that we're on the right server room
1:05:56
U we can even add some padding we want all right 

## Channels



so let's get to the next thing which is in Discord inside of your
1:06:04
servers you're going to have channels so you're going to be able to create channels for the servers and then those
1:06:11
channels are basically just chat rooms that you can have and then there's even
1:06:16
voice channels which we might get to later that's kind of a more advanced thing but I think starting it off with just text channels would be a great
1:06:22
thing to do for this video and then you're basically most of the way there so I can't remember if they do like a
1:06:28
secondary sidebar if they just replace the left sidebar with the channels maybe they do
1:06:34
like a drop- down kind of thing uh so we could do that too maybe when you click on a server It'll like slide out all the
1:06:42
different channels um yeah but let's let's get
1:06:48
into that so right now we don't have any channels for the servers right so that's
1:06:53
the first thing that we're going to kind of have to add and I think what I'll do is I will do another scaffold for channels so let's
1:07:01
go ahead and go back into the terminal we're going to run this new scaffold
1:07:08
Command right now that we're in the terminal let's type in real she
1:07:14
scaffold and we'll put the name of our model that we want to generate so I think we could do Channel but you have
1:07:21
to be careful because there are some words that are reserved in rails and and I think Channel might be reserved
1:07:28
because because of um like action cable channels I'm not sure we can even look
1:07:34
it up like reserved words in ruon rails
1:07:43
scaffolding I wonder if there's just like a list of all the reserved words oh look there is one right here
1:07:52
although this it was a Heroku app and if you remember Heroku got rid of the free
1:07:57
plan so I'm sure site is no longer up it's too
1:08:03
bad let's see oh look these are all the reserved
1:08:09
things so I mean yeah I don't see
1:08:16
Channel this is crazy there's I don't know if this is actually that accurate anyways what we're going to
1:08:23
do all right let me just rerun this command cuz that was
1:08:31
annoying all right so now we're going to generate the scaffold for our channel so I'm going to type in realg scaffold and
1:08:37
what I want to do is I want to namespace the channel inside of server so instead of just Channel it'll be server colon
1:08:44
colon channel so to do that we can just do server SL channel in the scaffold
1:08:50
command and now it's going to create a namespaced channel model and then we we
1:08:55
will probably have is a name and then it is going to belong to a
1:09:01
server so we can add server belongs to and really I think that's all we
1:09:07
really need to do right now 


```

rails g scaffold server/channel name server:belongs:to

```


so we can press enter to generate this scaffold
1:09:12
now one thing it's going to ask is if you want to overwrite your existing server model and we don't want to do that so you want to type n for no so
1:09:20
it's not going to mess with your existing server model but it's going to generate everything else


```

no

```





1:09:26
all right and then let's just migrate the database with reals DB migrate and
1:09:31
boom we now have server channels in our app 



```

rails db:migrate

```






so I'm going to restart the server
1:09:37
and I'm actually going to go into the code real quick and just take a look at our new model so if we go to app models
1:09:43
we now have a server folder and inside of it we have a channel so as you can see it's class server colon colon
1:09:50
channel so we kind of name spaced it here and I think that's a good way of doing it so so let's go over to server
1:09:56
so usually when you do a scaffold uh the model that you generate has the association like it knows that it
1:10:02
belongs to a server but the model that is the parent like the server model doesn't know about the children yet so
1:10:09
we actually want to add it has many and let's just say it has many
`app\models\server.rb`
```


class Server < ApplicationRecord
  belongs_to :owner, class_name: "User"
"server_id"
end
```




1:10:14
channels but because the class name is not just channel it's actually server Channel we have to specify our class
1:10:21
name just like we did uh up here so I can say class name to server col col
1:10:29
Channel and we might have to set foring
1:10:34
key uh just to server ID
1:10:40
possibly although I think this should be fine all right cool so now that we got that set up let's go back into our app




```
class Server < ApplicationRecord
  belongs_to :owner, class_name: "User"
  has_many :channel, class_name: "Server::Channel", foreign_key: "server_id"
end

```



1:10:47
and what we'll probably do I guess I guess kind of what I'm thinking is just adding another sidebar cuz we need some
1:10:54
option to 

### create channel



 so it would be very similar to the one that we already
1:11:00
created so let me see how I could add that if I go over to let's go to the
1:11:06
server show page so I'm going go to the app views servers in the show page and
1:11:13
then
`app\views\servers\_sidebar.html.erb`


 what we'll do I'm going to add another div around
1:11:19
our content I'm going to make this Flex so that it positions the items
1:11:25
left to right and we can still have our element for the chat and everything and
1:11:31
then what I'll probably do is I'll render a new partial I'll just call it sidebar again
1:11:37
although that might get confusing because we have a dashboard sidebar and we have a server sidebar
1:11:45
so um but yeah I don't I don't think it's that bad so we can just render sidebar like this and then let's create
1:11:50
that partial so inside the servers folder I'm going to create a new file we're going to call Itor sidebar.
1:11:57
html.erb now inside of the sidebar I'm honestly just going to go
1:12:02
back to the dashboard sidebar and I'll just copy this code it's actually way different
1:12:10
because we're not going to be rendering the own servers uh I just didn't really feel
1:12:16
like doing all this work 


```

<div class="w-80 min-h-screen bg-indigo-700 ">

<div class="flex justify-end w-full ">
<%= link_to "Create channel", new_server_channel_path(@server),  data: {turbo_frame: :dashboard} , class: "text-white bg-red-700 hover:bg-green-800 focus:outline-none focus:ring-4 focus:ring-green-300 font-medium rounded-full text-sm px-5 py-2.5 text-center me-2 mb-2 dark:bg-green-600 dark:hover:bg-green-700 dark:focus:ring-green-800 my-6" %>

</div>

  <div class="flex flex-col gap-2">

  </div>
</div>


```

so now for the link to create server I'm going to
1:12:22
change that to 



### create channel and then for the path 




it's going to
1:12:28
be it's going to be namespace
`config\routes.rb`
```
 resources :servers do
    scope module: :servers do
      resources :channels

        end
      end

```

 that's one thing to realize so it's going to be new server undor Channel path and `then we
1:12:35
have to pass in the server so we have that server instance variable right
1:12:42
here and as far as the turbo frame we're actually already inside of the turbo
1:12:49
Turbo frame on that show page so we don't even need to specify it here it should already node to navigate that so
1:12:57
now when we click okay that looks pretty cool` so we get that secondary sidebar that pops out and one thing we might
1:13:04
want to do is make it a slightly different color just so we know that it's a different sidebar so I'm going to
1:13:09
make it slightly lighter boom now you can see we have the server sidebar here the channel sidebar
1:13:17
here if we click create channel boom it brings us to that new channel
1:13:23
page um interesting one thing is that the we did
1:13:29
get a namespace route but it doesn't really seem like it's set up the right
1:13:34
way oh wait oh wait yeah that is weird so let's go over to
1:13:40
the config routes.rb and I just want to verify that everything looks right okay
1:13:46
so we have a namespace server and resources channel so that's not right actually what I want to do instead is I
1:13:52
want to Nest the routing so instead of doing this namespace let's just delete that and I'm actually going to add a
1:13:58
block to our resources servers just like this and I'll drop in resources channels so now we have a
1:14:05
namespace or now we have a nested route but I actually also do want the namespace because if you just set it up
1:14:12
like this it's going to expect a plain channels controller and it doesn't
1:14:17
expect the namespace servers channels so we have to add is a scope so we say
1:14:23
scope module servers do wrap this and now it should have the
1:14:30
nent routing plus the scoped module namespace so I'm just going to go ahead
1:14:37
and go back to our server show page click create and now we actually get a
1:14:44
### new error uninitialized constant servers
`app\controllers\servers\channels_controller.rb`


```
class Servers::ChannelsController < ApplicationController

```
  so let me go and check out our
1:14:51
controller code let's see what the scaffold generated so if we go to app controllers oh we have a server I
1:14:58
see it was supposed to be plural but it's singular I mean I don't know if it was
1:15:05
supposed to be plural but I'm going to make it plural actually so I'm going to rename this to servers and then inside
1:15:10
of our channels controller I'm going to add an S to make this plural so it's servers colon colon channels controller
1:15:18
I guess I forgot the S inside of the scaffold which that could have caused some problems so now if we try to create it
1:15:24
again again all right now we're missing the template because I think on the views it also has the wrong name so I'm
1:15:31
going to go over to app views and oh look yeah 

`app\views\servers\_server.html.erb`

look at that so
1:15:36
we have two folders We have a server singular folder and we have a servers folder but I actually just wanted only
1:15:44
the servers so let's see if we can drag this channels folder into our servers
1:15:49
folder which looks like we can and then I'll just delete the singular server folder
1:15:56
boom and that should fix all those issues yep just like that the URL is correct because it's namespaced so it's
1:16:02

### ordanice frame to add channels 

going to be the server this is the ID which is going to allow us to look up that server and then we're going to be
1:16:08
able to create the channel for the server this is really cool
`app\views\dashboard\show.html.erb`

<%= turbo_frame_tag :dashboard %>

 it does look
1:16:13
like when we click the link for whatever reason it's not triggering it in the
1:16:18
turbo frame I think it might be because we added that Target top if you guys remember we added Target top to the T to
1:16:25
the turbo frame dashboard show page so if I go to dashboard show page yeah we
1:16:31
have Target top which means when you click a link inside of it it's not going to navigate the turbo frame anymore it's
1:16:36



`app\views\servers\_form.html.erb`


actually going to navigate the top of the page so we actually want to get rid of this and instead we want to add Target
1:16:45
top to like the reason that we even had that there was because when we were messing
1:16:50
with the servers form uh it had some like unexpected things where it just it would like
1:16:56
redirect but it wouldn't show the new server on the sidebar so I actually wanted to do a full page reload so what
1:17:02
we can do is on the form with let's just add that I think we just add Target top
1:17:08
and that should have the right results let's try it out though uh oh we get an
1:17:14
error uh so we actually need to put that inside of the parenthesis try this again so when I
1:17:22
click new server I'm going to try to create server and oh look so it did it redirected but I mean it navigated the
1:17:30
turbo frame but it didn't pop up the new server here so actually that wasn't right adding Target top but I think we
1:17:36
can add data turbo frame top

```

<%= form_with(model: server, class: "contents", data: { turbo_frame: "_top"}) do |form| %>
  <% if server.errors.any? %>
    <div id="error_explanation" class="bg-red-50 text-red-500 px-3 py-2 font-medium rounded-md mt-3">
      <h2><%= pluralize(server.errors.count, "error") %> prohibited this server from being saved:</h2>

      <ul class="list-disc ml-6">
        <% server.errors.each do |error| %>
          <li><%= error.full_message %></li>
        <% end %>
      </ul>
    </div>
  <% end %>

  <div class="my-5">
    <%= form.label :name %>
    <%= form.text_field :name, class: ["block shadow-sm rounded-md border px-3 py-2 mt-2 w-full", {"border-gray-400 focus:outline-blue-600": server.errors[:name].none?, "border-red-400 focus:outline-red-600": server.errors[:name].any?}] %>
  </div>

  <div class="inline">
    <%= form.submit class: "w-full sm:w-auto rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white inline-block font-medium cursor-pointer" %>
  </div>
<% end %>


```


 and it has that same kind of
1:17:44
result we do it like this so it's going to navigate the full page so if I do
1:17:50
server six create new server boom just like that we got the server on the side
1:17:55
so I think that looks pretty good although one thing as you can see
1:18:01
we actually navigated to that was interesting because we
1:18:07
navigated back to the main page but we might actually want to navigate to the server but we can always handle that
1:18:13
later I don't think that's a big deal right now



### turbo frame to channels

`app\views\servers\new.html.erb`
 let's just make sure that this create channel is working so if I click
1:18:19
create channel boom now we do get the turbo frame is navigating but we don't
1:18:24
have the matching turbo frame you guys remember we always have to make the matching turbo frame if you want the
1:18:30
content to get replaced so what I'll do is up yeah for creating
1:18:37
Channel I'm going to go over to servers channels new and I'll just wrap this in
1:18:43
a turbo frame do turbo frame tag
1:18:48
dashboard just the same matching turbo frame I'm going to close this out so now
1:18:55
we can click here create the new channel 

```
<% content_for :title, "New channel" %>
 <%= turbo_frame_tag :dashboard do  %>
<div class="md:w-2/3 w-full">
  <h1 class="font-bold text-4xl">New channel</h1>

  <%= render "form", server_channel: @server_channel %>

  <%= link_to "Cancel", rotante, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
</div>
 <% end  %>

```



### back button



and then we could also fix that back button so that it's it's not just
1:19:03
going back to channels we could say like cancel and then we'll just go back to the server
1:19:10
page so we can just pass in server now if we want to cancel
1:19:17
out technically it should work but for whatever reason it's not me click cancel oh I I don't think
1:19:25
it's going to the right
1:19:31
place oh maybe `we don't have server defined in the controller let me go over
1:19:36
to app controllers and then servers channels and let's see if we even have server
1:19:42
toin yeah we don't have any code setting the server` so that's something we have to do right away so I'm going to add a
1:19:47
before action to the very top and I'll say set server because since we have that server ID getting passed in
1:19:55
we're going to be able to set that but we have to define the method for this I'm going to add a new method in the private section called set
1:20:01
server and we're going to Define This Server instance variable by finding the
1:20:07
server with the Pam's server ID just like that and that should fix that issue so
1:20:14
we create channel we press cancel and it brings us right back to the server page that's very
1:20:20
cool and then if we wanted to style this like we did the other p page like the create server page that it
1:20:27
looks pretty nice right here in the center uh I do want to do that so I might just go over to the
1:20:34
fuse servers new page and then try to just
1:20:39
copy some of this code so I'm going to copy these two divs and go over to now
1:20:44
the Channel's new page and I'll just replace this top level
1:20:50
div something like this make sure that I have the right amount of closing Dives
1:20:56
let's see how that helps so if I go create channel already it's looking pretty great now one thing is that it's
1:21:04
asking for the server ID in the form which that's something that we don't want to allow we had to remove that from
1:21:10
the other form it's just something that happens when you do scaffolds you can sometimes like add stuff like this in
1:21:16
the form uh so let's go to the channels form and I'm just going to remove server ID
1:21:22
right here we can also add the light text to the label while we're
1:21:28
here and back on the new page for the title for new channel and make this
1:21:34
light just like we did before and you know what I'm going to do also
1:21:39
I'm going to go to controllers and I'm going to remove the uh ability or the
1:21:45
permission the per I'm going to remove server ID from the permitted prams so if
1:21:50
we look down here at channels we have the server Channel prams where we're allowing Only The Trusted parameters now
1:21:57
this is how this is like the reason why your reals app is secure and so that hackers and people they can't just
1:22:03
update all the stuff on the model they can only update the stuff that you do permit so you want to make sure that you
1:22:09
don't have something like server ID because then they could totally hack it and like create a channel with a
1:22:14
different server ID yeah we don't want to allow that so we going to remove server ID from permitted prams and I
1:22:20
think I forgot to do that on the servers controller too so if I go down to servers controller we're allowing the user to pass in the
1:22:26
owner ID which that is a really big security vulnerability so I want to remove that so that instead of them
1:22:33
passing it in it's only going to use the current user and there's no ability to kind of hack it so that's already like
1:22:40
100% more secure if we go back let's see if we can
1:22:45
create a new channel let me just call this like chill chill Lounge just a chat channel
1:22:53
to chill out in I'm going to click create uh oh and we do get an error so it says that the
1:23:00
server must exist so I think what's happening is inside of our channels
1:23:05
controller we're not creating the server we're not creating the Channel with the
1:23:10
server we're actually just creating it by itself so I'll change this to do use
1:23:16
the instance variable that we set so server and say server. channels. new so
1:23:22
now we're going to create channel off the server that we already have and then down here when we're
1:23:28
saving I already know that this is not going to be really correct so what we'll do is I'll just
1:23:34
remove this respond to like I did before on the other page and I'm going to remove the Json
1:23:42
format and I'm just going to slim this down basically just like
1:23:49
this and instead of redirecting the server Channel let's just redirect the server right now CU we know that that's
1:23:55
already set up all right so let's go to the our server six I'm going to create new
1:24:02
channel chill Lounge press create boom I think it did work although we're not
1:24:08
rendering the channels like we are for the server so let me go ahead and add
1:24:14
that let's head over to the app views servers actually where is it uh server
1:24:22
sidebar and inside of here we just need to render all of the channels I'm going
1:24:29
to do some embedded Ruby and we'll just say server. channels. each do
1:24:37
Channel we'll end this out and for now I'm just going to keep it simple go back to the dashboard
1:24:43
sidebar copy this same code drop it in but instead of linking to server we want
1:24:50
to link to actually I'm going to pass in array because we have a nested routee
1:24:57
this is one easy way that you can create the route by just passing it in as an array so first you put the first item
1:25:03
which is server and then you put the second item which is Channel and it'll set up that whole route like you know
1:25:09
server uncore Channel path it's already going to know to look for that so if we
1:25:14
reload uh oh interesting we do get we get an error
1:25:20
because there's like two it says undefined method server underscore server Channel
1:25:27
bth I have no idea why it's saying
1:25:42
that maybe it's just something to do with my nesting I don't
1:25:50
know now it says oh wait hold up hold up we actually had a typo here we're
1:25:56
passing in server name I actually want to pass a channel name don't really think that was a
1:26:01
problem for some reason the the nesting something is messed up I'm not
1:26:06
sure so instead we can just put the path manually which would
1:26:11
be server Channel path then we'll pass in at server and we'll pass the
1:26:20
channel and let's check this out all right so it looks like is showing up now
1:26:26
the background color I guess we need to change that background color so it stands out because it's the same as our
1:26:31
sidebar so I'm going to make it slightly lighter and boom now when we click on
1:26:36
the server we can view the channels and we click on a channel it should actually
1:26:41
bring us to that channel page which would just be the chat room
1:26:47
but right now we are getting an error because I don't know it's like it looks
1:26:53
like it's something with the nesting it's so weird maybe just the way that I wrote
1:27:00
the code I think I messed it up because we did the singular namespace the server
1:27:05
Channel instead of servers channels um I don't even know but we're probably going to get rid
1:27:13
of all the stuff on the show page anyways so let's go to channels show page and this is what it looks like
1:27:19
right now so actually I'm just going to delete that all and I'm going to put a frame tag for
1:27:29
dashboard like this there we go and I'll probably go
1:27:34
over to the servers show page and I'm just going to copy this simple code that
1:27:40
we had for that server show page I'll do the same thing for channel so it's just going to print out the name and of
1:27:46
course I'm going to change the server variable new channel although I think it's server uncore
1:27:52
Channel just how this G set it up and it looks like there was an error oh I forgot to add a do to make this a
1:27:59
block so if you reload boom now we have our chill lounge and if I just go back
1:28:05
to home and click on our chill Lounge boom it's showing up this looks great although we actually probably want to
1:28:12
show that sidebar still looks like it's just closing it out we probably do want to show that
1:28:18
still so I'll actually go back to the server show page and I'll copy all this
1:28:23
code code including the sidebar then drop this into channels show page now
1:28:31
one thing I know already is that we're going to get an error because it's not going to know where the sidebar partial
1:28:36
is if we reload I'll show you that so we get the error it says missing partial
1:28:42
sidebar because that sidebar is actually inside the servers folder and not the channels not the servers channels so
1:28:50
we're going to manually set the path by just saying servers sidebar that should fix that error so
1:28:57
boom now we get the sidebar on the side so if we navigate here again click chill
1:29:05
Lounge huh for some reason it saying server six
1:29:10
it should have actually went into the
1:29:16
lounge uh oh look guys look I've when I recopied the code it's still showing the
1:29:21
server name instead of the channel I want to say channel. name actually not channel name
1:29:29
server channel name so if we click boom now we're inside the channel this is
1:29:36
awesome so yeah now we have all of these know sidebars we're able to click
1:29:42
through our different servers click into a channel the last thing to really do or not the last thing there's there's
1:29:48
actually a bunch of things to do but the next thing we might do is just add in a chat so that we we can chat but we also
1:29:56
could add in the ability to invite other users like add members to your to your server and then the members could chat
1:30:03
inside the channels so I don't know do we do members or chats first I think we'll do
1:30:10
chats first just because you know we can already test it out by ourself and then when we want to invite other users we
1:30:16
can add in that member option
1:30:25
all right so the next thing that I want to do is just add in the chat functionality because then at least we
1:30:30
can test it out chatting with ourself and then we can go to adding in other users to the chat so to do that what we
1:30:38
are going to need I think just one other model which would be the messages it
1:30:45
might be like Channel messages uh so take a look at how we could do that
1:30:52
so if we go to that Channel show page let's see what we're rendering so right now we just have like this whole thing
1:30:59
and really this part is the main section of our chat so where we're just doing like this width full High screen so I'm
1:31:07
going to add Flex Flex call and we can leave like this top XT and we might even
1:31:12
end up putting buttons up here later and let's just go ahead and add another div underneath it which will be for our chat
1:31:21
section just do like right full on this and what we're probably going to
1:31:27
have is like we'll render all of the messages and then at the bottom we'll put the form so we kind of don't even
1:31:34
need to do another scaffold because you'll notice eventually that the scaffolds generate a lot of stuff that we don't even use like I basically end
1:31:41
up just deleting a lot of the stuff so that's one reason not to use scaffolds but they also can be pretty helpful as a
1:31:48
beginner if you don't want to like manually add all these files and it also helps you just learn how the rails
1:31:56
framework usually like works and how people like to build their stuff because it is good to build it in this crud
1:32:02
setup so you don't have like all these additional files that aren't you know
1:32:07
consistent with the edit new show like that kind of vibe although really you can build your apps however you want it
1:32:14
if we're being real so what we'll probably have is something like you know server channel.
1:32:21
messages and we'll Loop through those although we don't have that model yet so let's just go ahead and generate a new
1:32:28
model so I'll go over to the terminal I'm going to clear this out and then I'm going to generate a model so
1:32:34
instead of scaffolding I don't think we really need to do that right now I'm going to generate a new model so do rosg
1:32:40
model and we can do Channel I don't know if we need uh singular or plural I think
1:32:46
I'll just do singular so Channel slash uh messages and it should already
1:32:52
know to do singular cuz usually in reals you don't have plural models but you
1:32:58
might have a plural name space so now on this
1:33:03
message I guess let's just do it singular just to avoid any confusion so we have a channel SL message now as far
1:33:11
as the attributes for a message you guys can probably think about what you'd want for your attributes but the most
1:33:17
simplest thing is just like the body of the text we can say body and then colon text so that could be you know a large
1:33:25
amount of text or a small amount of text and then we're also going to have it belong to a Channel of course I think we
1:33:32
have to do server underscore Channel belongs to because that's the database table that we created with server
1:33:39
underscore channel so I want to make sure that that's set up correctly and then we'll also do the
1:33:45
user belongs to because we're going to have a user that sent the message and I
1:33:51
think that's really all we need for now you can press enter and if you want to take a look at the migration just make
1:33:57
sure that everything looks right we can run a cat on that file and we see that we have the text
1:34:05
body belongs to server Channel and it belongs to user so that looks good so
1:34:10
now I'll migrate the database with reals TP migrate and we now have our new channel messages
1:34:16
model so now I'm going to restart the server Bev and go back to my app
1:34:25
and take a look at this channel right here so now we're going to have to add in the form that's probably the next
1:34:31
thing that we'll do so that we can create the new messages so what I'll do is I'll go into
1:34:38
our servers channels show page and inside of this div right here I'm just
1:34:44
going to get started on the form we do form width and for the URL we
1:34:50
don't have a URL yet because I didn't do the scaffold so actually we're going to need a controller and a URL for this creating
1:34:59
of messages so let's go ahead and head over to the config routes. RB real quick and
1:35:06
I'm going to I guess we could scope it again
1:35:11
inside of here or I don't know if we really want that full URL but I guess it doesn't hurt so
1:35:18
what we could do let's just do another scoping it's going to be a long URL but
1:35:23
that doesn't really matter to me we can do resources du on the channels and I'm
1:35:29
going to do another scope module channels do and finally We'll add
1:35:35
the resources messages and I'm going to do only create because we really don't need
1:35:41
any other routes except for the create for creating new messages so now we have the route set up
1:35:47
we can go back to the show page and actually put in the route and just make sure that it works so I think what we need is server _
1:35:55
channelcore messages path and we have to of course pass in the server and the server
1:36:04
Channel and then I'm just going to do a block and I'm going to reload and just
1:36:11
make sure that everything works so if we reload go back to our Lounge I don't see any issues so I think everything does
1:36:17
work why don't we just quickly before we go and add the controller let's just add some simple content here for the
1:36:25
form so all we really have is like the body text we can do F do text area for
1:36:32
body and then we can do a simple submit
1:36:38
button reload and take a look at this so now we do have our form showing up
1:36:44
although we probably want to put it down at the bottom so that's one thing we can quickly do and also of course make it
1:36:50
look less ugly I think what I'll do is for this form we can give this a fixed
1:36:56
height let's just say we only want it to be like height 40 take up the full width
1:37:01
then we can have another div up here which could
1:37:07
probably I don't know if we can just say like height
1:37:13
full CU that might not actually take up all that space oh wait it totally does
1:37:18
no it totally does so we can say height full it does take up the space and then we leave some room at the bottom so
1:37:24
that's perfect and the only reason I did the pink was just to test that out to make sure that it is taking up the
1:37:30
space that looks pretty good now what I'll probably do is inside of this
1:37:37
Channel show page we can add some styling to this form to make this look a little bit
1:37:42
better so I'm going to go down to this div right here and I'm going to
1:37:49
add div right inside of here we do Flex and then I'm also going to actually add
1:37:55
the relative class because I want to instead of using a submit button I'm going to add like an icon so we don't
1:38:02
just have this text that says save we can actually do a custom icon I'll show you guys how to do that
1:38:08
in a second let's close out this div and make sure that everything's looking good so
1:38:14
we just have this text field right here very small I'm going to try to make it take up the full width real quick so
1:38:21
let's go on the text area I'm going to add a class put with
1:38:26
full and boom just like that we have our text area taking up the full width that
1:38:31
already looks pretty good what we can do is probably add some padding to this element right here and I'm going to add
1:38:39
rounded to our text area also I don't really like the white background I want to make that darker let's do BG gray
1:38:46
700 and we can do light text and um oh we already have rounded
1:38:52
so let's take a look at how that looks boom yeah the Rd is looking really good although one thing I'm noticing is
1:38:59
that it kind of like is out of the scroll width so I realized before I said
1:39:05
like that I was going to use M height screen for our main page but we probably only want it to take
1:39:11
up the you know the original height of the page so there's a
1:39:18
few things that we could change right there if I go back to the dashboard show which that's where all of this content
1:39:24
is even getting rendered you see that on this line I'm setting the Min height to screen instead
1:39:30
I'm going to change this to just use height screen and then I'm going to
1:39:36
reload and it's still taking up kind of more space than we're expecting and
1:39:41
that's because the Navar the nav bar at the top is not actually working like a regular nav bar getting rendered at the
1:39:49
top of the page and it's taking up space so I'm going to go over to the Views later out na bar and I'm going to add
1:39:56
fixed class and then top zero so now it should get out of the way of the rest of
1:40:01
our stuff and yeah that looks pretty good although now some of our content is
1:40:07
getting you know it's not showing up here because this Navar you know it's height 16 and it's
1:40:14
kind of overlaying with our stuff now so to fix that we kind of just have to add the padding if I go over to the
1:40:21
show page uh let's just add padding adding top 16 so that we can get all of our stuff to fit underneath the na bar
1:40:30
but it still should only take up the height of the screen although it looks like the sidebar for whatever reason is
1:40:36
kind of overflowing but we can fix that by adding overflow hidden to this element
1:40:42
and now it should totally just yeah there's not even the option to scroll down so I think that
1:40:48
works and if we go in here click over to our chill Lounge oh one thing I noticed is
1:40:53
our text area is kind of getting pushed under which is not good I'm going have to make sure that
1:40:59
that is working correctly so let's go back to the servers channels show page and I think
1:41:06
I'm going to edit right here so this div where we're taking up the full height we can just add in a custom height so let's
1:41:12
say like 80 view height and see if that gives us enough space no I think that's
1:41:18
perfect it's actually really good but there still is the option to resize the
1:41:23
fields which means that they the user could kind of like stretch it so that the UI does kind of break but what you
1:41:29
can do is you can just remove the option for resize by doing
1:41:35
style then set resize to none and if we come back in here boom we
1:41:43
no longer have that problem although I might even want this text field to be a bit larger cuz it looks pretty small
1:41:50
let's make sure that's taking up the full height doing height fold and then I'm going to increase this from 40 to maybe
1:41:57
64 let's see you know what I'm do I'm going to
1:42:03
add a color on here just so I can make sure that it's taking up the right amount of space on this element where we
1:42:09
have the height I'm going to add a pink background okay so this is the space
1:42:14
that it should be taking up but it looks like our text area is only taking up about half of it even though I have the
1:42:21
height full so maybe it's the div that's in the middle between these think we
1:42:27
need to add height full too um still not really showing up
1:42:35
correctly maybe I have to add Flex to this top level top level oh wow okay that kind of
1:42:44
broke some things that's so weird so maybe I have to add width
1:42:50
full this element now why is this what is happening why did
1:42:56
that go so small it's actually so
1:43:02
Random sometimes there's some weird stuff with like CSS but I think you guys already probably understand
1:43:09
that like what the what is happening all right let's remove the flex class because that obviously didn't help I
1:43:16
want to figure out why this isn't taking up the full height those so you can kind of like
1:43:23
inspect in the HTML and make sure that everything's working so right here this is taking up full height but the form is
1:43:32
not for whatever reason looks like the form is like scoped down so one option is to actually add
1:43:41
the class door form I just set in class right here set
1:43:46
this to height full let's see if that helps so I mean it does kind of help
1:43:52
although now it looks like it's taking up way more space than we have available so I'm going to try to reduce
1:43:59
this height 64 to maybe typ 40 again and see how that looks no it's still not
1:44:06
really working correctly um I wonder if it's because of the height ad VI I'm going to try to
1:44:13
reduce that to 60 just for a second all right already already we're
1:44:18
getting better progress although now it's kind of like there's a little space at the bottom so we could increase this
1:44:25
height of the message section this is where the messages are going to be by the way try to increase this to 70 VI
1:44:33
height and you know what I think this looks perfect right here I'm just going to remove that pink
1:44:39
background and boom we just have the text field right here and we can enter
1:44:45
in our text or whatever message we have so the next thing I'm going to do is I'm going to add a nice little submit button
1:44:52
on the right side and I told you guys I was going to do that trick instead of just saying like
1:44:57
f. submit you can do a button tag you have a button tag type
1:45:04
submit and we can put an icon inside of this like a cool looking icon so I
1:45:11
usually go to Hero icons for my icons because they're all completely free to use and yeah it just works really well
1:45:18
with rails I'm going to go and find this paper airplane I think that's pretty standard icon to
1:45:24
use and I'm going to drop this inside of that button tag and then we can set a width on this
1:45:30
let's say like wids 10 and I'm going to try to make it a little bit smaller I'm I'm going to make it
1:45:37
lighter let's see looks like there was an error because oh I forgot to add the do for
1:45:45
this button tag CU we are trying to pass in content and I have the end so you need to make
1:45:51
sure that you have a do right here and if we reload oh check that out
1:45:58
do have the send icon over there but what I actually want to do is I want to layer it on top so it kind of
1:46:04
looks like it's inside of the text area and to do that I'm going to add an
1:46:10
absolute class to the button and then because we have relative right here on this wrapping element it knows that it's
1:46:16
only going to be absolute relative to this one element so that's a kind of
1:46:23
cool CSS tip that I picked up so we can say absolute top zero and let's do right
1:46:29
zero then if we reload and go back you'll see that it is perfectly inside
1:46:34
the element although the positioning is a little bit messed up I'm going to try to center it in the middle so we can
1:46:40
just add like some custom values say right four top eight give that a
1:46:46
try it's a little better I might increase the right a little bit Let's Do Right six top
1:46:55
team and go back here oh yeah that looks perfect to me so now the other thing is
1:47:02
that when you hover on it you can't really tell it it is icon because there's no effect so I'm going to go to
1:47:08
this button tag and I'm going to add cursor pointer and we can also add
1:47:14
some like I kind of want to make it a round button with a background so let's do GG gray
1:47:20
500 E3 and then rounded full and take a look at how that looks
1:47:27
all right already I think this looks pretty good now because we added the padding I think we could reduce the top
1:47:32
a little bit so we could say top 12 and I think that's perfect and we can
1:47:39
even add a little hover effect on the button so we could say hover PG inteo
1:47:47
500 you totally know when you hover it's like boom are you ready to send a message we could even make it kind of
1:47:53
like increase the size a little bit we say hover scale
1:47:59
105 boom we have a nice fun button all right this is coming along
1:48:06
really well press send oh it looks like we got an error have uninitialized
1:48:12
constant servers Bing colon channels
1:48:18
H that was weird so if we look at the path we're going to server
1:48:23
Channel messages path so that should be fine but I already know we don't have
1:48:30
the controller created yet but I don't know why we're seeing that error we have the scoping it should be
1:48:40
fine I'm not sure come in here oh you know what I
1:48:46
think this error just means that there is no you know servers channels names space so let's just go and add our
1:48:51
controller and I think we should be able to get past that issue so what we need to do is inside of our controllers
1:48:58
servers folder I'm going to create another folder called channels and then inside of there I'm
1:49:03
going to create our messages controller and then let's create our
1:49:10
class by adding these modules we're going to have module servers and module
1:49:17
channels this is just for namespacing and then finally we can add our class
1:49:22
messages controller this is just going to inherit from the application
1:49:27
controller and if you guys remember the only action that we're going to have on this messages controller is for creating
1:49:33
the messages so we can do def create and now we can actually set up our code so
1:49:41
first of all we're probably going to have to set the server and the channel and the message or not the message we're
1:49:47
going to create the message so let's get started with setting the server so we can say server equals server. find
1:49:55
Rams server ID and we're going to do Channel equals off of the server
1:50:02
channels. find grams Channel ID these
1:50:07
are all things that are going to be coming through that URL and then finally we can create the
1:50:13
message by saying message equals channel.
1:50:20
messages create and we pass in our message prams which is going to be a
1:50:25
method that we Define down at the bottom of this controller so I'm going to add a private section and then I'm going to
1:50:32
Define our messages prams it's going to be prams dot now I
1:50:37
know there's a new method that they added so I'm going to go and try to do it that way I'm going to go over to the channels controller and just take a look
1:50:42
at the server Channel prems it looks like the new method is called expect so we can do do expect and then we're going
1:50:49
to expect this namespace and then whatever parameter are getting passed in so I'm going to try to do that same sort
1:50:56
of vibe say expect we're going to expect a message namespace and then we'll
1:51:02
passing an array of all of the parameters so really it's just a body now I don't think we're passing in
1:51:09
the namespace on the form right now
1:51:14
so we can add that by going to use servers
1:51:20
channels and the show page and on this form width we're not setting a model so
1:51:27
I think we can set might be like
1:51:33
as say as message or maybe it's model name or something but I'm trying to set
1:51:39
that you know that nested parameter we can actually go into the
1:51:44
console and look at the request that was sent and see you know what was sent so
1:51:52
right here actually don't see
1:51:58
it so let's go ahead and just try to redo this I'm G to go back to that server
1:52:04
send a new message and boom I'm going to go to the terminal now and I want to see what was
1:52:11
sent if we see this post request right here it looks like we're just passing
1:52:17
the body directly there's no nested like message you know hash which is usually
1:52:22
what will happen uh so another option is just to set the model we can say model
1:52:29
equals server channel. messages. new and now it'll already know to use this you
1:52:36
know that model as the nesting I think that'll bring us to our next error it says we don't have a
1:52:43
messages defined for the server Channel and that goes back to if you guys remember when you generate a new model
1:52:49
or generate a scaffold the the model that you create will know about the parent but the
1:52:54
parent doesn't know about the child until you add that link we have to go and manually add that link to our model
1:53:02
let's go over to the app models and let's look for the channel model oh not this look this is actually
1:53:10
what I was talking about remember how said that channel might be already taken it's literally right here there's
1:53:17
a models Channel and that's just for I guess that's part of uh action
1:53:22
cable or whatever so that's a good thing that we added our own namespace so let's go to models I think
1:53:29
it's Channel message right here so right here this looks good
1:53:35
actually everything's set up here but if we go to server channel here we go
1:53:41
that's where we have to add the link so I'm going to add as many messages and I'm going to specifically
1:53:48
set the class name because again it's not going to know you know what class to
1:53:53
use just going to look for like a regular message model which we don't have we what we do have is this right
1:53:59
here oops so the channel colon colon message so I'm going to put that in the
1:54:05
class name so now we have many messages it already knows to look for this class name and then for the foreign key I
1:54:13
guess we might as well set this it would be whatever we what did we set I don't
1:54:21
remember uh let me go and look so let's go to DV
1:54:28
migrate go to the latest one okay it belongs to server channel so it would be server Channel
1:54:33
ID like this we set that forign key make sure that this everything knows what
1:54:39
we're talking about cool so now if we go back the form does work properly and if I send my
1:54:47
message uh all right here we go so it looks like the parameter missing because
1:54:52
now it's using Channel message instead of message so I guess I'll just update our controller to look for the
1:54:59
new uh parameter so let's go to servers channels messages controller
1:55:06
and instead of looking for a message we're going to look for channel message and we're going to permit these
1:55:11
attributes and then inside of the create action this should be fine so we're going to create that new message we
1:55:17
probably want to do is after we create the message uh actually once one thing I noticed we're not sending the user so
1:55:25
we're creating a message for channel but we're never sending user so we actually want to do is instead of doing create
1:55:30
let's say new and then we'll be able to set that user by saying message. user
1:55:35
equals current user and then we can check if this saved so if message save
1:55:41
let's redirect to actually we since we don't have like a new action we might just want to
1:55:47
redirect anyways even if it doesn't save we can just say redirect to
1:55:53
I think what we want to do is go back to the channel page so let's say redirect to
1:55:59
server Channel path and we'll pass in the server and the
1:56:05
channel I think that should work let me just go back
1:56:11
here and let's try to send a message look it actually sent well I
1:56:17
think it sent because there wasn't any errors but we're not rendering out the messages right now
1:56:23
so that's kind of like the next thing that we'll add so let's just jump straight into that so I'm going to go
1:56:28
over to the app views servers channels show
1:56:33
page and inside of here right in this section with the height 70 view height
1:56:38
that's where I was going to render the messages so let's just go ahead and do that let's say server channel. messages.
1:56:45
each do message like that and we also probably
1:56:51
want to order order them real quick CU I always know that the order gets messed up so let's say order created
1:56:59
at would it be ascending or descending we want to show the latest I
1:57:06
think we want to show the newest ones at the bottom so instead of descending it's actually
1:57:12
ascending I think cre it at but we can always figure that out later so created at
1:57:19
ascending then inside of here let's add or message just I'm going to just do a
1:57:25
simple simple UI for now so let's just I mean it could be as simple as just printing out the
1:57:33
body so let's do sage. body just make sure that this works
1:57:39
before I go into like styling I don't no I don't see any
1:57:45
messages that's weird I'm going to go in the console URC
1:57:51
and I'm going to check Channel message wait Channel colon message.
1:57:58
count we don't have any channel messages so I guess it didn't really go through there must have been some error
1:58:04
where it didn't save what I'll do is I'm going to leave the console open the left
1:58:10
and I'm going to try to go and create a message again and see if there's any errors
1:58:16
so I mean there it didn't look like there was an error but it also didn't save or would whatever
1:58:24
reason so let's go back to this controller let's see what's happening oh look guys I forgot to say save it's
1:58:31
hilarious so yeah of course after we initialize the message model set the user we definitely want to
1:58:38
save so I'm going to reload go back say
1:58:43
hey and oh we do get an error saying missing model class server channel for
1:58:51
the channel message huh server channel oh so I
1:58:58
guess uh the association that it's looking for the model that it's looking for isn't correct it's looking for it
1:59:05
all in one word but we actually separate this with Colin so where we want to look is the
1:59:12
app uh models Channel
1:59:17
message oh right here so we're saying belongs to server Channel but we don't actually have like a server
1:59:24
Channel what they're going to look for is you know server Channel we actually want to look for a server col colon
1:59:31
channel so all we have to do is just set the class name here as well like we've done in those other places so now it's
1:59:37
going to look for the correct namespaced model all right so let's go back in here
1:59:45
we have no messages we should be able to create the first one and say hey check it out we got the
1:59:52
hey message right up here that's incredible next thing we could probably do is just you know add a little bit of
1:59:59
styling whatever let's go to what was it we just put it straight
2:00:05
up on the Channel show page so we might want to even put this into a partial why not let's
2:00:12
render message partiel then we'll pass in message right here then inside of
2:00:19
that servers channels folder I'm going to create a file called undor message.
2:00:24
html.erb we can just drop in this content we have that message body and
2:00:30
then we can do a little bit of styling here so you like padding add a little
2:00:35
background maybe make the text larger and lighter all right check that out we get
2:00:44
our message showing up although usually uh yeah I'm probably going to
2:00:51
add some margin like to the sides and like make it either go to the left or the right think in Discord maybe like your
2:00:58
messages go to the right and the other people's messages go to the left that's usually how it is in chats I don't know
2:01:04
how they do it on Discord I don't really remember they might just put it all on the same side think let's just start by
2:01:10
putting it all on the left side and then we can think if we even want to do that later so inside this message parcel
2:01:16
let's just add Mr Auto so that should add margin to the right so it's not just taking up the full width although it
2:01:22
still looks like it is for whatever reason so I'm going to go back to the show page and what I'll do is on this
2:01:27
div I'm going to add Flex Flex call class I think that should fix it yep
2:01:34
that already helps a lot and I also want to add some padding because I don't like how the message is just right on the
2:01:40
side so let's add PX4 and boom now we at least have some
2:01:46
padding and then we might want to add a Min height or a Min width I mean because
2:01:51
then if someone says like something really short it doesn't just have like this small element we could still have a little bit of space so back on the
2:01:58
message partial we could add Min width and we just say like XL I think
2:02:06
that'll work there we go so at the minimum it's
2:02:11
going to be this XL although we could probably change that to like large we don't need
2:02:17
XL and let's test it out let's test it out if this works again we say yo and it
2:02:23
does show up although we could probably add some padding between these elements so I guess I'll go back to the
2:02:29
show page I I'm going to add margin top on this just so that our messages aren't
2:02:36
directly actually I don't want to mess up the rest of the styling and margin top we'll totally do that let's add padding top instead and then what I'll
2:02:43
do is I'll add gap between each message by just saying Gap four now it should add space between each message that's
2:02:50
already really incredible now one other quick thing is we can add the user who actually sent the message
2:02:56
we can put their username somewhere in this message part so so let's go back to the message uh and I'm going to add a flex
2:03:06
Flex call class and then I'm going to put the body inside of a P tag why not
2:03:15
I'm going to put a Spam tag for the username just say like sent by and we'll
2:03:21
do the mess Mage do user.
2:03:26
username all right we reload boom it says the user who sent it this is
2:03:32
already a great
2:03:37
experience we can basically just keep sending messages although now it gets to the point
2:03:43
where the messages are overflowing so we're going to need this element to be
2:03:49
scrollable let's go back to the Channel show page and let's just say overflow y
2:03:55
scroll we know that that element can definitely be scrolled and boom already
2:04:01
this is a great chill experience I think that's pretty awesome we got chat rooms channels everything
2:04:08
set up only next thing kind of like the last thing I think we had to do is just
2:04:14
add in the ability to invite other people to your room talk to
2:04:19
them this has already been so crazy we've done so much coding I can't
2:04:25
believe we got to this point this is this is beautiful actually know I'm going to create another
2:04:31
channel uh LS room just going to be having for having some fun and I want to
2:04:37
make sure that this works too so it does totally work so we have the chill Lounge
2:04:42
we also have this room and of course we could create as many channels as we want as many servers as we
2:04:48
want yeah it's beautiful
2:04:57
all right so now let's build a feature to allow you to add members to your server so in Discord usually how it goes
2:05:05
is you have the ability to create an invite link for a particular server and
2:05:10
then anybody who gets that invite link can join the server and then be able to talk in it so let's go ahead and add
2:05:18
that feature so we can kind of think like where do we want that button to be I
2:05:23
might just put it straight up on the server show page for now so if we go to
2:05:29
servers uh show page let me close this
2:05:34
out uh right up here we have there the title so like the server show page is actually super super
2:05:40
simple uh I'll probably do is maybe I'll just have a div
2:05:46
underneath we do with full Flex justify
2:05:52
then we can put any options that we want to show only the user CU only or for only the owner because only the owner
2:06:00
should be able to see these buttons anyways so we can just say wrap this div in a check we could
2:06:08
check if at server. owner is equal to the current user and in that case we'll
2:06:14
have any buttons that we want the owner of this server to be able to see and one
2:06:20
of them will just be a link to create invite
2:06:25
link and this is going to go to some path that we are going to generate because we don't have a path for this
2:06:31
yet but let me just style this a little bit I guess I'll turn this into a
2:06:38
button let's go Indigo take a look at this so if we go
2:06:44
to the server that's weird there's like a little UI glitch
2:06:50
okay no problem uh it looks like the button is over here oh I guess we already have a Indigo
2:06:57
background let me just remove that because we don't really need this anymore now that we've figured out those
2:07:02
UI bugs yeah this honestly looks so good we
2:07:07
have this create invite link button now and clicking that should bring us to you
2:07:13
know that page to create the invite links so we don't really have anything
2:07:18
like that now and it's actually I think this would require another model and you know some more
2:07:27
pages so we're going to get to that in just one second so now we have this you know
2:07:34
create invite link button but we don't have the page for actually creating it
2:07:39
and like the form and everything so that's probably the first thing that we can work on
2:07:44
adding so I'm just going to open up the code editor
2:07:53
and now let's go and let's go straight over to config
2:07:59
rout RB and inside of this config R RB we can
2:08:05
figure out where the invite link R should probably be I think it should be inside of servers because you're going
2:08:11
to send invite links to a server so what I'll do is I'll add a resources invite links and then I'm
2:08:18
going to say it's only going to be the new and the creat
2:08:23
action yeah so we're going to have a new page and then a create action oops so now that we have that
2:08:30
route set up what I'm going to do is I'm going to go over to the controllers and then the servers folder and I'm going to
2:08:37
create that new file for invite links controller the
2:08:42
RB we're going to have the module servers and then the class for the
2:08:47
invite links controller and this is going to inherit from application
2:08:55
controller and then we can do def create oh and it's also going to have a new
2:09:02
action so one thing we're probably going to want to get into also is like authorization make sure that nobody else
2:09:09
except for the owner can actually get to this route even if they try to hack the URL
2:09:14
and even though we're hiding the button we only show that to the on the page if
2:09:19
someone's smart enough they could totally back the URL and get around that so we might as well hover that case by
2:09:28
just adding before action say authorized owner and that'll be a method that we Define so just put
2:09:36
this down at the bottom and right here what we'll do is we'll redirect to root path
2:09:44
unless the server. owner is equal to the current user and this will just auor
2:09:51
make sure that only the owner can view these two routes now we also need to set the
2:09:58
server before we do this so I'm just going to add set server as a method to
2:10:05
that we're going to run and this is going to set that server instance variable so we can say server
2:10:12
equals actually another way to kind of make this more secure instead of just setting server by the ID which that's
2:10:18
always way less secure cuz like again if someone's smart enough they can actually hack it so instead we'll say current
2:10:26
user. own servers. fine so we're only going to be able to find servers that a
2:10:31
user owns that's another important thing and then we'll just pass in the pams
2:10:37
server ID and now we should have that server created so the next thing is we're going
2:10:44
to actually have an invite link model which we don't have yet so I think a
2:10:49
server will have many invite links so let's go ahead and generate that new model by going to the
2:10:56
console and I'm just going to zoom in here and let's generate a new model so I'll do realg model and I'm going to go
2:11:03
with the same namespace that we've been doing so I'll do server slash invite link and then we'll just say know this
2:11:10
belongs to server and it's also going to have like any fields that you think you should
2:11:16
have on this invite link I think all we're going to have is like a unique it should have a unique ID
2:11:24
so if you ever been to Discord when you get an invite link it's usually like a URL discord.com invite and then slash
2:11:32
some unique ID for that particular server so we're going to need something
2:11:37
like that so I might just create another field called like
2:11:43
link or we could just even say unique ID and then this is going to be type unique
2:11:48
so instead of string it's actually just type unique like this and I think it's already going to be a string by default
2:11:54
but this is just making sure that it is unique and I'll show you what that means but let's press enter to generate this
2:12:00
model again it's going to ask if you want to override the server don't override it because we have important
2:12:05
code in there already so just say n for no and now let's take a look at that
2:12:10
migration I'm going to C this file and as you can see we're setting up a new table server invite unor links which
2:12:19
belongs to server it has a unique ID and then we also have this index which is
2:12:25
verifying that you know every unique ID is actually unique see unique true so
2:12:33
now let's migrate the database with real DB migrate and boom we now have that server
2:12:39
invite link model so what I'm actually going to do
2:12:44
is uh we also have to go and edit the
2:12:49
app models server invite link so let's take a look at that real quick this is actually set
2:12:55
up correctly so we have a server invite link belongs to server but if you go over to server it doesn't know about the
2:13:00
invite links yet so I'm going to add that has many as many invite
2:13:06
links and then we'll do class name because it doesn't it has to look for
2:13:11
the specific class of course so we say server col in invite
2:13:18
link and then for the foreign key I don't think we have to actually set this CU this is already basic we probably
2:13:24
didn't even need to set this for the channels but yeah whatever I'm just going to leave that now let's go back to
2:13:29
the controller and I'm going to initialize a new invite link on the new actions we can say invite link equals
2:13:36
know server. invit links. new and we're also going to need the
2:13:43
route for this uh but let's get to that so if I reload come back here what I want to do
2:13:50
is I want to change this UR of the create invite link right now we just have a blank URL so I want to change
2:13:55
that to our new path that we added so I'm going to go over to the Views
2:14:00
servers show page and then right here on create invite link we have this
2:14:05
placeholder I'm going to replace that now with our new path is going to be new
2:14:11
server invite link path and then we're going to have to pass in the server right
2:14:17
here and if we reload it looks like that works so we press if we do press the
2:14:25
button so if we do press the button it says that we're missing a template because we have not added this page yet
2:14:32
so we can fix that by adding the page for that path so what we're going to do is go to the Views servers and we need
2:14:39
to create a new folder for invite links so do invite unor links and then I'm
2:14:44
going to create a new file new html.erb and inside of here we'll have the code
2:14:51
for that invite link form so one thing we're going to want to do is add the turbo frame tag dashboard
2:14:57
that's what we're using to kind of like deconstruct our app to make it more like a single page
2:15:03
app and now if you go and click create invite link boom you would see it although we don't have a form yet so we
2:15:11
can just go ahead and add that form so we'll do form width going to set the URL to the server undor invite links path
2:15:21
then pass in the server of course and for the model since we do have an invite link variable that I set we can pass
2:15:29
that into and I'm going do a do F now for the invite link actually now
2:15:36
that I think about it the invite link doesn't really have any attributes but one thing that they
2:15:42
usually do have on a Discord is an expiration so we forgot to add
2:15:48
expiration but that's probably something that we want to have like how long does it expire is it going to be like 7 days
2:15:54
you know two weeks a month uh but honestly that might just be
2:16:00
another feature I guess H I wonder how we're going to do
2:16:05
this so maybe actually to keep it simple maybe we don't even need a new page now that I think about
2:16:13
it maybe this link right here if we like just for just for now right until we
2:16:18
build that feature you can keep it simple Le so when you press create invite link it just creates it
2:16:24
automatically and then it allows you to copy it cuz that's kind of I think that's how they do it in Discord but
2:16:29
then of course they have the option to add the expiration date but I don't really know if I want to build that just
2:16:35
yet we can build that as like an additional feature so yeah now that I think about
2:16:40
it maybe we'll just get rid of this New Path so we can probably delete this whole actually no you know what I'm
2:16:46
going to have a show page so we'll be able to show the invite link allow the user to cop copy it to the clipboard or
2:16:53
something and we don't need this form with anymore and I'm also going to go back to the controllers the servers invite links
2:17:01
controller and let's just get rid of this New Path instead we're going to have def
2:17:07
show and then let's go back to the server show page so right here for create invite link instead of going to
2:17:13
the New Path it can just go to the create path which is server uncore invite unor links path then we
2:17:21
have to make it send a post request instead of the default get request I'm add a data key I'm going to set the
2:17:29
derbo turbo method to post it's going to make a post request to this route and
2:17:36
then inside of our controller right here on create we could just simply say like
2:17:42
invite links. create set this to a variable and then
2:17:48
we'll redirect to the show path pass we say redirect to server in invite link
2:17:54
path pass in server pass in invite link the other place I'm going to change
2:18:00
is in the config routes. RB so right here on the resources for invite links
2:18:06
we're only setting the new and create I also want to set the show actually I want to set the show instead of the new
2:18:12
because we're no longer having that new page so we're just going to go straight
2:18:18
to the create like you press the button it creates the invite link bring you to the show page you copy it after that you
2:18:24
can't really get back to the old invite link that's just kind of the functionality for now because I guess it's easy to
2:18:30
build I think that works with me and then on the show path we're going to need to set our invite link we'll just
2:18:37
say server invite links findind and then we can pass in
2:18:43
pramps ID yeah I think this looks pretty good although when you create an invite link
2:18:49
right now we're not setting that unique ID so that's something we need to do
2:18:54
right away so what I would probably do is go over to the model uh server invite link and I'll add
2:19:01
a before I'll do before validation call back to set the
2:19:09
unique ID so right here and then we can also do
2:19:14
an if so we only want to set it if it's not already set so we can just say if
2:19:19
not if not unique id. present there we go and then I'm going
2:19:26
to put this method in the private section create a set unique ID
2:19:33
method where we can just say self. unique ID we're going to set this to
2:19:38
secur random. uid which is a pretty good way of creating a unique ID although I'm
2:19:46
not sure how this would scale if I'm being real then we just say save so something
2:19:52
like this and I think this should work for now and secure random uu ID it
2:19:58
should be pretty secure because it creates like this really long key that probably will always be unique even when
2:20:05
you get to like millions of users I think companies still use this all the time right that sounds pretty good so
2:20:13
let's see if it works if I go to the server page press create invite link I can't actually tell if it did
2:20:20
work we didn't get any errors at least I didn't see any errors so I want to say
2:20:25
that it did if we look in the console it said it inserted into server invite links so I think it did create it but
2:20:31
we're just not showing anything on that page so let's go over to the page so the
2:20:38
app views servers invite link show page and what we're going to want to do
2:20:43
is just add that section so what I'll do is I'm going to copy code from this server show page
2:20:51
just cuz be easier but I'm going to delete this link right
2:20:57
here then I'll just say like server name invite link as the
2:21:05
title and right underneath it and add a
2:21:13
div add just a little bit of styling here then we could print out whatever
2:21:19
the link for the invite is right now I'm just going to start by printing out invite link. unique
2:21:28
ID this so let's go back try to do this again create invite link and check it
2:21:34
out it actually created the invite link and it gives us the unique ID that's pretty
2:21:40
cool what I'll do I'm going to make this text larger no a little bit lighter add some
2:21:45
padding now we have to think about what what the URL will be so what thinking is
2:21:51
let's just do the same thing that Discord does do like slash invite and then just pass in whatever the ID is and
2:21:58
if our app can find an invite link with that ID then we'll allow you to join that
2:22:04
server so to do something like that what I'll do is I'll go over to the config
2:22:09
routes. RB and I'm going to Define A New Path so let's do we could we could use
2:22:16
resources but I think it's easier to just Define the path manually so it's going to be a get request or a get path
2:22:24
and we'll do slash invite slash and then whatever the ID is we'll just do unique
2:22:29
ID and notice how I'm using a colon so when you do a colon rails knows that this is supposed to be a dynamic path so
2:22:36
whatever is passed in here will get sent over to the prams as this you know value
2:22:42
so we can say prams unique ID now now we just have to set what controller is
2:22:47
going to handle this we can say two and then let's create a new controller
2:22:52
called invitations and then we can just handle this on invitation show
2:22:57
page about that invitations wait am I spelling that
2:23:04
right I think I am all right so let's go inead and
2:23:12
Define that new controller so I'm going to go over to the app controllers create a new file called
2:23:18
invitations controller RB and this is just going to be a
2:23:26
controller on the main level so it's not nested inside of any modules or anything
2:23:31
it's going to inherit from application controller and then it's really just going to have a show page now what we'll
2:23:36
do is we'll try to find an invite link with that unique ID so say invite link
2:23:42
equals invite link. find by
2:23:47
ID and we'll pass in the pams unique ID and then if we can't find an invite
2:23:54
link we can just show like a message like no invite link found with that
2:24:00
ID but why don't we just handle that on the on the page so let's go over to the
2:24:05
app views and we're going to need to create a new folder that matches the name of our controller which is
2:24:11
invitations so we're going to have an invitations folder in the view and this
2:24:16
is going to have a show template so show. HTML
2:24:21
earb and inside of here we can handle the people who are actually going to that invite
2:24:32
URL all right so now we have the ability to create an invite link this is what it
2:24:38
kind of looks like we just are printing the ID but really we already know that the path that we're really looking for
2:24:46
it's going to be our website URL SL invite SL unique ID so all we have to do
2:24:52
is just show that to the user and then they're going to be able to copy it uh themselves so let's go ahead and handle
2:24:58
that real quick by going back to the app views servers invite links show page all
2:25:05
right and then right inside of here this div we're just printing out unique ID so all we have to do is add well the domain
2:25:14
how do we get the domain remember maybe we could do root URL do slash invite and right here this
2:25:21
is just plain text but then the embedded Ruby will actually fill in our
2:25:27
content let's see if that works let's reload go back to the main Server create
2:25:33
invite link oh yeah check it out it does work although there's an additional slash because I guess when you do root
2:25:39
URL it already has a slash so all we have to do is just get rid of that second
2:25:45
slash make sure that that is looking good so we can create invite link oh and this is what the invite link would look
2:25:51
like and what should happen is you should be able to share this with anybody and allow them to join your
2:25:59
Discord server so let's try that out let's go into a new incognito window and
2:26:04
I'm going to paste in this URL now what happens is it does tell me to sign in
2:26:09
which I guess that's fair I think you need to be signed in before you can join server right so let's go ahead and try
2:26:15
to create let's sign up and create a new account so I'm just going to create a little
2:26:21
test account to go oh yeah one thing we didn't set
2:26:30
is I don't think we're handling like spaces and usernames because usually you wouldn't want any spaces or like you
2:26:37
know you might only permit a certain amount of characters uh so we're we're probably
2:26:42
going to want to handle that in a second but for right now I'm just going to put in whatever username I want to go with
2:26:47
let's put in a password all right then we sign sign up and what happens with device is after you sign up it usually
2:26:54
will bring you back to the URL that you were trying to visit before so now we should be on that invitations path but
2:27:00
it looks like we're getting this error and oh it's because uh it's trying to find the invite link but if you guys
2:27:07
remember I did namespace that so that's not really the correct thing so let's go over to the invitations controller
2:27:12
instead of invite link it's actually server colon colon invite link uh so let's go back reload
2:27:21
and I'll actually go back to that URL in the browser so this is what it looks like when somebody goes to your invite
2:27:26
link so obviously it's not very inviting but all we have to do is just add the code here to kind of like
2:27:33
simulate something like Discord like I know in discord's basically just a mode out in the center of the page that says like Do You Want To Join This Server so
2:27:39
that's kind of what we'll do so let's go over to the Views invitation show page
2:27:45
and right here on this invitation show page let's start styling this I'm just going to do with full height screen Flex
2:27:51
Flex call Item Center add some padding and this is basically just going
2:27:58
to Center whatever content we have inside so then I'm going to add div class I'm going to give it a Max width
2:28:05
it's usually what I do for those you know Center elements and we can even give it a background too so let's say
2:28:11
like BG gray 600 and then we're going to put a
2:28:16
title so let's do title with light text and this will just
2:28:23
say like join and then we'll put the server name so we should be able to have
2:28:28
the server from that invite link uh but we have not defined that yet so let's go
2:28:33
ahead and Define it in this action and server is just going to be invite link.
2:28:39
server or I guess actually we don't have to Define this in the controller usually I think it's better to have less to find
2:28:46
in the controller just cuz it'll get messy especially for something that's so simple as just saying you know invite link. server.
2:28:54
name but actually another thing that people usually like is adding delegation
2:28:59
so instead of like all these dots if you add a delegate method you're going to be able to just access uh like an
2:29:07
associations method just straight off of the record and I'll show you what that means so if we go to the models and it's
2:29:14
go to server invite link and if I add a delegate let's say like delegate
2:29:20
um let's do name to uh server this and then I think we say
2:29:28
prefix true we can also say if so if there's
2:29:33
not a server it'll actually throw an error there is a possible way to just say no but I think every invite link is
2:29:39
going to definitely belong to a server so we don't really have to worry about that but if we go back now instead of
2:29:45
saying invite link. server. name we can say invite link. server underscore
2:29:51
name I reload and boom it does work so that's totally good and we'll probably
2:29:56
just do a little bit more styling on this so actually I'm going to give it a fixed height say height 40 view height
2:30:04
and then I'm going to do Flex Flex B Center all the content again and I'm going to add some padding take a look
2:30:10
all right this is already looking a lot better so we have like join server we can even show who it's by if we wanted
2:30:17
to so why don't we do that
2:30:23
so I'm just going to have the second piece of text is going to just say who
2:30:28
owns the server say owned by and then print out
2:30:34
the invite link and this is another thing I guess we could use delegation but it's kind of
2:30:39
it's going to be more tricky so I'm going to say invite link. server. owner.
2:30:45
username that should be fine anyways so see we have this text join server owned
2:30:50
by Inigo and you know I want to have I want to make this join title
2:30:56
larger all right I guess that's not bad and then underneath we're probably just going to have like a big button
2:31:03
that says join let's go ahead and do
2:31:08
that let's have link to join server actually now that I think
2:31:15
about it this title would probably say like you were invited to join
2:31:21
this something like that you were invited to
2:31:28
join a server we do that it might be too large
2:31:34
I think text 5xl is way too large let's make that smaller you invited to join a server and then what I'll do is I'll
2:31:40
have another piece of text I'll just copy
2:31:45
H1 make this a little bit smaller let go just regular XL and then we'll
2:31:53
print out uh the server name and this is going to be a H2 instead of H1 it's cuz
2:32:00
usually you want to make these headers unique you don't want to have more than one H1 it's just like a CSS thing so you
2:32:06
invited to join a server server six owned by Indigo although I might make the server name like the largest
2:32:14
thing yeah obviously this isn't this isn't
2:32:20
beautiful but it's okay this is pretty good for now and then for the join button I want that to definitely be very
2:32:26
obvious so I wonder if I can have like all right let's put a placeholder right now because that's another route that
2:32:32
we're going to have to Define but let's do some padding large I'm also going to make
2:32:38
this text pretty big let's do a blue background let's reload all right it's
2:32:45
not bad we have the this join server button
2:32:50
and I'm going to try to see if I can do Mt or margin top auto push it down okay that totally does
2:32:56
work that's nice and then maybe I'll just make the text like really big like 3XL so we get a big
2:33:03
button and oh yeah what we could do is probably add pading
2:33:09
bottom push it up a little bit yeah that's not bad and then maybe when you hover on it it does some sort of cool
2:33:15
effects we can say like hover scale 105 you can also change the background if we want want let's say we'd go like a
2:33:22
darker blue and then boom you can totally see like when you hover on this link it's
2:33:28
totally saying that you're going to join all right so now for joining the server uh for the route since we already
2:33:35
have an invitations controller but we just have a show action why don't we add
2:33:40
a create action to invitations controller and to do that let's start in the routes so I'll just say like I'll do
2:33:47
resources this time so we can say resource is invitations then we're going to do only
2:33:54
create we don't want to override our show action that we already
2:33:59
had and now back to the invitations controller let's add a create method and
2:34:05
this is going to handle adding so I'm just going to add a comment real quick handle creating
2:34:13
membership so the membership is something that we haven't defined yet we're probably going to need like a
2:34:18
model to store that membership information so that we can tell that a user is a member
2:34:25
of like all these servers so we're probably going to have a membership model and it might even be like a
2:34:33
server colon colon membership I think that's a good way of doing it just in case we ever want to add a different
2:34:38
membership model and I I just kind of like names spacing stuff I think it's pretty
2:34:44
clean all right so yeah cuz right now I'll show you what happens if we do click like join well it actually doesn't
2:34:50
go there so let me fix that button so it does hit the create action so if we go back to invitation
2:34:57
show right here on join server let's change this to go to
2:35:03
invitations path oh right and we're going to have to pass in let's pass in just like the
2:35:11
same unique ID about that or actually we can just pass in invite
2:35:16
link I wonder what's the best way of doing probably with the unique ID so we'll pass in unique ID like this we
2:35:24
can join server uh although usually for like a crate path it's not going to know what
2:35:31
to do with this so let's manually specify the progam that we want set so
2:35:36
unique ID is set to this and then I'm going to make this make a post request instead of the default get I'm going to
2:35:43
add a data key and I'm going to set the turbo method to post all right
2:35:50
so now what'll happen if we click it should actually go to that invitations controller create and as you can see
2:35:56
it's working perfectly so then what I'll probably do is I'll just uh add a before
2:36:02
action to set invite link so that we don't have to you know duplicate code we
2:36:09
can just clean it up by creating one method down here in the private section so now we have the invite link available
2:36:16
in both places so then in create we're going to have to somehow like create a
2:36:21
membership for the server so that's the next thing that we're going to add and I think we're going to need a new model
2:36:27
for this uh so let's go into the terminal I'm going to clear this out and
2:36:32
then let's generate a brand new model for Server memberships so to do that I'm
2:36:37
going to type in RSG model to generate model it's
2:36:42
going to be server SL membership and then a membership is going to belong to a user user col belongs to and it's also
2:36:51
going to belong to a server so server belongs to and that's really all we need I guess for now so I'm going to press
2:36:58
enter to generate this again it's going to ask to override the server do not override the server because we already
2:37:04
have all that custom code and like all of those associations so you don't want to override this make sure that you
2:37:10
press n for no we can even check out the migration although I'm already pretty confident in
2:37:16
it so it looks like we're creating a table server uncore memberships and it's going to belong to a user it's also
2:37:22
going to belong to a server and then we can just migrate the database to add this new table so do reals DV
2:37:29
migrate and perfect so now we can go ahead and start the server again and what I'll probably
2:37:35
do is I'll go and update the models so like always when you do a generation of
2:37:41
a new model uh as you can see we got the new model inside a model server membership and it does know that it
2:37:48
belongs to a user it knows that it belongs to a server but these two models don't know about server membership yet
2:37:54
so let's go over to the user model first of all and let's let's add a thing to
2:38:02
add that Association so let's do has many server memberships and then the class name is
2:38:09
going to be server col membership and I think that's probably
2:38:15
all we need uh we can probably at at that point we can add another method but I don't want to get to that yet let's
2:38:21
let's save that for later just to show like you know the servers that it's joined because you have owned servers we're going to in a second we're going
2:38:27
to add join servers as an association let's just start with this
2:38:33
uh server memberships and then let's go over to the server. RB we also add has
2:38:39
many call it server memberships but since it's already the server model I'm just going to call it
2:38:44
memberships and the class name is going to be server col col membership
2:38:50
ship and I think that's good now let's go over to the invitations controller
2:38:55
and we can handle creating the membership so right here we're just going to say current
2:39:01
user Server membership. create and then of
2:39:07
course we're going to need to pass it into server we say server is invite link. server but one thing we
2:39:15
probably want to handle is this uh before action for invite link it's not checking it's not like redirecting or
2:39:22
anything if we don't find a invite link so we probably want to handle that in the create route you say redirect to
2:39:29
root path unless invite link.
2:39:35
presentes I think that's a good way of checking so if there's no invite link it's just going to redirect to root path we could even add an
2:39:41
alert and say like no you say
2:39:46
invalid invite link all right but in the other case we're
2:39:51
going to create the membership and then let's also just redirect to the root path but we can
2:39:58
add we could add a notice if we want I don't really care about adding a notice just yet let's just keep it really
2:40:04
simple and see if this works uh we might also want to check if
2:40:09
there's already a server membership so maybe instead of saying create we can say find or create by just in case
2:40:17
someone like accidentally know clicks the button twice we don't want to create multiple memberships and have anything
2:40:23
get messed up so let's see if this works try to click join server and I mean nothing
2:40:32
happened so if we look in the terminal though we got an insert into server memberships so it looks like that did
2:40:39
work so the next thing that we' add is yeah that that other Association so
2:40:46
that's what I was talking about let's go back to the user model so so now that you have server memberships let's add
2:40:52
another has many for join servers you have own servers you also have join
2:40:57
servers and join servers are going to be through so in rails you can do something
2:41:03
called has many through so you have a Association through another Association
2:41:08
and it just kind of does like some SQL magic to you know grab that Association
2:41:15
through this joining model so to add that all we have to do is just say
2:41:22
through and server memberships go ahead and do that and now
2:41:27
we should be able to see the join servers and to test that out real quick I'm going to go into the
2:41:34
console I'm going to do real SE again to the console and I'm going to check the user. last and then I'm going to check
2:41:40
join servers and we get an error uh it says could not find the ass The Source
2:41:46
Association join server on join server servers okay so that's where another
2:41:52
thing comes in so they're thinking that we're looking for an association called join server uh but we're just looking
2:41:59
for one called server so we need to set the source explicitly and the reason why we're
2:42:04
doing that is because because I want to use a custom name join servers I don't want to just say like you know has many
2:42:09
servers because we already have owned servers I want to separate them so all we have to do is just say the source so
2:42:16
the source is just the server and then what it's going to do is it's going to look at all of your server
2:42:22
memberships and it's going to pull out the server for each one and then return it for join servers so let's go ahead
2:42:29
and test this again but first we're going to have to reload the console just so we get the new code and then we can
2:42:34
try to run this again user join servers and check it out this is the server that
2:42:40
I joined so yeah that is pretty awesome just flowing we're getting this
2:42:46
app built is beautiful so I mean yeah at this point all we have
2:42:52
to do really is just show the servers that a user in is inside of so right here on the side panel right now we're
2:42:59
only rendering own servers so we also have to render join servers and to do
2:43:04
that we can go over to the Views dashboard show page actually the dashboard sidebar and then what we'll do
2:43:11
is why don't we wrap up this link for Server into a partial let's create a partial inside of
2:43:18
the dashboard Bo folder called underscore server
2:43:24
htmlv then we can just drop this code in this is going to be reused for both cases and we might also want to add like
2:43:32
a check but we can get to that later okay so on the sidebar what we're going to do is instead of even doing the each why
2:43:40
don't we do a little uh quicker way so we can just say render
2:43:47
partial you have to do it this way you have to say partial with the key and then we're going to put the name of the partial which is server now we can set
2:43:54
collection directly and just pass in own servers then what I'll do is I'll copy
2:43:59
this we'll just have two so one for own servers and one for joint
2:44:08
servers boom when we reload we can now see that this is the server that I've joined I can go into it and I can start
2:44:16
talking in chat too and as you can see it has my
2:44:21
username this is pretty awesome now one thing you'll notice is
2:44:26
you kind of have to like scroll down to see the chat that's something that we probably should fix but for right now
2:44:31
this is just so cool so I'm going to try to test it out with two people in the same server so if I go back to the
2:44:36
server six is what I called it I go to the L room
2:44:43
uh that was interesting actually I don't see the message I say hey over here check it out
2:44:49
said by Young Indigo if I reload on the left should see the new
2:44:56
message uh and yeah this is pretty cool not real time just yet right now
2:45:03
we're not really like broadcasting or instantly updating the messages on both sides that's something that you
2:45:08
definitely want to do right away for Discord it's supposed to be a realtime chat but this is already so cool we have
2:45:15
a chat room and it does kind of work you just have to reload that's something that will fix very
2:45:23
soon all right so now that we have the simple chat app set up there are a few
2:45:29
improvements that we could make and I just want to show you guys how to do that and like just add some sprinkles to
2:45:35
make this app a little bit better so the first thing one thing that I just
2:45:41
realized is that we're still showing the create channel button even for users that aren't the owner and we definitely
2:45:47
want to only show that button if you are the owner because you don't want some random guy creating channels
2:45:53
in your server without your permission so let's go ahead and fix that and I'm going to start by going to
2:46:00
the controllers uh let's go to servers channels controller and what we want to
2:46:06
do is we want to add some authorization to this so let's do
2:46:11
authorize owner and if you remember we already made a method called authorized owner and it was inside of the invite
2:46:18
links control controller but I also want to use it inside of the channels controller so probably what we want to
2:46:24
do is move this method into a
2:46:29
shared method so what what usually what we do is we can create a base class
2:46:35
inside of the servers controllers we'll have the servers base class and then we can have all of
2:46:40
these controllers that need to inherit from that inherit from the base
2:46:45
class so I'm going to go ahead and do that by creating a new file inside of the servers folder and I'm
2:46:51
going to call it base controller and then we're going to add the module for
2:46:57
servers and then we're going to add the class base
2:47:02
controller and this is going to inherit from application controller and then what we can do is we can go back to that
2:47:08
invite links controller and grab the authorized owner method and I'll go and put this inside of the base controller
2:47:15
and I'll put it inside of a protected section so the reason that we're use protected is because protected means
2:47:22
that all these methods can get accessed by controllers that inherit from this
2:47:27
class whereas the private method you would not be able to access the method this inside of the other class so make
2:47:33
sure that you're using protected and not private and then let's go back to the channels controller and I'll just make
2:47:39
this inherit from the base controller although I do need to move this servers
2:47:45
into a module just so that it knows about the context of the base
2:47:51
controller I'm just going to indent this and then back to the invite links
2:47:56
instead of inheriting from application controller let's inherit from base controller and then what we can do is we
2:48:03
could even move that authorize owner into base controller but I think it's a better idea just to use the method
2:48:10
because we still have to set the server first before we can check if the server owner is equal to the current
2:48:16
user so now that we got the authorization done I'm going to also hide the link on the page so that when a
2:48:24
user comes into a server they don't see the option to create a channel so that
2:48:29
would be inside of the app views uh servers
2:48:37
channels wherever we had that sidebar so I think it's the server it's probably
2:48:43
the server sidebar so inside of here where we have the link to create channel we just want
2:48:48
to limit this to only show if the user is the owner so we'll check if server.
2:48:54
owner equal to current user otherwise it would just not show this link then we can end this
2:49:03
off so then we'll be reload we no longer see that create channel Button as a
2:49:09
guest in the server but the owner should still be able to see that button so yep
2:49:14
it does work perfectly and we can still create the channel so let's add another one just going to
2:49:20
call this another Channel and boom now we have that another channel here and as
2:49:26
a guest I can go and access this channel although oh it looks like there is an
2:49:33
issue here because when you go to show the channel we're still doing like the authorized owner so let's go back to the
2:49:40
controllers and the servers channels controller and instead of just doing authorized owner for all of the actions
2:49:47
we want to set this to only go to a specific action so let's do before
2:49:52
action uh we're going to do the authorized owner let's only do it
2:49:59
on no I'm going to copy this percent I uh method that we're doing down here
2:50:05
just to make it a little bit easier and I'm going to specify for channels we only want to do
2:50:11
new create uh or actually probably we could just do accept so accept show cu show is
2:50:19
the only one that all of the users are going to be able to view if we reload now we should be able
2:50:25
to go back into the channel and it does work that's good we can send messages but they're
2:50:31
still not getting broadcasted which is that's probably like the biggest thing that you want to do on Discord but the
2:50:36
cool thing is that it's very simple to handle so all we have to do is go over
2:50:43
to that view let's go to the servers channels show page and in inside of this
2:50:49
turbo frame tag we can add a turbo stream frame so let's do turbo stream
2:50:54
from and then we'll just pass it into server channel so everybody who is inside the
2:51:00
channel they're going to be it's going to open up a websocket connection with
2:51:05
this identifier which is just the server channel that you're inside of so that's
2:51:10
great and then all we have to do is go over to the model or actually first we
2:51:16
need to add an ID to this section that rendering the messages so let's just add
2:51:21
like an ID of messages and it's good that we already have it in partial because that'll make
2:51:26
it easier to broadcast into this section so now we can go over to the models and
2:51:32
go to the server actually the channel message model and we could just add an
2:51:40
after create commit and this will be a new method that we create called
2:51:46
broadcast new message and I'm actually going to put this in the private
2:51:54
section and we'll create the method with the broadcast new message name and then
2:52:00
inside of here we are going to broadcast update to we're going to Target self
2:52:07
which is the or actually not self we're going to Target server Channel because that's where the user is streaming from
2:52:14
and then we can set a Target or actually this is this is the streamable so we're
2:52:20
going to broadcast to this identifier then we're also going to set the target which is the ID on the page that you're
2:52:26
going to update actually we're not going to do update we're going to do aent my bad update would replace all the content
2:52:33
inside of the element we just want to add the message to the end of that element so we're going to do broadcast
2:52:39
to pen 2 and we're going to broadcast to a server Channel and we're going to set the target
2:52:44
to messages and then we can set the partial the partial
2:52:50
was is like in the view it's view servers channels uncore message right
2:52:59
here so let's add that path servers channels message then we're going to set
2:53:06
the local so we have the message which is just going to be self because we're inside of this channel message model
2:53:13
already and this right here should actually set up the real time capabilities so let's test it out so if
2:53:20
we go back reload both of these Pages join into the channel we should be able to talk in
2:53:27
real time now if I say yo check it out it shows up on both
2:53:33
sides hey hey this is pretty awesome so now we have a realtime chat
2:53:40
using Hotwire and Ruby on Rails it's pretty
2:53:46
beautiful I know there's definitely a lot more that we need to do especially like the scrolling
2:53:52
functionality but it's really not too bad right now but of course there's always those
2:53:57
sprinkles like what we probably want to do is when a new message comes in we could automatically you know scroll down
2:54:03
to keep keep this scroll at the bottom and then of course in the future we don't want to just render all of the
2:54:09
messages because there might be like hundreds and thousands of messages so we actually just want to limit those and
2:54:16
then like maybe as you scroll up it previous messages so we can do some
2:54:21
sprinkles like that but I think this is a great place to end the first episode in the series because we already built
2:54:27
basically the whole app this has been a crazy video I hope you guys enjoyed it
2:54:32
stay tuned for future episodes in the series I'm really excited to be making these videos and yeah I can't wait to
2:54:39
hear what you guys think about this yeah has been great





















