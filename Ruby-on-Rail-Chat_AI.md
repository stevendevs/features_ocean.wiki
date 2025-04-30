 so what's a good way to test this probably just doing we can just do like a simple kind of blog boring blog app I don't know or we could do a chat we could do a AI chat app that might be fun more fun than a than just a blog app let's do that uh I'm going to do this doing scaffolding just to make it faster because I don't want have to write all of those pages by hands we can scaffold a chat


## Crear el proyecto de rails luego 
```
rails g scaffold chat name 
```


and maybe a chat just has doesn't really need to have anything maybe just a
name all right so we have the chat now let's do a Roy Street
scaffold for a message this is going to belong to a
chat and then it can have a body and we can also have a
```
rails g scaffold message chat:belongs_to body from_user
```

just have like I'm not going to actually create a user model I'll just have like a from user field and I could set that
for whatever the name is from the user so we're going to keep this pretty
simple we have a chat model and a messages model and I'm going to migrate the
database
```
rails db:migrate
```

 and let's start it up with bdev so it looks like it's running
properly and if we go over to Local Host 3000 the browser we'll see that we're
still just on the regular rail screen but we do have rails 8 version 8.0 that's pretty
cool what we need to do is go to config routes and set a route for the app so
I'm going to go down here to route and I'll set this to the chats index let's reload this is what it looks
like now so we can click create chat and like I said this is going to be
an AI chat app so I'm going to be talking to
AI so I'm going to create the chat this is what it looks like right now so we do have the
messages the URL for that is messages so we can create a message but this isn't
really configured right because we have like this chat field instead of just pulling it down from the chat so I'm
going to quickly edit the the routes and then load in the messages form to this
chats page to do that we're going to start in the in the routes to RB and I'm going to
do a nested resource so I'm going to copy the resources for messages and I'm going to add a do block here so what
this is doing is it's nesting the messages route inside of the chats
```
 resources :chats do 
  resources :messages
  end
```

 so now we can make a
request to like SL chats one messages and you'll be able to access it
like this it's kind of nested we don't have to change the
structure of the controllers unless we want to but we I'm just going to keep it simple right now so now that we have
this nesting we can go to the messages controller and kind of update this to use the
nesting so instead of just listing all the messages we could list only the messages for that particular
chat but real quickly I'm going to go over to the modules chat RB and I need to add the association to the
message because the message belongs to a chat but the chat doesn't have the
association yet have to say the chat has many messages
```
class Chat < ApplicationRecord
    has_many :messages, dependent: :destroy
end
```

 just like that and if we
want the messages to destroy when the chat's destroyed we can do dependent
destroy we make sure the messages get cleaned up if we do want to delete the chat all right so now we can go back to
the messages controller and I'm going to quickly uh do this change change so first of all I'm going to add a before
action to set the chat 


### messages_controller.rb
```
  before_action :set_chat
```

and then down at the bottom in the private
section I'll add that set chat method chat is going to equal to chat
find from the prams ID we're going to look up that
particular chat set it to an instance variable
```

def set_chat
    @chat = Chat.find(params[:chat_id])
end

```


 and now we can use it in the rest of our code instead of saying
message. all we could say chat messages that all and just kind of go through and
replace all of these places that we were using the message module

### De esto 
```
class MessagesController < ApplicationController

  before_action :set_chat
  before_action :set_message, only: %i[ show edit update destroy ]

  # GET /messages or /messages.json
  def index
    @messages = Message.all
  end

  # GET /messages/1 or /messages/1.json
  def show
  end

  # GET /messages/new
  def new
    @message = Message.new
  end

  # GET /messages/1/edit
  def edit
  end

  # POST /messages or /messages.json
  def create
    @message = Message.new(message_params)

    respond_to do |format|
      if @message.save
        format.html { redirect_to @message, notice: "Message was successfully created." }
        format.json { render :show, status: :created, location: @message }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @message.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /messages/1 or /messages/1.json
  def update
    respond_to do |format|
      if @message.update(message_params)
        format.html { redirect_to @message, notice: "Message was successfully updated." }
        format.json { render :show, status: :ok, location: @message }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @message.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /messages/1 or /messages/1.json
  def destroy
    @message.destroy!

    respond_to do |format|
      format.html { redirect_to messages_path, status: :see_other, notice: "Message was successfully destroyed." }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_message
      @message = Message.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def message_params
      params.expect(message: [ :chat_id, :body, :from_user ])
    end


def set_chat
    @chat = Chat.find(params[:chat_id])
end




end

```
### A esto

```
  # GET /messages or /messages.json
class MessagesController < ApplicationController

  before_action :set_chat
  before_action :set_message, only: %i[ show edit update destroy ]

  # GET /messages or /messages.json
  def index
    @messages =  @chat.messages.all
  end

  # GET /messages/1 or /messages/1.json
  def show
  end

  # GET /messages/new
  def new
    @message =  @chat.messages.new
  end

  # GET /messages/1/edit
  def edit
  end

  # POST /messages or /messages.json
  def create
    @message =  @chat.messages.new(message_params)

    respond_to do |format|
      if @message.save
        format.html { redirect_to @message, notice: "Message was successfully created." }
        format.json { render :show, status: :created, location: @message }
      else
        format.html { render :new, status: :unprocessable_entity }
        format.json { render json: @message.errors, status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /messages/1 or /messages/1.json
  def update
    respond_to do |format|
      if @message.update(message_params)
        format.html { redirect_to @message, notice: "Message was successfully updated." }
        format.json { render :show, status: :ok, location: @message }
      else
        format.html { render :edit, status: :unprocessable_entity }
        format.json { render json: @message.errors, status: :unprocessable_entity }
      end
    end
  end

  # DELETE /messages/1 or /messages/1.json
  def destroy
    @message.destroy!

    respond_to do |format|
      format.html { redirect_to messages_path, status: :see_other, notice: "Message was successfully destroyed." }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_message
      @message =  @chat.messages.find(params.expect(:id))
    end

    # Only allow a list of trusted parameters through.
    def message_params
      params.expect(message: [ :chat_id, :body, :from_user ])
    end


def set_chat
    @chat = Chat.find(params[:chat_id])
end




end
```



so that looks pretty good and then
21:37
also uh set message you can do that off of the chat
21:43
messages and then we can also get rid of this permitting the chat ID because that
21:48
is risky 

```

   # Only allow a list of trusted parameters through.
    def message_params
      params.expect(message: [ :chat_id, :body, :from_user ])
    end
##Cambio
 # Only allow a list of trusted parameters through.
    def message_params
      params.expect(message: [ :body, :from_user ])
    end
```



uh if you ever have stuff like this that you accidentally permit into the
pams it is risky because it allows someone to oh if they're smart enough
they could they could change the chat that the messages in which is not
great Lil Pam said hey hey what's going on bro welcome to the stream it's
awesome to have you here all right let's go back into our
code so we have this chat show page this is what it's looking like right now what
I want to do is I want to render the messages page kind kind of inside of it
and to do that I'll use a turbo frame turbo frames are I've been in
rails since rail 7 with hot wire they're pretty cool to
use I'm trying to think of where do I even want to put this I might have to rework the
UI but for right now I could probably oh yeah that's it's weird
because it's like Flex and then mix Auto I just don't know how these are even in
a line this this uh default code doesn't
make any sense so I'm tempted to just delete
it because I don't really need that may do with full light let
T and then let's just put a H1 for the chat name you can see which chat we're
on there we go that's a lot better already keep it simple

```
<% content_for :title, "Showing chat" %>

<div class="md:w-2/3 w-full">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>

  <h1 class="font-bold text-4xl"><%= @chat.name %>t</h1>

  <%= render @chat %>

  <%= link_to "Edit this chat", edit_chat_path(@chat), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= link_to "Back to chats", chats_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= button_to "Destroy this chat", @chat, method: :delete, form_class: "sm:inline-block mt-2 sm:mt-0 sm:ml-2", class: "w-full rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
</div>


```


 a l Pam said I'm
good and you thanks for the video of course I'm doing really good I'm excited that real Z is out I'm excited to talk to all of you connect to the subscribers just have a good
time all right so right under here uh let's do a turbo frame
tag we have to give it a name I'm G do
messages and what I'll do is I'll add a source which
means it will load up the source from a location automatically so I can set this
to the messages path and then we can just end this off right
here uh so what this is going to do is it's actually going to load up or it's going to try to load up the messages
index page and find a matching turbo frame


```
  <%=  turbo_frame_tag :messages, src: messages_path   %>

```


 and what I'm what I want to do is
I want to list all the messages you know underneath the chat so that's kind of the idea so if we go over to the Views
messages index page this is where it's going to be looking for the matching
turbo frame so you'll notice right here we have this section for the messages so it might be a good idea to just wrap
this but I also kind of want the option to create a new message so maybe I'll wrap this to
we can just do a turbo frame do grab all this content indent it and just like
that

```
<% content_for :title, "Messages" %>

<div class="w-full">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>

  <%=  turbo_frame_tag :messages do %>




  <div class="flex justify-between items-center">
    <h1 class="font-bold text-4xl">Messages</h1>
    <%= link_to "New message", new_message_path, class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
  </div>

  <div id="messages" class="min-w-full divide-y divide-gray-200 space-y-5">
    <% if @messages.any? %>
      <% @messages.each do |message| %>
        <div class="flex flex-col sm:flex-row justify-between items-center pb-5 sm:pb-0">
          <%= render message %>
          <div class="w-full sm:w-auto flex flex-col sm:flex-row space-x-2 space-y-2">
            <%= link_to "Show", message, class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
            <%= link_to "Edit", edit_message_path(message), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
            <%= button_to "Destroy", message, method: :delete, class: "w-full sm:w-auto rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
          </div>
        </div>
      <% end %>
    <% else %>
      <p class="text-center my-10">No messages found.</p>
    <% end %>
  </div>
</div>
<% end %>

```
 we have we're able to load up content from this page easily so if we
reload it should make the request although oh we get the an error
undefined method messages path and the reason is remember how I was just in the routes I changed the the URLs to be
nested so it's actually expecting a chat before so we need to pass into chat we
actually have to change the url in a few places around the code let's start inside of the chat show
```


<% content_for :title, "Showing chat" %>

<div class="md:w-2/3 w-full">
  <% if notice.present? %>
    <p class="py-2 px-3 bg-green-50 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>

  <h1 class="font-bold text-4xl"><%= @chat.name %>t</h1>
  <%=  turbo_frame_tag :messages, src: chat_messages_path(@chat)   %>
  <%= render @chat %>

  <%= link_to "Edit this chat", edit_chat_path(@chat), class: "w-full sm:w-auto text-center rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= link_to "Back to chats", chats_path, class: "w-full sm:w-auto text-center mt-2 sm:mt-0 sm:ml-2 rounded-md px-3.5 py-2.5 bg-gray-100 hover:bg-gray-50 inline-block font-medium" %>
  <%= button_to "Destroy this chat", @chat, method: :delete, form_class: "sm:inline-block mt-2 sm:mt-0 sm:ml-2", class: "w-full rounded-md px-3.5 py-2.5 text-white bg-red-600 hover:bg-red-500 font-medium cursor-pointer", data: { turbo_confirm: "Are you sure?" } %>
</div>






```


so instead of messages path it's actually chatore messages pad and you have to pass into
chat so that fixes that we reload uh we get that error because we
also have to change that URL on the index cuz it's no longer just message you have to also pass in the
chat the chat variable said nice nice nice it is it's
really nice all right so we reload

```

  <%=  turbo_frame_tag :messages, src: chat_messages_path(@chat)   %>
```

 now we're on the messages page but I don't want to be here I wanted to be back on
the chats Page look what happened now I get to have both The Best of Both Worlds
I get the chats page and the messages page all in one it's beautiful so that's what turbo frames are kind of like uh
they can be really cool although obviously you might want to change the UI CU it it's a little
silly but I don't mind it so now when I click new message this is also it's kind of
working but we just need to fix that method and actually we need to do a few
things so if we want to be able to navigate the same frame we would have we would add the
matching frame to the new page as well or we could have a nested frame
which might be a better idea because usually when you're in a chat and you go to add a new message you still want to
see the other messages just so you can kind of think about what you're going to say so it might be better to do a nested
frame but to do that we can add a second turbo frame tag and we can just call this like new
message add a do and end all right so now when we make
the request it's going to try to navigate just this tiny section which is good for us now we can go over
let's copy this code go over to the new and we could wrap I'll just wrap this whole thing
because that the code here is not too bad it's like 2/3 that's
good let's wrap it and then quickly we will need to update the
URLs we have to add the chat prefix and then pass in the chat variable let's do the same thing for the
form uh oh to fix this so we're expecting the model just
message uh to to set up or to let the form know about the nested
resource you can pass in a array and first of all we'll have the chat and
second we'll have the message now the form will know that it's supposed to have a nested route so that's pretty
helpful although we have to now pass in this chat variable oh and let's also delete this field for the chat ID
because we don't need that all right but back to the new we need to quickly add in the chat variable here chat is chat and there we go uh let's go back to our chats page all
right and let's try to create a new message this is what happens we go to the new message page if we say back it seems like it's working perfectly all right so cool now I could just put the body like hey what's up
from user you just put your name so I'll just say Indigo and create all right uh
we are getting an error in the controller again it's the it's the URL kind of
thing so let's go over to the messages controller and we're going to take a look at the create action in
particular so this is fine where we are creating the message where we're running
into the issue is when we're trying to redirect to the message by itself which
means uh because this isn't right we have to also do you know the array
syntax except for I don't want to redirect to the message show page in my

chat setup I actually what I want to have happen oh look we're getting error oh me

go back to chat one oh I see we're getting an error because there is

chats uh yeah what I want to have happen after you create a message is it goes

back to the page where the where the form was initially which is the index page so instead of redirecting to
message we're going to redirect to chatore messages path no pass the chat
just like that and if there was an error I think rendering new is fine still so
cool uh so the error here is actually from the message
partial pretty sure messages index because down at this section if there is messages is going to
try to oh because there's a link let me delete that real quick and we can take a look at the message partial there's not
really yeah there's not anything that would break here the only thing we might want to get rid of is maybe the chat ID
we don't really need to show that we can show the body and then we can show who it's
from cool let's reload and this is our first message if we go back to our
chat's page this is what our chat looks like right now OB see this is this is pretty
ugly but it's just a start uh at least it's working so we have messages here then we can create a
new message and still view the old one actually let's call it let's say
pizza oh what happened so it redirected the form but
the turbo frame outside of it was never Reloaded because because we did that nested turbo
frame that's one downside uh but if we do reload we'll
see that we have our new pizza message very nice now quickly know what we can
do to make this a whole lot better let's just add a quick background border kind of thing on this message make it less
ugly I'll just straight up delete this inner content let add a class P4 rounded large
BG blue 500 text blue 50 and what we'll do is we'll have a
span where we can put the message
body and let's style this a little bit uh oh wait I already had styling so
that should be good there we go now it looks like an iPhone chat let me go back to the index let's
put some margin on this messages section we could also say Flex Flex call and add some gap between each
message that should be a little bit better cool hey what's up
pizza if I go and create a new message
uh what should I say shout out little
Pam creates a message you'll see this is where the problem comes in we're not getting the new message until we
reload so I want to fix that and the way that I want to fix it is actually by broadcasting the message which makes it
better if we have two screens anyways cuz let's say this was a multiplayer chat where you have like two
people viewing the chat so I'll show you what that would mean if I go to Local Host in a new browser go to the chat now
we're in two windows so wouldn't it be cool if we could talk to each other from these two windows so I'm over here like
maybe I'm not Indigo I'm
too I just like hey it should now show up over here but obviously it's not showing up on either of them uh we also
might want to add the name so we can see the difference in name so on that message
partial you could add like another piece of text
here where you put the message from
user cool now we can kind of see who it was
from so I might say from and then we could do ml Auto so it positions itself on the right
side although that didn't really seem to work we have to add Flex class on
this that's cool although I don't actually you know if I like that all the way over
there you can also put a time stamp say at and
then message. created at I'm might do some stf time which I
don't really remember so I'm going to quickly look up time generator
to help me come up with a surf time so I want it to look like [Music]
800m so it looks something like this we can easily just copy this code that's
what I like about that website come back in here and drop it right on the created
app we now have a perfectly formatted Tim stamp right
cool


```

  <%= message.created_at.in_time_zone.strftime("%I:%M%P, %B %Y") %>
```

## `app/views/messages/index.html.erb`

 all right so what I was thinking mostly is now I want to just update both Pages after you create a new message so

that it's more like a real- Time chat and to do that it's pretty simple let's just go back to the index
page on the messages and I'm going to set up a turbo Stream So inside of this
turbo frame for messages I'm going to do a turbo stream from and let's actually
stream from the chat namespace
messages Pam say cool yeah this is going to be really cool 



```

<div class="w-full h-16">
  <% if notice.present? %>
    <p class="py-2 px-3 mb-5 text-green-500 font-medium rounded-md inline-block" id="notice"><%= notice %></p>
  <% end %>


<%= turbo_frame_tag :messages do %> 


  <div id="chat-message" class="overflow-y-auto h-50 bg-blue-300">
    <% if @messages.any? %>
      <% @messages.order(created_at: :desc).each do |message| %>

        <div id="messages" data-controller="scroll" class="">
          <%= render message %>
         
        </div>
      <% end %>
    <% else %>
      <p class="text-center my-10">No messages found.</p>
    <% end %>



 <% end %>


</div>

<%= turbo_stream_from @chat, :messages  %>
<%= turbo_frame_tag :new_message do  %> 
 <div class="flex justify-between items-center">
   <h1 class="font-bold text-4xl">Messages</h1>
   <%= link_to "New message", new_chat_message_path(@chat), class: "rounded-md px-3.5 py-2.5 bg-blue-600 hover:bg-blue-500 text-white block font-medium" %>
 </div>
<% end %>

```


so what we're doing is
we're loading up a turbo stream inside of a turbo frame which that in itself is pretty
cool uh yeah so now that we have streaming we can broadcast messages to
it which means we can Target this messages uh div right here

```

id="messages"

```


 put in a new message
whenever one is created and that's what we're going to be doing so what we're going to do is go over to the modeles
message RB and I'm going to add an after create
commit and we're going to
broadcast new message there is actually a helper built into rails which allows you to just say
broadcast instead I don't really use it though cuz it's kind of like less
intuitive I guess than just doing something like this CU this seems super easy to me just
to have like a after create so after any message is committed or created we're
going to immediately broadcast we can say is
broadcast append to we're going to Target the chat messages that's going to be the turbo
stream actually the target is going to be the ID that we're targeting so I'm

going to use the messages div because on the messages index page that's the div that has the ID of messages that's
holding all the messages and then what we're going to do is I'm going to pass in a
partial which will be messages SL message partial which is defined right
over here cool


 we're going to broadcast pass that in and that message partial it
needs the message variable 

## `app/view/messages/_messages.html.erb`
```
<div id="<%= dom_id message %>" class="w-full  sm:w-auto my-5 space-y-5">
```

to do that we can pass in the
locals section and we'll set message through
message just like this so that's all the code that you really need and I'm pretty
confident that this will work to broadcast new messages

```

class Message < ApplicationRecord
  belongs_to :chat
after_create_commit :broadcast_new_message

def broadcast_new_message
broadcast_prepend_to(chat, :messages, target: "chat-message", particial: "messages/message", locals: { message: self})
end


end

```



 but now let's
test it out 
so I'm going to come back in here make sure that we reload so that we
get that new turbo stream and let's create a new
message say I love real eight great my message
oh oh undefined method message because we're inside the message class there is
no method message feel like I've been saying message so many times that's what it's
like in rails uh so what I'm going to do is I'm passing self instead of the message
variable to reload let's try this one more
time uh go create
message and it did work it broadcasted although weirdly enough it's missing the padding that's interesting very very
interesting I'm going to inspect let's see what happens we have this div ID messages oh
but we also have a turbo frame ID messages so that's the issue there's a naming
conflict which is fine that usually that is kind of what can be an issue
sometimes so to fix this uh obviously we could just change
this ID to be something else than the turbo frame or we could change the turbo frame name I'm just going to change the div ID
because it's kind of easier I'll just call it chat Das messages which should be
unique now inside the message model we can change the target to the chat Das
messages and this should work a lot better 


## `El turbo_stream tiene que llamarse diferente a cualquier `


oh uh yeah another thing I kind
of want to do is put the newest message first which is different than iPhone
messaging of course but for this example it's kind of easier because the new message will pop up at the
top kind of like a social media sort of
feed so append will add it to the end we actually want to prepend
it prepend which means put it at the start can also go inside of this
messages index page we can order the messages so I want to make sure that the messages
are being displayed with the newest one first that's why I'm going to do the
order and set created app to
descending come back here now it'll show the newest message 


```


  <div id="chat-message" class="overflow-y-auto h-50 bg-blue-300">
    <% if @messages.any? %>
      <% @messages.order(created_at: :desc).each do |message| %>

        <div id="messages" data-controller="scroll" class="">
          <%= render message %>
         
        </div>
      <% end %>
    <% else %>
      <p class="text-center my-10">No messages found.</p>
    <% end %>



 <% end %>


</div>
```





so if we want to say
like hey someone boom We Now get the new message
that pretty cool uh I'm getting kind of tired of the blue
oh hold up L pitam said why with rails it's mandatory to reload before seeing

changes that's a good point so why like let's say in something
41:40
like react they have uh what is it called Fast reloading
41:46
built in so whenever you write your code it automatically updates on the page with
41:53
rails I mean it's a little bit more tricky you know rails is is like a
41:58
pretty big framework it doesn't use JavaScript but there is there's
42:06
actually I mean what I'm saying is it's probably easier to to hot reload JavaScript than it is for like
42:12
Ruby but there is a library that I've used called Hotwire live
42:20
reload which actually reloads the views JavaScript and
42:25
everything which gets rid of that step of reloading but for me it's not really a big
42:32
deal but this is kind of cool I would recommend this I've used it a lot before
42:37
it's a great project as you can see like he's editing he's going to edit the TN code
42:44
and it's going to immediately update like instantly as soon as he saves the text
42:52
editor so I could be using this right now you're right
42:57
but it's just not too big of a deal now why is it not built
43:03
in I don't know that it might be something that comes out in the next version of rails as you can see the
43:10
creators have been putting a lot of time into you know developing the new technologies reducing dependencies so
43:17
that might be something that they want to eventually integrate you know live
43:23
reloads it is kind of nice as devel it almost it makes it feel more game like
43:28
because you're over there in a code you put like this class then instantly it updates but in my
43:33
opinion you know it's it's not too big of a deal I'm still having a lot of fun coding like still so much fun it's just
43:40
that would be like kind of nice all right let me get back to what I was thinking I was saying that I was
43:48
getting tired of this blue color so it might be fun to just put like a random color on like a random
43:56
color a random back color that' be pretty
44:02
cool so to do that actually doing it with Tailwind is kind of tricky because
44:08
we'd have to like load all of the classes that we're going to use it's not that tricky
44:13
so let's uh let's create a helper method why don't we do that so inside of
44:19
the helpers messages helper hey Shahid said is it good to
44:27
learn Ruby on Rails in 2025 for high paying job yes dude it's definitely great to learn Ruby on Rails for high
44:34
paying job because there's a lot of companies that use rails who are looking for developers all the time and I'm I'm
44:40
sure in 2025 there's going to be even more because right now rails is getting better than ever they've been adding all
44:47
of these tools in to make it better for developing apps oh yeah L PM of
44:54
course yeah if you're asking is Ruby ons good it is even though right now if you look up rebound rails jobs you might not
45:02
find that many but you probably will for example right here brand new 110,000
45:09
that's not really that good uh I mean depending you know what country you're
45:15
living in uh look at this $100 an hour I don't like when they do a range 50 to 100 like
45:23
that's such a wide range obviously if you're going to interview you want to say like give me the 100 but then they
45:28
start like oh oh like we're looking for someone who's like why didn't you just say
45:36
that I could go off on a lot of jobs because like they're they're pretty stupid right but you guys have to be
45:41
confident in yourself you have to negotiate once the tables flip where there's not enough talented developers
45:48
which has happened many times you're going to be in the perfect place
46:00
all right Mason just said a really cool thing he said react plays and manipulate State rails is an MVC using hot wire is
46:08
a touch outside of the MVC convention you have to reload because the frame is being displayed just before the database
46:14
is or just before the data is saved to the DB I mean I would kind of say like
46:22
Hotwire is basically the V inside of MVC the view view is just front end whatever
46:28
you're going to see um it doesn't really do much on the back end like you're not
46:35
using it to like actually do your app all you're doing it is for client uh
46:41
like front end changes and you know what's crazy about it is just a couple years ago me as a developer this
46:48
probably wasn't everyone but I was thinking like wow it would be so awesome
46:54
if I could just update the page from somewhere in the back end you know like even that sounded like such a
47:01
challenge like let's say some sort of background work or some sort of background job I just want to update the
47:06
page it sounded like such a difficult task even though like you probably could
47:11
have done it with action cable or with websockets like doing a bunch of JavaScript but that just seemed like
47:19
like I didn't really know a lot about that stuff so it was such a burden just to try to do something simple but
47:25
nowadays it's easy like I wanted to have some sort of process running that automatically updates the UI you could
47:31
do that that would actually be a fun project to build we might get into that in a second
47:39
real quickly I'm going to get back to my random color I want each message to have a random color this seems kind of silly
47:47
but I think it'll help with the chat or maybe I'll do a
47:52
gradient random gradient would be better
47:58
so for that we would almost have we'd have an array of different gradients they like from Indigo
48:07
500 to Pink 500 wait so it would be an array of
48:14
arrays so something like this we have color one
48:21
or background one then I'm going to do background two green 500
48:28
do 500 then we can do background three
48:35
yellow red 500 so now we have three different colors that we could use although wait why did I do
48:42
this actually it would be easier if it was just an array of strings now really
48:47
think about it this we have one array of three
48:56
different string background colors now on the message partial I'm going to say DG gradient to
49:05
bottom right and then I could just do some Ruby interpolation use the messages helper to
49:13
get a random background or wait random color I'll just change that to random background
49:21
let's see if it works reload
49:27
uh I think we might still have the blue background let me get rid of
49:33
that see if it works uh it didn't work so I was
49:39
expecting the message helper this to work this de now let me
49:45
figure out what's not working about it so let me inspect the
49:52
element wait oh oh it's putting the whole array
49:58
okay that would make sense I forgot to sample so we need to return an array but
50:03
then we have to sample just one of them so you can do do sample uh now could be better oh look at
50:12
that it's like a rainbow craziness but this is just what I was trying to make
50:18
so now let's do a new message he what's up
50:28
check it out brand new
50:37
message it's pretty cool already right we have a real time chat obviously there are some things
50:44
that we could improve but I think this is already cool now what I was going to do is I was going to have ai kind of get
50:53
in here and start putting its opinion into the chat start chatting chatting with the people so to do that I'm going to use
51:00
anama model if you're not familiar with olama it's a very amazing
51:08
Library let me pull it up it's it allows you to use many different free
51:13
models and yeah it's completely free so you can use any of these we have a
51:19
vision model which allows you to like have an AI model that can look at images
51:24
and tell you what it is like do lots of czy stuff so you have that we have llama 3.2 which is the newest llama AI model
51:33
which llama is like the most popular open source model Lam said Indigo I'm new to reals
51:42
please do you have any resources to learn properly ruon rails I mean honestly I would say just watch my
51:47
videos go through start on one of those series and just watch it through try to follow along do some coding and trust me
51:55
you're going to learn a lot about rails cuz I try to I try to go step by step explain everything in
52:01
detail I will make some more like specific you know guides on kind of just
52:07
the overall structure of rails and the different methods and everything but for right now I would just suggest to watch
52:15
some of my project tutorials where I'm like building a project try to follow along there's also a lot of other
52:22
tutorials on YouTube but I would say you guys should watch mine because you know just support me support me with
52:28
that also we have Discord people love talking in there helping each
52:38
other all right let's see what let's see if we have Ama on our computer I'm Type AMA we do have Ama
52:45
let's do AMA list to see which models we have we have the 3.2 I'm going to start that up right
52:54
now by doing AMA St or wait is is it it's a llama run my bad
53:01
3.2 which is going to start an AI model locally on my
53:06
computer now I can talk to it here we go we have like this is this
53:11
is like a real AI bot I can talk to you not
53:18
much uh I'm G to ask how can I be more entertaining
53:29
be yourself develop your sense of humor use prop or
53:36
visuals I don't think I have any props if I had a giant ruby gem I would show
53:42
that off but I don't have one right now if anyone wants to donate one of
53:48
those find your unique
53:54
voice I feel like I already have that that you know playing games creating contests this is all really good ideas
54:00
by the way all right so now you guys can see that I have an AI model running on
54:06
my computer says Mason has Discord hey
54:13
thank you Mason for shutting me out and you use codium in vs code
54:18
interesting I don't know if I've hearded codium all right so what we're going to
54:24
do is we have that long model running I'm going to get the olama Gem if you
54:30
look up AMA Ruby you will find that someone has created theama ruby gem
54:36
which allows you to easily interact with AMA inside your rail app which is
54:42
beautiful it's really it's crazy how how much easier it
54:47
is to get into AI development right now like right now is the perfect time you guys you should not wait any longer jump
54:53
right into it build an AI app cuz it's the time it's only going to get
54:58
better we now have theama gem I'm going to bundle it's going to add the
55:05
dependencies and everything we can get back in
55:11
here so now we do have Ama which means we can do some code like this to
55:16
actually use the model so what I'll probably want to have happen is whenever you create a new message we can send
55:23
that to the AI model and then the AI model can kind of give bits response and
55:28
return something so to do that we'll have a background job so I'm going to create my first background job with
55:35
rails Z and solid Q we'll be able to make sure that this
55:40
works oh you watching the video about the e-commerce project thank you I'm so
55:46
glad that I could help and I want to make more series like that uh yeah it's
55:51
just I got to get myself back into the momentum
55:56
you know to record these videos but going on live I think this is perfect right now it's been so much fun to connect with you guys
56:03
personally that like it just inspires me to keep going it shows me how much impact I've already
56:09
made it's awesome I'm definitely excited about the future all right so what we're doing now
56:15
is we need a job to process the AI so let's just call it AI response job like
56:22
that AI response we now have this new job and I'll start the server
56:30
again I'm going to go into the code and let's go over to the apps or the app
56:36
folder and the jobs folder and we now have this AI response job just like this
56:41
the only thing is the AI is NOT capitalized just because of Ruby but uh let's not get hung up on that so inside
56:47
of perform we're expecting these args why don't we just pass in the message
56:53
ID and then we can pull this up here you can set a variable equal to message find
57:00
for the message ID this doesn't have to be an instance variable either and then what we can do is
57:07
basically just feed this message right into Ai and ask for ai's response whatever it wants to whatever it wants
57:14
to say so I'm going to go over here grab the example from this olama GitHub by
57:20
the way if you guys want to do AI development check this out right now AMA AI Ruby Jam
57:27
ama.com you can choose any of these models and immediately start using it
57:32
inside of your ra tap you can code the next AI you know Ultra viral products or
57:38
even just build something that helps you personally yeah AMA is amazing that's
57:45
where that's what I like nowadays that's where it's at all right let's put our chat
57:52
back I'm going to drop in this code right here
57:58
so we're going to be able to add in the llama's opinion so we don't need the require because we in rails if you add
58:05
the gem it automatically requires the name so we don't need to do that all we
58:12
need is to create the client which is going to be your local address and then you get the response which is whatever
58:19
is going to come back from this prompt so for the prompt that's where we' start engineering uh but let's go into the
58:25
model change this llama 2 to llama
58:30
3.2 right that's the one that we're running over here llama
58:36
3.2 and then we could put the prompt please respond to
58:43
this chat message with your
58:49
opinions and yeah I'll just stick in chat message which actually you can't
58:55
use single quotes and interpolate we need to switch this to double quotes now
59:00
we can properly interpolate so we canay the message. body now we're going to get
59:05
this result back which result is going to be an array it's like this weird format so
59:12
this is what it actually is it's an array of objects so we have to do is go through and grab the response off each
59:18
of them you can say result
59:23
dot we can map it
59:29
I think you could basically say this result map and response this is a built-in kind of high level Ruby method
59:37
just allows you to do a block without actually writing a block you can pass that in and then at the very end we
59:44
could join it with space because usually there would be a space between each
59:51
result I think at least maybe maybe it's not we can do that for now and what we'd do
59:58
is we'd actually create a new message so we'd say message.
1:00:04
create the body is going to be this result why don't I just call
1:00:10
this like AI response AI response equals
1:00:17
this and we're going to create a message and the from user is going to be the AI model which
1:00:23
is which is llama 3.2 we can just print that there and let's take a look at how this
1:00:29
works now we now have ai plugged into our real time
1:00:36
chat say hey what's up on
1:00:43
Indigo I can't even really tell if it's working oops oh wait of course it's not working
1:00:50
we never called the background job that's funny so we coded this but
1:00:56
to make this actually run whenever we create a message we have to go to the controllers messages controller and then
1:01:04
right after we save the message in the create we can call this so the response
1:01:09
job perform later and then we'll pass in the
1:01:15
message cool cool now we're going to try this again just going to say
1:01:23
something hello AI
1:01:29
this is our new message and I wait for response I don't see
1:01:36
anything let me make sure oh look whenever you see something like this
1:01:41
that's an error so something went wrong said
1:01:50
oh I think we passed in the wrong thing we're supposed to pass in the message ID
1:01:56
messages controller what did I pass in oh I just passed in the message by itself it say. ID to pass in the correct
1:02:05
thing otherwise it would break you can't pass in a like a model into a background job directly
1:02:26
a what's good bro you're one of my most uh
1:02:32
engaged subscribers I appreciate you coming to the coming to the
1:02:38
live I'm not sure why didn't the AI respond to
1:02:44
me there's another error it's saying undefined method
1:02:50
response for an instance of hash oh it's a in the AI response job I guess
1:02:57
you can't do map like this because it's a symbol but because it's Json you need
1:03:02
to do a string instead we have to map it with the block
1:03:09
directly so going to get the r
1:03:16
results then join that Mason Roberts smiley
1:03:22
face oh Swiss said llama behaves like Chachi peti and it's free exactly llama is basically a free
1:03:30
version of chatu BT that you can use the model you can train it so you can like
1:03:35
fine-tune it have it do specific things and it's completely free I recommend you
1:03:40
use AMA because it makes it even easier if you've ever done AI development with python you know how
1:03:47
terrible that is like tensor flows and like weights and doing all that crazy stuff with
1:03:53
AMA it's literally just this
1:03:59
whoops all you have to do is you install the Llama first then you run the
1:04:04
model and they even give you the command like so you can go on the website find a model like let's say you want the vision
1:04:11
one all you have to do is copy the command here drop it in and it'll install the
1:04:17
model run it and everything you said Zuck rocks
1:04:26
I don't even know what that means are you talking about Mark Zuckerberg I mean yeah if he did llama I
1:04:33
mean that's I guess that's cool but he also is the guy who made react or he's not the guy he's like the guy who paid
1:04:40
the guy to make react undefined method response for an
1:04:46
instance of hash dang
1:04:54
it to right here look the method is right here
1:05:06
response it is cool uh it does take a little bit of debugging let me just straight up go
1:05:12
into the rails console and first of all run the
1:05:17
client now we have an noama client and
1:05:23
then I'm just going to do my own thing here check if it's working
1:05:31
properly get the result all right this is what the result looks like so if I do map on
1:05:37
this and try to get the
1:05:43
response oh look it did work and then we can just say do join and everything is perfect so that's all we needed to
1:05:51
do I come in here like this we should be
1:06:06
good all right let's get our chats back actually said you really hate react
1:06:12
h no I mean I don't hate it I guess the only reason I do hate it
1:06:20
is I hate it I guess I've just worked at some jobs where they did react and I it
1:06:25
was like wow this is terrible I'm sure there's companies who are doing the react nice and tidy nice
1:06:31
and good but there's also a lot of companies where it's just messy and I would rather
1:06:36
a messy monolith than a messy react
1:06:45
app but I mean I like maybe I need to use it more but I don't know I just I would rather use rails like I can't see
1:06:52
a future where I become a rail where I become a reactor guy just not in my future I think I'm
1:06:59
always going to be doing HTML wait real quick Maro said your
1:07:06
videos are always amazing dude thanks for all your work thank you bro that means a lot I try to make the best
1:07:11
videos I can but I know I still have so many more that I want to do but I'm glad
1:07:16
I was able to to like do those those big Ideas each one of my videos just a big
1:07:22
idea Swift said weird the why is the why do
1:07:31
use chaty BT got why why use chpd which is paid
1:07:36
instead of using AMA well a lot of people don't know about AMA so a lot of it's just
1:07:43
marketing people more people know about chat gbt so they're going to sign up use a paid model even if they could do like
1:07:50
a little bit of work and there's a lot of free G too like there's free apps that have AI all
1:07:56
setup for example Jan AI although I think it's
1:08:03
free yeah free and open source you guys should probably check this out if you're interested in like a
1:08:10
GUI for AI so you have all this different like settings you don't have to know how to code you can configure
1:08:15
Everything download models has all of this
1:08:21
stuff I probably need to figure out how to use this too
1:08:26
uh yeah there you go that's enough free promo although it's open source so you're not making
1:08:34
money okay get out of here I'm just confused where my AI model is because I wanted to
1:08:41
talk to my AI let me just try it one more time where are you
1:08:47
AI create let's check the
1:08:53
console doing something
1:09:02
thing can't tell right here it looks like it maybe
1:09:09
like did it it completed but I don't see the message which is
1:09:17
weird what's supposed to happen is supposed to at the end it's supposed to create the
1:09:24
message let me try to go in the console and manually do this do
1:09:31
realc AI response job per later and then pass in the
1:09:38
message last ID so this is what's happening it's actually holding up the
1:09:45
console but then there was a roll back like huh like
1:09:53
what so what's the message last it's the AI so there was no new there
1:09:58
was no new message that
1:10:05
happened now what happens if instead of doing perform later I say perform
1:10:11
now oh this is the it works you know what guys I totally
1:10:18
forgot so with solid Q you still have to kind of run a
1:10:24
commands but but binev should have run that for see it's it's going to use the Pro File Dev so if I go over to Pro File
1:10:31
Dev it's doing the web and the CSS but it's not doing the background
1:10:36
jobs can't believe that so what that means is if you want
1:10:43
your background jobs to work you have to add that manually which I mean this isn't a big
1:10:50
deal per se uh let me figure out how to do
1:10:57
it so there's like right here just bin SL jobs that's what we have to
1:11:06
do get an error oh that's so weird now we get like
1:11:12
this whole database eror so I wonder is RA
1:11:18
broken did they not actually take the time to do this make that solid que
1:11:26
actually works if I come over here and do B SL
1:11:31
jobs you just get this whole error it doesn't exist all right so I
1:11:37
remember I got this and I ran real stb prepare and it did fix the
1:11:42
error it looks like all that did is create the test database yeah no that still doesn't
1:11:50
work so maybe I'm not supposed to run that command
1:11:59
let's see what happens uh a said that's true react gets messy very fast the
1:12:04
quality of devs over the time is also very less these days yeah that's what I would think too there's just a lot of
1:12:11
people doing react because you know that's just what they know but I feel like the coding
1:12:17
principles are just different like me I I like to do the best coding principles I like to refactor improve make my code
1:12:23
the best that it possibly can but at the same time I like getting stuff done fast so I'm not going to
1:12:30
spend like all day on one feature oh actually said did they build
1:12:35
a q feature from scratch I'm pretty sure they did or maybe they took inspiration from other
1:12:41
libraries but yeah now you have built-in queuing so no sidekick they have a built-in queuing they have buil-in
1:12:47
cables they have builtin caching so historically like before you
1:12:52
would have to have redis for all of those redus for caching red is for Action cables red is for background jobs
1:12:58
but now it's totally replaced in the new version of rails but for some reason it's not
1:13:05
working for me so it looks like maybe they didn't
1:13:10
run the command when it generated the app CU this stuff's built in they're like maybe they forgot to run
1:13:19
this I don't know it still looks really similar
1:13:28
migrate repair wait what happened to the
1:13:34
production it looks like it might have
1:13:41
added production I don't think there's actually I think it's still there because look now added two
1:13:47
things me get rid of
1:13:53
that actually say yes sidekick was nice it was nice but I
1:13:58
didn't like how you had to like you have to usually pay for the redus especially on Heroku obviously when you're doing
1:14:05
your own server you could still have reddis but I like getting red
1:14:11
dependencies this is weird so let me just quickly check out the
1:14:21
issues I'm just trying to figure out why it doesn't work in development
1:14:50
um oh what
1:14:57
running solid Cable in a separate database is recommended but it's also possible to use a single
1:15:10
database all right BRB all right yeah get it I'm
1:15:16
honestly getting a little bit tired how we've been on live for an hour 15 minutes that's a great accomplishment
1:15:21
because I didn't know how long I would be able to be on like I just want to push myself out of
1:15:27
my comfort zone do this more connect with you guys just kind of like force
1:15:33
myself to make more videos and focus but I also feel like I kind of
1:15:38
want to drink right now like little bit parched maybe I'll make some
1:15:45
coffee I think I saw somewhere around that you have to comment out this connects
1:15:50
to for it to work locally which I think that would just basically mean that the
1:15:56
background jobs aren't going to even run locally which is
1:16:01
silly oh wait a second I just had a
1:16:09
realization so in the config database look we're configuring stuff for for
1:16:15
production but in development they never configure the
1:16:22
stuff so what does that mean that means that solid Q solid cable all
1:16:28
that stuff doesn't work out of the box in
1:16:36
development that's not really
1:16:41
good and like why didn't why why did they do this think about it why didn't
1:16:47
they you know do this why didn't they why didn't they make this the default instead of the production
1:16:56
I would love to know these
1:17:04
things Ruby on
1:17:12
Rails going to look it up solit does not work in development rails eight that's
1:17:19
my biggest takeaway right now
1:17:42
I don't know why there's there's not like more information on reals 8 release notes
1:17:49
let's go through here let's take a look um
1:17:57
look for solid there's not even anything on
1:18:08
solid look that's cool they gave credit to the person who created
1:18:15
it I was just thinking it would be cool to be the guy who well like let's say we made an AI kind of model thing like AMA
1:18:24
that runs with Ruby and we could call it solid AI get that added to the next
1:18:29
version of rails that'd be pretty fun so solid cash gets rid of redis or
1:18:37
mcash solid q and run as a puma plugin which is
1:18:44
default on a single server installation oh so somewhere around here there's a
1:18:50
puma thing puma. RB oh look at that and they have a
1:18:55
plugin for solid q but apparently you need an environment
1:19:02
variable which is set inside of the deploy
1:19:09
yml and I run this can I do it locally too solid q and Puma
1:19:16
true uh been will this make my solidq work
1:19:23
oh there was a large L error saying
1:19:28
that it doesn't have relations a this is
1:19:35
annoying so solid Q does not work in development that makes me mad but I mean
1:19:43
okay I want to talk to dhh if dhh is in the chat please let me know please let me know why that doesn't
1:19:50
work so so now we have to think if we're if we're developing locally how do we
1:19:57
test our code it's
1:20:03
confusing all right but for now to get over
1:20:09
this and go into development comment out the thing just like we said oh wait was that even in
1:20:20
here guess I wasn't in here that was that wasn't in development that was in production
1:20:25
so commenting out that wouldn't do
1:20:37
anything she so how do we get it to
1:20:45
work it's kind of a
1:20:53
blocker oh to develop all
1:21:13
you using solu in development with Docker and on Heroku
1:21:21
sheesh oh right here finally the command I was looking
1:21:27
for which for some reason is not on the
1:21:33
GitHub Mason said push to render
1:21:39
possibly think this it'll work that was just really throwing me for Loop so
1:21:45
apparently we have to start the server then go to another
1:21:51
Tab and do the solid C and then we get the error you know what cuz I was trying
1:21:57
to do bin SL jobs and it wasn't working either so apparently what's happening is
1:22:03
it doesn't know about the database table
1:22:10
thing this guy I mean shout out to you but you didn't even talk about it what we really need to do
1:22:18
is how to use dollar Q locally development
1:22:25
I'm sorry guys wait Mason robber said run in prod on local yeah we but why would we that gets
1:22:33
rid of the whole concept of development if you're coding your app on
1:22:39
a production server or like on a server guys we need to figure this out
1:22:45
because hear me out hear me out the new version of rails just came out that's supposed to do all this amazing stuff
1:22:52
but you can't even use the queuing system locally doesn't make
1:22:58
any sense yeah I think I need some more coffee
1:23:04
guys I'm going to go I'm going to go put on pot of coffee I'll be right back and we're going to do some more
1:23:12
coating just give me one second I need to I need to relax a little bit I'm really excited to keep doing more
1:23:18
coating with reals eight get some coffee GNA be awesome
1:23:53
for
1:24:23
e
1:24:53
e
1:25:23
e e
1:26:18
right I'm back everybody
1:26:24
thank you yeah exactly I just needed that coffee this is a lot of stuff to
1:26:30
think about at once so right here I think this GitHub
1:26:35
issue is probably the best one that we can look at which kind of explains what I'm going through right
1:26:42
now oh swis said maybe the metrics will be huge with AMA right yeah I don't know how that
1:26:49
would work AMA is going to need a certain amount of gigabytes to run anyways
1:26:54
but we could look into that I'm going to quickly look through this issue see what this guy is talking
1:27:02
about it says solid Q used to used migrations on a single database which
1:27:07
was nice if you wanted to have everything in the same database and development now solid Q uses schemas
1:27:13
which is nice since it does not clutter a brand new R app with migrations the schemas are for separate databases which
1:27:19
makes sense for production it would be nice to document Why by the way exactly
1:27:25
I want to know why better isolation or performance I understand that the library is more intended for production
1:27:31
as explained by Rosa so they're saying solid Q all that stuff is better for
1:27:38
production but as a developer you have to develop you don't just
1:27:44
produce so where's the solution for developers let's figure that out
1:27:55
clears at the Q schema I can load the schema with DB perir however I do have to run
1:28:04
migrations we check it out
1:28:10
so uh this person this developer used the primary and then the solid Q setup
1:28:16
so they were able to configure it locally the same way as they did in production but they're saying that there
1:28:22
was issues
1:28:32
for me it didn't work automatically because I'm using active record schema format equals
1:28:44
SQL okay but guys if there was if there was these if there was this major problem why would they choose to include
1:28:51
it into the major version of rails that's kind of worrisome he tried to attack dhh I don't
1:28:58
know if he ever saw this I kind of want to message dhh right
1:29:04
now just to see what his thoughts are ear he's probably getting a lot of messages because this is a big deal
1:29:11
releasing a new version of your
1:29:22
framework but if if we do want to get this to work in development we can probably try to set it up just like it's
1:29:28
doing in production maybe it'll work but look dhh commented I've had
1:29:34
I've added this point about other environments and the importance of matching the configuration names for the database here so let's go take a look at
1:29:45
that so inside of the read me he says calling solid C install will
1:29:51
automatically add this to the production RB so no added additional configuration
1:29:57
is needed although you need to make sure that use the Q name in the database yeah okay I already know that if you want to
1:30:04
use solid Q in a different environment like staging or even development you have to manually add that connects to
1:30:10
line in the respective environment file okay there we go I guess I just didn't see
1:30:15
this and as always make sure that the name you're using for the database in the database yml matches the one you use
1:30:21
in the connects 2 right so did kind of explain it it was just like way inside of all this text
1:30:29
let's try to figure out where it was right here the problem is like it starts off
1:30:35
with something else or something else I kind of I guess it is kind of the same I just
1:30:41
didn't read it it's hard to see this but apparently if you if you want to use see
1:30:47
this should have been highlighted like one of these if you want to use it in a different
1:30:53
environment like development you have to manually set it up just kind of a
1:30:58
pain apparently that's what is happening so let's just go ahead and
1:31:04
manually set it up so I'm going to go to production we're going to copy this line right here go back into
1:31:13
development I think that's all you need or should we also do the Q adapter
1:31:18
we probably should
1:31:24
so basically add these two lines to development RB we now have it using solid Q for
1:31:32
development we can also go to the config database. yml and we need to uh
1:31:38
configure the database differently and we're basically just going to take the
1:31:43
code from the production block down here so what we're going to do is we're going to separate our regular database into a
1:31:52
primary name and then we'll have a couple different ones for caching queuing cable I'm just
1:31:59
going to copy all of this paste it right here and then we can
1:32:04
work on like changing this from production to development so actually it would be as
1:32:11
simple as doing find
1:32:16
all replacing production to development oh and of course right here
1:32:22
too now for
1:32:27
database password because we're in development I don't even think you need
1:32:32
a username or password we just delete that and this is the setup which
1:32:39
hopefully we'll get the queuing to work properly let's
1:32:47
see I'm going to restart with Ben /dev and let's go back to our chat
1:32:55
app oh it looks like so we have to create the
1:33:00
databases for those different things like the queueing caching cable all that stuff but now we should be set up so if
1:33:09
I was to create a new message hello AI model I'm expecting
1:33:16
that my llama model is going to respond to this create the message oh we get that
1:33:23
same error that's annoying so the relation does not
1:33:30
exist for the solid Q
1:33:35
jobs so I'm guessing we have to do some sort of
1:33:40
trick even
1:33:50
know see let's see what it looks like in the DB whoa so that's weird we now have a
1:33:56
couple different schemas schema.
1:34:02
RB and we also have q schema cable schema or cach
1:34:09
schema okay and you know what's so weird about
1:34:16
this is It's using 7.1 instead of
1:34:22
eight the active record record
1:34:27
schema it's weird I almost want to update it but I
1:34:33
don't know if that'll affect anything all right but here we have the solid Q jobs right for some reason it's
1:34:42
saying it can't find that so I feel like we have to run some we have to run some sort of migrate
1:34:50
command see if we can find that
1:34:59
great oh maybe we just have to migrate toas
1:35:12
migrate let's see I'm G to try and do another
1:35:19
message you get the same error
1:35:26
so maybe we can try to do bin slash jobs
1:35:32
now nope so I'm just seeing this this weird
1:35:39
error so I'm going to take that I'm going to go over to issues and then just paste this
1:35:48
in see so this was the error one week ago this is that I saw because I had the
1:35:55
same error that I had to fix for myself and look I was able to fix it by running rails DB
1:36:02
prepar which is weird because I already did this a couple times but maybe that will
1:36:08
work then I'll restart the server just to be safe please please work because this is
1:36:15
kind of frustrating all right let's reload
1:36:23
hello solid cube no solid cube he doesn't like me
1:36:31
just gets the error does not
1:36:36
exist why is that
1:36:46
happening oh whoops I didn't even see your message in the chat DB reset or
1:36:52
prepare yeah I Tri it it's just kind of frustrating so
1:37:00
apparently that's better for production okay let's just say let's just leave it like that it's better for
1:37:07
production so in that case what do you do for development I'm going to go back let's
1:37:13
delete the solid Q stuff for development because I don't even want to mess with that anymore just frustrating that's not what
1:37:20
they wanted to do and okay this is what it this is what you get out
1:37:26
of the box in rails 8 which is a little bit
1:37:33
frustrating so background jobs aren't working let's say that I do want to add
1:37:40
a back let's say that I want to make my background jobs work we need to add some sort of backend
1:37:46
background job processor we're going to do sidekick
1:37:56
sidekick gem apparently this is going to be what
1:38:04
we do for development but then when we deploy where we don't need to worry about having redus in
1:38:09
production that's whatever oh you know what I should have done I should have put the sidekick in the development
1:38:15
section I could do that manually let's go over to the gem file
1:38:22
and I want to make sure that the sidekick gem does not get loaded in
1:38:27
production it's I'm going to put it inside of the development section so now Sidekick is going to be kind of like a
1:38:33
development tool cool and then what we'll do
1:38:40
is to start up sidekick there is a command we could
1:38:46
just look in here
1:38:53
I mean there should be a command somewhere around
1:39:00
here bundle exact sidekick yeah that's really all it is so what we do is we'll
1:39:05
go over to the proc file and we can have a worker which will run this command
1:39:13
bundle exact sidekick that should actually start sidekick the other thing is we have to
1:39:20
set like the adapter to sidekick so let me just look up sidekick
1:39:25
rails sidekick re rails I just want to look up a quick blog post these are
1:39:30
always helpful because look at this they give you the perfect code just what I was looking for I go
1:39:37
over to development RB and add in the Q adapter set it's a sidekick and we
1:39:44
should be good if we do bdev hopefully now we have working
1:39:49
background jobs although we just got an error uh the red server is not starting
1:39:55
so obviously if you're using sidekick you need to have reddis installed to install
1:40:01
reddis on you buntu at least you essentially would have to run
1:40:08
something like this like pseudo app install reddis maybe get a couple of dependencies and then enable the reddis
1:40:15
server now since you're on WSL I don't think you can even do system CTL
1:40:21
processes so instead I just usually do like I have a startup
1:40:31
command I C this what I'm doing is I'm starting the service for the Redd
1:40:39
server now we have reddis online and if we were to do reddis CLI do a ping we
1:40:45
get a pong which means our Redd server is listening and we can use reddis for all of those good
1:40:52
things okay I gota let my dog out the
1:40:58
room on also my coffee's done so I'm going to
1:41:05
I'm going to pour up a cup of coffee and we're going to be ready to
1:41:22
Cod e
1:42:03
I got some fresh coffee and a nice little cute
1:42:11
cup we're going to be back we're back we're ready I got the new energy
1:42:19
caffine right so now that we have sidekick we can
1:42:25
finally test out our chat hopefully there's no issues
1:42:33
uh it's
1:42:40
weird for some reason it's trying to use active storage
1:42:46
blobs just random but I wonder if sidekick stores something in active storage now
1:42:54
that's weird but we can uh fix the error by running the Ra's active storage and
1:43:00
install commands now we do have the migrations for active storage and then we can migrate
1:43:09
that restart the server hopefully no errors looks like we're good and then
1:43:15
it's also running the sidekick server for background jobs so now we can reload and hopefully
1:43:21
I can finally talk to llama say hey
1:43:27
llama put my name in there create the message I'm still kind of scared so I'm
1:43:33
going to look at the logs check for errors
1:43:43
uh uh it looks like it
1:43:50
completed index yeah it looks like nothing really happens which is it's
1:43:57
weird so again I'm going to go into the rails console and I will manually run
1:44:02
that background jump with the realc and I'm going do an AI response
1:44:09
job perform later with the message. last.
1:44:14
ID so you can see what happens is it in cues the job but I'm thinking that it doesn't
1:44:21
actually run maybe you have to have the server
1:44:27
starting yeah of course because you need the sidekick server running hold up let me break these up
1:44:32
into separate windows so you need to have your server running to accept the requests but then we can test it out by
1:44:40
doing this call right here and we'll be able to see the logs on the left
1:44:45
side it looks like it ened it and then it performed it but there wasn't really
1:44:52
any other response I'm going to do a Reload and I'm going
1:44:57
to check the message that last and it's from me but it was supposed to create a message from llama
1:45:04
if we look in the code the AI response job this is what was supposed to happen
1:45:09
it never actually happens which is
1:45:15
weird it's like the sidekick server isn't actually working right now either
1:45:24
but if I do perform now it's obviously going to
1:45:30
work we do message that last oh we do reload message that
1:45:39
last the last message was still from me so that is kind of interesting it
1:45:46
looks like we get a response but the message never saves why would it never it never saved
1:45:53
cuz we never passed the chat ID which
1:46:02
yeah it's kind of funny I'm just
1:46:07
realizing wait what if what if solq did work but it was just that the job wasn't
1:46:16
working I don't really know I can't remember at this point oh wait you know no it didn't work
1:46:21
because look at this error this is what was happening with solid Q we were facing this weird migration error so now
1:46:27
we don't face the error but there was still kind of a bug in the code because we don't want to create it off the
1:46:33
message we want to create it off the chat so let's set the chat equal to the
1:46:38
message. chat because obviously the the AI message should happen in the same chat but down here we can
1:46:46
say the messages we're going to create them off of that chat instance
1:46:53
all right this will work way
1:47:00
better so let's uh get these two windows let's try to have a nice
1:47:08
chat say hey see what
1:47:16
happens oh again it looks like it performed it but it didn't actually create the message
1:47:27
wait no right here it did do the message it just never broadcasted
1:47:36
it oh I wonder if the
1:47:42
broadcasting doesn't work although wait that doesn't make sense because it broadcasts the new
1:47:50
message say new message create it's right here so broadcasting from the
1:47:55
background job should work also but for whatever
1:48:03
reason it doesn't right
1:48:09
now why is
1:48:17
that but here's AI from llama 3.2
1:48:23
Mason Robert said you never saved to DB just called the job yeah that's what I was realizing
1:48:30
actually I was so down here let me zoom in on the
1:48:36
code so I actually was calling create but it was off the message so because
1:48:42
the parent chat was never there it was failing so that was kind of confusing
1:48:47
but now it is working but it's not broadcasting so that's kind of the weird part
1:48:53
if You' think when you create a new message it's supposed to run this after create commit it's supposed to do the
1:48:59
broadcast for some reason it's not happening you know what we can do is we
1:49:05
can manually let's set let's set the message to a variable and then call that me that
1:49:11
method broadcast new message re-trigger it and
1:49:18
hopefully at least it does descend now
1:49:24
say hi looks like it just tried to do
1:49:30
it turbo stream channel is
1:49:36
streaming Mason Robert says does the job save it uh yes down here I'm creating so now
1:49:44
it should be working we can even test it because if we go into the rails console
1:49:57
get into that app
1:50:03
oops you just do like message count we have 23 messages the last one wasn't for
1:50:10
me it was from AMA which means this did work but now broadcasting it to the page
1:50:16
isn't working just like whoa okay why would that happen
1:50:26
this seems way too zoomed in for me guess it's
1:50:38
fine I'm just so confused right now but if we did let's
1:50:43
say uh how about we create a new
1:50:50
message message create chat is going to be the chat the last
1:50:56
the body is just going to be what's up from
1:51:02
console from us console user right now we have a new
1:51:09
message actually creating that right here should have broadcasted it to the
1:51:18
page but it's not working which is leading me to think H why does it not
1:51:30
work do another message see it's literally saying
1:51:36
broadcasting to this but it's not showing
1:51:43
up let me see if we go to views messages Index this is kind of where we have the
1:51:48
code set up I have a turbo stream inside of this Turbo FR I I do kind of wonder if that is a
1:52:02
problem so we could take that out and we could just put that on the chat's show outside of the turbo frame and
1:52:10
maybe that will be a little bit safer let's see let's see what happens
1:52:17
with that setup so if we reload
1:52:26
raate fun my message I'm
1:52:31
broadcasting nothing happens all right let's try to broadcast manually to that one
1:52:37
thing let's say chat equals chat. last right I'm going to check the
1:52:43
messages count 26 messages that sounds like the correct amount of messages so
1:52:49
what I'll do now is I'll broadcast if I say broadcast replace
1:52:55
to now I'm going to Target the chat messages oh well that's the stream that
1:53:02
I'm targeting the target for the like the ID that we're going to update is
1:53:08
going to be the chat down messages and then I'll just pass in this
1:53:13
HTML say hello worlds so what I'm expecting is when I run this it will
1:53:18
replace this whole chat with this simple text hello world
1:53:24
that's what should happen obviously nothing happened that's where the error is kind
1:53:30
of coming in and I'm pretty sure it's because when you do a
1:53:36
broadcast I think it it's like kind of uses action cable so it depends
1:53:42
on reddis and like background jobs although we have the background jobs working obviously it's saving so it's
1:53:51
running I'm just wondering if my action cable setup is not correct obviously
1:53:57
this isn't working I'm trying to broadcast directly there it's not it's not doing
1:54:02
it I wonder I've also had issues with like Dom
1:54:08
ID action view identifier
1:54:14
ID so I can't I don't know if like it uses domom ID behind the scenes I think
1:54:19
it does obviously that didn't even help we could try to wrap it directly with
1:54:27
doid but it still didn't do
1:54:40
anything broadcasting to this messages chat
1:54:47
one right how about if we do Dom ID here thatat
1:54:54
messages and then we reload we do our same code using doid
1:55:01
no it still doesn't work wow what is that strategy okay it is one
1:55:08
so it's it's right wait hold up hold
1:55:16
up I just noticed something the URL is different on the right side we are
1:55:21
looking at the messages page which actually wouldn't have the turbo stream
1:55:26
anymore so that could have affected what was showing
1:55:31
up try again still this should have updated the page
1:55:45
not messages I wonder if I can even Target something on this chat show
1:55:54
I'm going to put this ID which I will try to use to update
1:56:02
something instead of the chat Das messages as the target we'll put the custom Target
1:56:08
ID yeah it's not doing
1:56:16
it action cable
1:56:42
so just wonder if I'm missing something like they took something out for Action
1:56:50
cable oh I could also inspect the JavaScript console see if there's
1:56:55
errors I don't see any it's like it was able to connect
1:57:03
to the web socket right right here cable that was
1:57:12
good we have this whole turbo cable thing turbo stream source so I just need
1:57:17
to make sure I need to verify this that turbo streaming even works is right now
1:57:22
looks like it's not even working in this app I'm going to do a turbo stream from
1:57:29
Indigo just a solid thing like that uh for the ID custom Target ID okay
1:57:35
fine I'll set an ID on this header too header Dash message now we have two
1:57:42
different things that we can try to Target and get it to update the page with's reload this and I'm going to come
1:57:50
over here into the console I'll actually reload the window just to be
1:57:56
safe now to Target or to
1:58:02
broadcast I think you can just broadcast
1:58:15
directly we can include this oh yeah look at that now we can do the
1:58:20
broadcast update too directly without any model all right so I'll try to broadcast
1:58:28
to the Indigo stream I'll Target one of these
1:58:37
elements probably the header message so instead of saying like hello YouTube it would say whatever my message
1:58:45
is now we can pass in HTML just say hey
1:58:52
pressing enter it looks like undefine local variable or method model
1:58:57
name okay so I'll quickly just to find a model name so what's happening is this
1:59:04
uh module that I included it's expecting methods that are usually defined on Rails models but I'm just going to hack
1:59:12
this to make it work my model name just going to be
1:59:17
Indigo that's how you do a oneliner at least I think
1:59:23
so try it again it says undefined method element for an instance of
1:59:28
string oh look so that's the code they're trying to do model name do
1:59:34
element to sim so to get this to work we'd have to
1:59:41
actually do kind of like a painful thing we can do open st.
1:59:47
new element
1:59:56
all right that should actually work I don't know why it's right oh I'm
2:00:01
missing a parenthesis possibly no uninitialized
2:00:09
constant open struct how do I get open
2:00:20
struct I know that's like a built-in thing require
2:00:28
UCT there we go let's do that hey so I was able to
2:00:35
hack my way into broadcasting I don't know I mean that was cool I guess that
2:00:43
was cool to kind of learn that but now it's still not even working
2:00:52
but I know that there's two methods there's broadcast and there's also broadcast later so you can do
2:01:03
like yeah see they have all the lers instead of we could say broadcast
2:01:10
update later which means it should broadcast
2:01:15
it like we get an error
2:01:23
appreciate you guys for showing [Music]
2:01:33
up uh oh it looks like the bars are back we're back guys but still I don't know
2:01:40
what do you guys think this is frustrating that it's not
2:01:45
working I don't want this to be a bummer stream I want I want it to be awesome
2:01:52
it looks like for whatever reason it's not
2:01:57
working you know what I'm just gonna try to do a little bit of research oh Mason
2:02:03
you rock bro thank you thank you bro hey if anybody else here has used rails 8
2:02:08
please give me like your opinion if you were able to get it to work with background jobs and
2:02:14
stuff please that would help me out a lot also guys that app that we did was
2:02:19
was using postgress and like you said remember we said like we weren't sure I wonder with if we used
2:02:26
my SQL or not my squel if we used sqlite right sqlite is like the really basic
2:02:33
one I wonder if it would work maybe it's just a postgress thing
2:02:39
that it's like a little bit more tricky I don't know we could always spin up a new
2:02:44
app problems is as problems suck yep I hate problems
2:02:52
that's why like when you you want to use something I can even relate to a new developer someone who's trying to learn
2:02:58
rails but then they have to encounter all of these problems it's like man why
2:03:04
couldn't it just be easier that's why a lot of people might even like you know JavaScript framework
2:03:10
like react because as long as you can learn how to code it there's not really too many
2:03:16
errors like setting it up basically every computer can write react code
2:03:21
I think it just like as long as you have mpm but there probably there's equal problems everywhere
2:03:29
right so what I want to look up real quick just do a little bit of research
2:03:35
onto action cable broadcasting in rails 8
2:03:42
development because please somebody tell me how to do
2:03:47
it so fly.io talked about it database back to
2:03:53
action cable websocket broadcasting okay there can be
2:04:00
limitations postgress has a default maximum payload size of 8,000 bytes which could be a problem for an
2:04:07
application trying to push a large HTML payload over the wire but rails 8 ships with turbo8 page
2:04:15
morphs which makes it a little bit easier
2:04:22
8,000
2:04:28
bytes that's not very promising because that's what I was just saying guys imagine if we had like an
2:04:34
app that it was running all this code on a background job and then it was updating the page like let's say almost
2:04:41
like a stock market you could have an AI generated stock market that's just like spitting out numbers constantly updating
2:04:46
the page but of like you don't have to do it all at once in one call that's
2:04:52
never usually a good idea although it might be a fun idea because it's better for the developer you know instead as
2:04:58
smaller calls we could always break it down yo Mason Roberts I appreciate you
2:05:04
so much for coming out to the stream on your day off hanging out with me even though a lot of it was just you know
2:05:10
running into issues but that's what happens guys do you think I should call out dhh on
2:05:18
Twitter everybody's talking about rails eight8 right now wait this is probably going to break
2:05:24
my internet connection all right I'm going to do a
2:05:30
tweet nice tweet
2:05:36
uh anyone know how to get
2:05:42
uh background jobs
2:05:48
and action table actually just Hotwire
2:05:54
broadcast working a reals a
2:06:14
app Jo mod hey bro hey welcome to the stream I think I've seen you around on
2:06:20
my channel oh you said for development
2:06:26
whoops well yeah they're going to think oh like here's how to do it you're right wait I have to I have to
2:06:33
upgrade to edit my posts on Twitter guys I'm a little bit smarter
2:06:39
than that I can just delete it no upgrade here we go free
2:06:47
account does anyone know how to get background jobs in Hotwire broadcast where working the real a app in the
2:06:57
development environment seems like it's
2:07:04
configured seems like the solid gems are configured for production
2:07:13
only and development doesn't
2:07:18
work that's a pretty strong statement right I just call it dhh too so if does anyone
2:07:26
I'll be like yo
2:07:31
dhh background jobs and how broadcasts are not
2:07:41
working May should say hey hi
2:07:46
dhh doesn't really matter right
2:07:54
I'm going to post if dhh gets back to me he's a legend which we already know he's
2:07:59
a legend so please get back to me
2:08:15
dhh oh we could also go on Discord the rails
2:08:23
Community take a look and see if anybody's talking about
2:08:29
um
2:08:35
here I'm just going to search or uh action
2:08:50
cable Alonzo y what's up bro Mason Robert said not brass sold Stones
2:08:57
there sold not BR wait what are you talking about did I have a
2:09:08
typo called out dhh I think you're talking about something
2:09:15
else uh C
2:09:26
broadcast I mean this is new like reals eight is so
2:09:32
new it came out yesterday there's not even like this is the newest message
2:09:40
since rails 8 has even came out nobody's talking about it yet I might as well just write my question
2:09:46
here so let's think of a good question
2:09:53
I'm trying to use rails 8 to develop an
2:09:58
app and I'm facing issues with
2:10:04
getting uh action cable
2:10:09
broadcasting working background
2:10:15
jobs I mean yeah that's the weirdest part is how it's it works in certain
2:10:22
situations so when we create a message in the controller it does the uh commit it does
2:10:29
the broadcast whatever it does it but then if you try to do the same thing from the console or background job it
2:10:35
just doesn't work very strange
2:11:03
so the biggest problem is the uh broadcasting the Hotwire
2:11:09
broadcasts are not uh going up on the
2:11:17
page it works when I create a
2:11:23
model it works when I trigger a broadcast from a controller or wait when
2:11:29
I create a model new controller
2:11:37
but
2:11:44
cons solid typo saying you have big goals for calling out DJs trying and fail to give a low down dirty comment
2:11:50
but stay f friendly not brass sold Stones there
2:11:57
oh I got you I got you you're just saying that ballsy well dude don't be scared of DH don't be
2:12:04
scared to talk to anybody these people are here to talk to the
2:12:10
community you know my first contribution to open source I'm pretty proud of this it was to
2:12:16
hotwire and I directly called out dhh I'm going to go to my PO quests
2:12:23
let's just look at all of them look at the closed let's go back so
2:12:29
right down here my contribution to hotwire
2:12:36
turbo uh oh this is actually different I wanted to add an update
2:12:43
attribute uh stream that's funny so I've contributed multiple times but some of
2:12:48
them have not made it into the framework but look I've been talking sha P doyo Conor
2:12:54
Rogers I mean I guess they we weren't talking they were more commenting on my comment but these guys are really
2:13:00
awesome developers but that's what I want all you guys to go contribute to open source this is the only way that we're going to
2:13:06
make it better and you don't have to be scared about these dudes like these are just dudes like me and you who decided
2:13:12
to start working on the Frameworks that we all use yeah this was my one of my PO quests
2:13:20
to hotwire this is one to add documentation see I created the poest
2:13:27
nobody really wanted to added in oh that's when they added custom stream
2:13:32
actions that's hilarious I remember they added this I've never used this
2:13:40
once 2022 they added eventually they're like yeah let's add custom stream
2:13:46
actions which honestly it's just it's like it's cool that it they
2:13:51
have it but I've never used a custom stream action since it came out cuz like there's there's really not that many
2:13:57
things you want to do you have to be deep into the development hole like rabbit hole Ibraham said why did you pick rails
2:14:05
over spel kit or nextjs for example so
2:14:10
honestly I started learning to code like four years ago back in 2020 and I wanted
2:14:18
to build an app to sell my music and to release my Beats I had never really done
2:14:25
much coding I mean I had done free code Camp I did like the one lesson where you build the CAD app with HTML CSS
2:14:32
JavaScript whatever that was a couple years before I tried it out because I always like I always like was interested
2:14:38
in coding but I never had actually built anything with
2:14:46
programming so what happened was I mean I already knew someone so my dad he's a
2:14:51
coder he already used Ruby on Rails so I would always like see him messing with rails apps that's basically what
2:14:57
influenced me I just thought like Ruby on reals is the way to go you know what that was a very good thing like honestly
2:15:04
I couldn't have stumbled into a better language cuz just learning it was like pretty I mean it was hard it was so hard
2:15:11
but it was easier because the syntax isn't that bad it's like friendly you know programming learning to program is
2:15:16
hard I'm sure it's a lot harder when you have to worry about like the crazy C sort of syntax although I am interested
2:15:23
it like some there's two parts of your brain there's like creative brain there's mathematical brain like some parts of your brain want to think about
2:15:29
garbage collection memory usage and like doing all that stuff with the c
2:15:36
code the other part just wants to to write code to solve a problem but anyways I guess I just
2:15:42
stumbled into rails and I just really loved it but I learned JavaScript too like I started
2:15:47
JavaScript just using vanilla JavaScript in the reals app and my my Js was crazy I would have just
2:15:55
gigantic views filled with like inline scripts with vanilla JavaScript doing
2:16:00
all sorts of stuff and it was fun it was honestly a lot of fun but I
2:16:07
never really like tried react I mean the only reason I tried it is because I was applying for jobs who were like hey you
2:16:13
have to learn react so I built a couple apps with react but I never liked
2:16:18
it I just like rails better and you know I when I was learning I listen to a lot
2:16:24
of podcasts from like rails dhh and I just really like the message that
2:16:29
they're spreading which they're still spreading they're still like the biggest thing is they just they want to make
2:16:34
developing easier for developers they want to make it better and like keep adding in you know more
2:16:42
improvements oh this is the one I was looking for broadcast HTML for model so this was my first contribution which
2:16:48
actually got merged this was huge so way back in the day when it first came
2:16:53
out this was in 2021 this was
2:16:58
actually uh hot wire came out in December the previous year 2020 so this
2:17:04
was about almost a year later when they added this feature which is just crazy
2:17:11
it took a year to add this simple feature look what it is broadcast and
2:17:20
put straight HTML with a parameter they didn't support that before so you when
2:17:25
you were doing a broadcast you had to put a partial it was only rails partial and I was a guy who just put up
2:17:34
the pr did all the comments this was gu by the way this was
2:17:39
like let's just say this was like a year after I started coding so I went from no coding to contributing to hotwire in
2:17:47
like a year that's how it goes and look dhh he loved it
2:17:52
John P do he did a bunch of stuff we just kept going back and forth some other guy wanted to hop in and be like
2:17:57
let's do a template and dhh was like no template it was really
2:18:04
funny all right let's see what he was saying abam said did you pick rails over spel kit or nextjs for
2:18:10
example I mean yeah so you could do either I get it there's not very there's
2:18:15
way more tutorials examples for xgs because it's more popular
2:18:21
so that's why like even me as a me as a YouTuber in the Ruby on Rails Niche I'm able to I like Market to a lot of the
2:18:28
people because I'm one of the only guys doing it Mason Robert said I want to integrate
2:18:35
spline in a ra app I don't know what spline is 3D design tool in the browser with
2:18:43
realtime collaboration
2:18:49
ooh well these companies use it so yeah why couldn't
2:18:55
you so basically you can use their tool but then like put your own kind of wrapper around it make it a
2:19:04
subscription very very cool I like 3D models so that's something I'll be interested in all right enough bragging
2:19:10
about my accomplishments a load is
2:19:19
fun yeah reals eight doesn't seem to be working
2:19:24
guys let's try and app without postresql
2:19:30
also I going to check out the chat again Ibraham said do you feel like rails is on the way out I want to learn it but it
2:19:35
feels like learning nextjs for example would make more sense see that's the thing you got to
2:19:41
get your priorities in order why do you want to learn something what are your goals if you've never learned coding if
2:19:48
you're like a fresh developer which is what I was before I learned rails that
2:19:53
means you're just trying to break into the industry think about really think about what you want do you want to get
2:19:58
your first job you want to like make money see what it is I'm not even looking at the camera but what are your
2:20:05
goals do you want to get hired do you want to make money or do you not care about working for somebody else do you
2:20:10
want to become an entrepreneur build your own Tech manage everything do it all yourself that's the type of person I am
2:20:17
I'm not gonna lie I mean I could do working on a team but I just feel like I
2:20:23
usually just want to get stuff done so as long as I have the idea in mind I can go execute I can do stuff so fast that I
2:20:29
don't need anybody else to really help me so you got to put your mind what do you want to do you want to become like a
2:20:37
frontend developer do you want to become full stack there's a lot of things that you have to think about when you're choosing what you want to
2:20:42
learn if we're just going straight up off like jobs I mean you'd have to do the
2:20:48
research on that like how hard is it to get a Ruby on Rails job versus the
2:20:55
nextjs look up nextjs uh there's not very many jobs
2:21:00
let's well that's on indeed if we look up nextjs
2:21:06
developer I wonder where a good place to find it maybe
2:21:15
LinkedIn we could probably go through here um
2:21:23
hm I me yeah like these guys they don't care look there's rails developers there's
2:21:29
react like honestly what I think it's the skills it's the personality there's a lot of reasons why they would hire you
2:21:35
at a company you just kind of have to go in there do your
2:21:43
best I feel like we just have to figure out what do you want to do you know what do you want to do with
2:21:48
your time do you also do you like Ruby how about we just leave it up to that
2:21:54
why would you learn nextjs versus uh nextjs versus
2:21:59
rails is nextjs full stack by the
2:22:05
way I'm pretty sure it's full stack yeah it is because obviously you it's like MVC
2:22:11
right I can't even imagine what that looks like a model in nextjs let me see is it NVC
2:22:24
is nextjs a MVC
2:22:33
framework so it
2:22:43
says [Music] um so like where do you where do you
2:22:49
store the data in the nextjs
2:23:01
app local storage see that's like what do you want
2:23:09
to do do you want to do JavaScript development or do you want to
2:23:14
do full stack take advantage of the bigger Frameworks like SQL does nextjs
2:23:19
even use SQL I don't know like I I don't know all these things honestly we should probably be talking to chat gbt while I try to
2:23:26
answer the questions but for me personally Ruby on Rails is just awesome you can develop a lot once I figure out this rails eight
2:23:33
thing now broadcasting like hey I might I might go switch over to nextjs if this doesn't get
2:23:41
resolved hopefully dhh will get back to me look he got back to me Legend solid
2:23:48
gems are only intended for production we have in memory adapters for development nothing has changed since ra 7 with
2:23:56
that oh I hope I didn't come off too mean
2:24:01
because I love dhh he's just such an awesome guy look dude I told you guys dhh is a
2:24:09
legend all you got to do is tag him and ask him a question he will literally
2:24:15
respond okay here dhh thank you so much
2:24:26
on the live stream right now trying to build an app
2:24:33
get it working
2:24:40
oh why was super light
2:24:48
now cool yeah that's what I was going to do next I'm wondering if maybe the the postgress thing is why it wasn't
2:24:55
working I don't know we don't really know so let's test this out Real's
2:25:01
new uh SQL light app wait what do I even want to call
2:25:09
thiss eight that was so sweet so quick with that
2:25:14
response that's so cool yeah you know dhh that's my that's my friend actually my dad met DH at his race in Florida and
2:25:23
I wish I went I wish I went to that cuz it sounded like fun time but he was
2:25:30
literally driving his race car my dad went up and like talked to him for a
2:25:38
second all right so now we're going to try SQL light and see if that works
2:25:43
better
2:26:05
all right wait what did I call it there we
2:26:11
go so we have the sqlite app now what we're going to do is let's generate a quick Pages
2:26:19
controller do like a
2:26:24
homepage and add let's open up the code and text
2:26:30
editor and I'm going to go over to the config routes the RB and let's set the
2:26:35
route to that Pages home and now we can go into the
2:26:43
browser go over to Local Host 3000 oh we need to start the server first
2:26:50
let's do bdev there we go so we have our simple
2:26:56
homepage now what I want to do is I just want to test out broadcasting real quick just so that I
2:27:02
don't go too insane so to test out the broadcasting to make sure everything
2:27:08
works let's keep it real simple let's go over to the pages home and I'm going to add a turbo
2:27:15
stream about stream from which will stream from some sort of name I'll just put Indigo as the name and
2:27:23
then I'll put an ID on this div which is going to
2:27:28
be let's call it my Dash content so what I want to do is I want to make sure that
2:27:34
I can broadcast to this and replace the content and as long as that works I'm
2:27:40
confident everything else will work what I'll do is I'll go into
2:27:47
realc and I'm going to oh actually it's going to be easier if we have a model to
2:27:53
use for the broadcast methods let's quickly do a real model for the
2:27:59
post and give it like title body although we're not really going to have
2:28:04
any views or controllers it's just the model now I'll go into rails console and
2:28:11
I'll use that post for the methods I'll just create a new post like
2:28:16
that we can broadcast up update to and then for the stream name I'm
2:28:23
going to use Indigo and the target is going to be the ID of that div which is my
2:28:32
content all right and lastly the HTML
2:28:38
option which by the way that's that PO request that I was just showing you
2:28:44
guys say hello so look it doesn't work
2:28:51
this is still here wait did I never reload the page
2:28:56
oh okay now I feel silly the app wasn't running so we need
2:29:03
this app running here then another terminal we're going to go into the
2:29:09
rails SQ light app open up the rails console oh well we need to post
2:29:16
again do the broadcast okay so this time right it should have
2:29:22
worked the content is still
2:29:28
there the broadcasting isn't working for
2:29:35
me we have turbo stream from the name we have the ID right
2:29:45
here so in my mind this should work but it's not
2:29:57
working now dhh maybe I should ask him another
2:30:07
question solid gems are only intended for production we have inmemory adapters for development nothing has changed
2:30:13
since Royal 7 with that look his message already got like 500 views
2:30:23
in memory adapters for development trying to broadcast to the
2:30:31
page from a rails console a new
2:30:37
window broadcasts are not going up on a page
2:30:54
to be I don't know what it seems to be why are the broadcast not
2:31:08
working maybe I should record a quick video just to show kind of like how it's not working that could go viral on
2:31:15
Twitter you know people love videos
2:31:21
I guess I'll just start recording hey everybody so I'm trying to
2:31:27
get action cable broadcasts to work wait let's record a new
2:31:33
one hey everybody I'm facing an issue when trying to use Hotwire to broadcast
2:31:39
content to the page with rails 8 so right here I have this simple page which
2:31:44
has a turbo stream from this name and then I have an ID on the element
2:31:50
which that means that I should be able to broadcast to this stream and then then Target this element that's what I'm
2:31:56
doing right over here inside of this console I'm trying to broadcast to the
2:32:02
name with the correct Target and the
2:32:07
HTML and it's just not working see there's no change over here
2:32:14
so I'm wondering if this is a problem with the new version of rails
2:32:24
yeah Mason you said you using the model post to set up the turbo but the HTML has nothing to do with post exactly
2:32:30
because the post so the broadcast methods are included on every model so I
2:32:36
just needed a model to use the broadcasting method I'm not even broadcasting anything to do with the
2:32:42
post right now I'm just trying to use it to kind of see if the broadcasts work
2:32:48
and they're not working so another idea I had is maybe it's because I was using a
2:32:54
symbol we could change it to string but obviously that didn't make any
2:33:00
difference and in the view code we're using a
2:33:06
symbol so like this right here this should be Broad in rails 8 this would have worked that's what I'm trying to
2:33:13
say all right so real quickly I'm going to edit that video and then I'll post it on Twitter just to show my issue
2:33:24
I just don't want to have the whole screen I want to kind of edit it a little
2:33:30
bit this will show you a glimpse into behind the scenes of indigo Tech tutorials this is what I usually end up
2:33:36
doing like to edit all my videos I used a Vinci resolve which is free hey everybody I'm facing an issue
2:33:43
when trying to use Hotwire to broadcast content to the page with rails 8 so
2:33:50
right here I have this simple page which has a turbo stream so probably right here I'm
2:33:57
talking about that code I could zoom in also I might want to make this mobile
2:34:06
friendly so to do mobile friendly let's do go up here to the timeline
2:34:13
settings I have to reverse it although I mean why do I think a lot
2:34:21
of people use it on the web anyways have the simp frame from this that means that I should be able to broadcast to this
2:34:27
stream and then Target this element that's what I'm doing right over here inside of this
2:34:33
console I'm trying to broadcast to the name with the correct
2:34:39
Target and it's just not working wonder over
2:34:45
here is not working see there's no change over here so I'm wondering if this is a problem
2:34:51
with the new version of
2:34:58
rails that's a pair that's a pair
2:35:06
question it's not really a question more just showing the error in detail hopefully dhh watches
2:35:13
this Al I guess I could have just sent the whole video but I just kind of clipped it a little bit
2:35:22
and what we're going to do is we're going to reply let's reload to see if he commented again no no different so let's
2:35:29
do our reply I'll just put in that
2:35:36
video amas I'm too late but hello no you're not late welcome bro actually I'm
2:35:42
just about to message dhh because we're having an issue with reals 8 so you came
2:35:47
at the perfect time I'm about to upload this
2:35:54
video here is an example of broadcasts not working on a new Ros
2:36:06
app and hopefully dhh watches this and tells me or helps me out please because
2:36:14
I want to help you guys out I want real estate to be the new thing but if we can't do Broadcasting
2:36:20
it's not good so I just posted the video hopefully dhh can realize what's
2:36:30
happening this is a big deal ehh just released rails eight like
2:36:35
this is
2:36:41
big to release this out all right we're just going to leave
2:36:48
that and so like the funny thing is inside of the controller we were able to get
2:36:55
broadcast to work fine but outside of the controller it's a different
2:37:00
issue yeah I'm just I'm trying to do like a generic broadcast which usually would work now it's not working oh I
2:37:08
wonder I'm going to try to explicitly use the hashtag for the Target no no
2:37:17
difference this is the generated turbo stream by the way which funny enough we can actually
2:37:24
simulate what happen so what would happen is this would get added to the page and then it would execute
2:37:29
immediately because they have a custom element
2:37:36
type what is this VPN no I have this VPN thing I wonder if
2:37:42
that's that' be hilarious if that was just the problem there like some weird Chrome extension
2:37:51
it's going to be so embarrassing let's try it again nope still doesn't work
2:37:57
so I'm always scared like what if I just went on a whole rant and it was just something stupid like that I
2:38:04
forgot but people need to know like you don't have to be scared to share your opinion if it's not working this is a
2:38:09
big deal you might even like the HH might send me a a a check no he might
2:38:15
you know this is like vulnerability kind of stuff why broadcast not working good
2:38:23
question okay but what I was saying is it seems to work if you do it from a controller so what I mean let's test it
2:38:30
out let's create a new controller let's do routes I'm going to do a post
2:38:40
slash Indigo to awesome controller Indigo action I'm
2:38:46
just going to go crazy with like weirdness right now let's go over to controllers awesome
2:38:53
controller this is stuff that I like to do I want to be able to use rails however I want to use it and have it
2:38:59
still work the same way it's always I have some weird thing right
2:39:05
here and let's say inside here we'll just create a new
2:39:10
post every time you hit this action the body can just be
2:39:15
like they go it's a
2:39:21
subcribe we just have a bunch of posts every time we post there and then what we can do is we can broadcast back to
2:39:27
the page broadcast update to here they go
2:39:34
Target my content we just put the HTML
2:39:40
like we created your
2:39:46
post just the most random code let's head
2:39:52
okay so what we do is like we're not even responding because if we responded with a turbo stream it would make sense
2:39:59
why it might be working because it's not using action cable but right here we're
2:40:05
broadcasting so now if I come in here and I just add like a link to I'm gonna try to hit that page so SL
2:40:13
Indigo actually let's use some tick so uh
2:40:21
just have a button that says click me and then we can
2:40:27
do data turbo method
2:40:33
post course I'm going to do a little bit of T wi
2:40:42
stying from
2:40:49
okay okay okay here we go new button we click look the broadcast
2:40:56
works and we can even say like we can put some more stuff like maybe post number and then we can put
2:41:04
the Posta ID we can also put the time stamp created
2:41:11
at like time AG go in words start although I don't know if it
2:41:16
has time go words in the controller you do surf time
2:41:23
instead oh I wish I had surf time do I don't I have no not in this app that was the other app that I was
2:41:31
doing I'm going to go to the surf time generator
2:41:50
let's try to go specific specific like
2:41:57
this April okay get the whole date copy
2:42:05
this come back in here so now we're going to be broadcasting like a bunch of different stuff every time we click the
2:42:11
button so click me see we're getting new information now the weird thing
2:42:19
if I go over here into the console and then try to do the same
2:42:26
thing whatever we had in there which is just like I could literally how would I just copy the same exact code you'd
2:42:33
expect it to work same exact code post number 23 no
2:42:41
change see there's a there's an issue obviously
2:42:50
let's see x.com D did you watch the video
2:43:00
please from on the element oh shoot I should have edit I should have said
2:43:06
broadcasts from the console or from a background job are not
2:43:12
working look from the controller it works
2:43:17
fine over here here in the console we don't need to create a new post but we can just do a
2:43:24
broadcast if I just use that post to broadcast and
2:43:31
update the page I just do HTML they like
2:43:40
hello this is supposed to replace that text with
2:43:46
hello but it doesn't do it which is
2:43:51
interesting interesting I wonder like why it must be
2:43:57
something now let's do the same thing let's try to use a background job a Roi
2:44:02
job background wait let's call it the awesome
2:44:13
job and let's come over here to the job awesome job what we'll do is we'll accept a post ID
2:44:22
actually let's create the post inside of the awesome jop so it doesn't accept any parameters what we could do is just take
2:44:28
this code from the awesome controller shove it into the awesome
2:44:34
job and then inside the controller let's call awesome job up
2:44:45
formator so as you can see like it was just working right now when I click oh it is still
2:44:55
working it's awesome job let me make sure I saved that oh
2:45:00
yeah check it out that's working so now if I go into the RO
2:45:11
console and I try to do the awesome job one later
2:45:20
it doesn't so maybe it doesn't work from the console for whatever reason if we do perform now I would expect it to work
2:45:28
still doesn't work it says it's broadcasting but then it doesn't actually do it but if we do it from the
2:45:34
controller it works
2:45:40
although it's actually it's doing the background job so if I take this out click no
2:45:47
change here so background jobs seem to be
2:45:53
working that's so weird all right so now let's just go back to what I was doing
2:45:58
before with the AMA how about when we click this it'll have ai generate something cool and as
2:46:05
long as that works I'm
2:46:11
happy Abdullah yo so long to see you yeah bro I've seen you around my channel
2:46:16
I'm I'm really hyped that you showed up so we're just messing with rails eight making sure everything
2:46:22
works doing a little bit of testing dude I'm really glad you showed up how are you doing
2:46:31
bro all right I'm gonna add that ama AI got the brand new
2:46:37
gem can do a
2:46:43
bundle cool we got that new set up and now we'll do is we'll grab this
2:46:49
code here go over to the awesome job and we're going to run this olama
2:46:57
code for the prompt I'm just going to say create a positive
2:47:04
message uh about indigo Tech
2:47:10
tutorials the greatest wait I don't want to come myself the greatest I don't want to be like
2:47:16
that a really cool
2:47:21
YouTuber okay and then we're going to get the results and I'm going to
2:47:27
map grab the response and then we're going to join
2:47:32
and we'll take that and we'll use it for the body and
2:47:40
actually we technically don't even have to save a model but instead of all of this
2:47:46
stuff actually I might like the create I might even like that cre so let's just replace the
2:47:52
message spot with the post. body
2:47:57
right okay Mason Robert said I understand how the controller is affecting the view I'm not sure how the job is affecting the view does the
2:48:03
console connect to the server I know it talks with the databases yeah
2:48:09
previously that would have worked broadcasting from the console would have 100% worked in the other versions of
2:48:15
rails I'm wondering if it is like that in memory thing where now you can't broadcast from the console it's not even
2:48:22
that big of a deal because like we just saw the background jobs seem to be working I don't know why it wasn't
2:48:28
working before I think maybe I messed up my setup or something when I was doing all that
2:48:33
stuff but let's see right now if this works I mean I click the button AI is
2:48:39
supposed to be talking AI is supposed to respond let's see if it works wait we get an
2:48:46
error uh so it say is oh so so apparently theama model shut
2:48:54
off so let's start it up again there we go let's click the
2:49:05
button oops take a look we got another
2:49:15
error huh
2:49:21
it's just like aama request error I'm G try to restart the server just in case
2:49:27
oh wait I know exactly what it is we're using llama 2 and we're supposed to Target
2:49:33
3.2 oops because I just copied the example so now I'm going to
2:49:39
click hopefully works it looks like it's it's processing right now oh look here's a
2:49:46
positive message sick now I'm going to click it again
2:49:52
hopefully get another
2:49:58
message so I mean obviously the background jobs are working I need to
2:50:06
specify it's almost too late I've been making a big Ruckus big i' been making
2:50:12
some noise from
2:50:17
dhh uh okay okay okay now I really wish I could edit it I'm just going to
2:50:22
comment uh the error I'm facing or the
2:50:29
issue I'm facing is that broadcasts no longer work from the
2:50:38
console they do work uh and triggered inside of the
2:50:47
code it's like kind of weird and what I mean
2:50:55
is because we literally we already saw this uh with the like an after create
2:51:01
commit if we had an after create commit that was broadcasting and we ran that from the console it would also not work
2:51:08
and that was the confusing part but apparently if you don't like if
2:51:13
you're actually just doing it inside of the app it does work in the code so it seems seems like
2:51:19
maybe just because they got rid of redis that's like one drawback is you can't broadcast from the
2:51:37
console wait we got a notification my thank you
2:51:46
my guess I want to like
2:51:52
I want to delete it I'll just delete it I'll delete both of them actually I'm
2:51:58
just going to reply
2:52:05
um broadcasting seems to be working fine when it is triggered or when it is
2:52:25
at when I try to
2:52:31
broadcast I don't even know this is such a tricky thing like I don't even really want to annoy
2:52:38
dhh with this cuz it looks like it's working fine
2:52:43
right here like it would be nice to have it a little loader we could do that real quick so on the
2:52:50
awesome controller instead of heading okay we could return a temporary turbo
2:52:56
stream say render turbo stream turbo stream.
2:53:02
update my content and let's do a
2:53:08
partial do like shared loader I'll create a a shared folder in
2:53:15
the views and I'll create a undor loader. html. file now let's go
2:53:23
find a cool loading thing I'll probably just do a gif loading
2:53:32
GIF super easy to do something like this although it's not going to be
2:53:38
transparent or
2:53:44
anything try to put that in there
2:53:50
then we could just do an image tag or loading.
2:53:57
GI so now we'll have a loader while we wait for the AI yeah look at
2:54:04
that super
2:54:11
easy sweet we could probably make that text
2:54:17
show up a little bit nicer somehow probably if we add a class here can do like text
2:54:23
XEL even do a font if we wanted this
2:54:29
fun it looks like everything is kind of working
2:54:38
locally I'll still have to do more research this is my first time using rails 8 by the way I'm still kind of getting used to
2:54:46
it let me know you guys are having a good time well we've already been on stream for three hours that's a new record I've never
2:54:54
been on stream for that
2:55:02
long it's like we still have a couple people in the live I appreciate everybody who did show
2:55:09
up let me know if you're still here what you guys are feeling like seeing or
2:55:15
doing also has been a long
2:55:25
live Mason Roberts learned a lot bro that's awesome I'm glad I was able to
2:55:30
share that I found a lot of fun
2:55:36
too yeah I hope that your businesses or your apps I'm not going to leak anything or anything I hope your stuff's going
2:55:42
good I'm doing pretty good too this was fun I now know that this
2:55:47
works or else I don't know I guess I am kind of tired so I might just call it a day I
2:55:54
don't really know of anything else to do but we'll come back and build more
2:56:00
stuff oh yeah I think uh for the next things we
2:56:06
can all talk in the Discord if you guys want to uh show up in the Discord if you
2:56:12
are using RS 8 let me know your experience Mason Robert said hit that
2:56:18
loader code again yeah that is fun I think I already turned off my server
2:56:24
though I don't really want to give up I don't really want to end the stream either because it's a lot of fun plus
2:56:30
whoa I'm trying to I'm trying to figure out how good the stream did I can't really tell but it looks like we have five
2:56:36
viewers so thanks thanks all you guys who are watching me just be
2:56:42
myself just do some coding talk about cool stuff looks like we already got a good
2:56:48
like a decent amount of views which is sweet that'll be helpful for my watch
2:56:54
time I've been really trying to get my channel uh the minimum watch time to
2:56:59
make money is 3,000 watch hours I still haven't hit it is crazy I guess it's because my videos are so long a lot of
2:57:06
people don't want to just sit there and watch it I get it so my average watch time is like really low for an hour
2:57:13
video it might be like two minutes come on guys but I get it that's what I need
2:57:18
to keep improving and figure out how to gain the system so I can actually do
2:57:23
this like I don't it's not that I want to like it's not that all I care about
2:57:30
is money right I love coding just to share my knowledge with you guys help
2:57:36
you guys learn the fact is YouTube is a great place to make money like it's a great you can really take it and use it
2:57:42
to your advantage so I'm trying to do it
2:57:49
yeah what else what should we build let me know if you guys have any cool ideas I am a little bit tired just from
2:57:56
we've been on live for so long and like struggling with RS is fun but you guys keep showing up to the live
2:58:03
you guys keep showing up I see I see the live count going up I just want to do something fun
2:58:20
what should we do we can create another app by the way to everybody who's in the
2:58:25
chat we're on the newest version of rails rails
2:58:31
8.0 you can see and we're on Ruby
2:58:37
3.3.0 the rails is no longer in beta it's been released we now have this
2:58:42
newest version which gets rid of the dependencies for all of those other libraries
2:58:49
yeah apparently it's just going to make it easier Mason Robert said you did do a
2:58:55
game not that long ago yes I can show you guys more about Dragon Herby so that's something that I was working on
2:59:03
it allows you to build games with Ruby it's a lot of
2:59:08
fun said dive into the pwa if you want pwa does sound
2:59:16
interesting one of those terms I really gets me excited
2:59:22
pwa I feel like pwa is cool just for the reason that if you ever don't have Wi-Fi
2:59:29
that means you can still use the Wi-Fi without or you can still use the app without Wi-Fi that's cool about pwa that is
2:59:35
pretty huge we could also try to build a turbo native app I have Android Studio on here
2:59:43
so we could actually create a you know an Android app for a real back end we
2:59:49
just need some good ideas if you guys want to come up with a business together too that would be kind of sick make the
2:59:55
game pwa the funny thing about that is the game already is pwa like the game it doesn't really use
3:00:03
a server unless you make it use a server just the way that it works like
3:00:09
it's all offline mobile would be sweet
3:00:19
this has been such a cool stream I gotta could do this more because it's just it's too much fun to not
3:00:34
do I'm trying to think of ideas let me know if you guys have an idea for a app
3:00:40
we could actually build it right now I know a lot of people were asking me uh someone was asking about a video
3:00:46
streaming site like YouTube in the chat not in the chat but on my
3:00:52
channel could try to do one of those with active storage it would also be nice to use Kamal for deploying if we
3:00:59
could if we could do that in this video that would be huge because I'm trying to test out all the features of rails and
3:01:05
really the biggest thing is when you deploy it like you can get annoyed about development whatever like maybe a few
3:01:10
things aren't working but the production setup is is so good and that's why I
3:01:15
don't want to annoy dhh because what they did is was very good to set up
3:01:22
everything for production so maybe we'll go ahead and do that try to create another app and
3:01:28
then deploy it but I'm going to quickly just take a
3:01:34
quick break bathroom break not too long like two minutes be right
3:01:40
back been a long stream guys
3:02:16
what
3:02:46
e
3:03:16
e
3:03:46
e e
3:04:23
hey thank you guys you didn't even leave I love my
3:04:31
chat wait are we back yeah we are okay so I just had a really great
3:04:37
idea you know while I was taking my break and here's the idea an encrypted
3:04:43
social media so what happens is you can post on the social social media but
3:04:48
every post is encrypted using pgp encryption and the only way that people can view your post is if you
3:04:56
shared I guess like the the key that they can use to unlock the post so the
3:05:02
reason why this is nice is you know let's say you want to have Ultra private social media where nobody
3:05:10
can view your post even the server provider even me the developer I don't know what's going on with your post well
3:05:18
actually I could if we're storing the keys I could basically decrypt your post but hey uh we might want to think about
3:05:26
that more but anyways on the social media level on the app level if everything was
3:05:32
encrypted that would be kind of an interesting idea for an app if you guys aren't familiar with pgp
3:05:39
encryption it literally stands for pretty good privacy it's not like Ultra
3:05:45
amazing privacy but it's pretty good it's a method of encryption that
3:05:50
combines public key encryption with conventional encryption so we could try to use this in an app that would be a
3:05:57
lot of fun I think that would inspire me let me see if they have pgp for
3:06:04
Ruby have Ruby pgp which only has one star from some random guy you got to be
3:06:11
careful about these because this could be a hacker oh yeah look he forked it it
3:06:17
doesn't even let's go over here J Ruby pgp this is probably like such a niche
3:06:27
thing right here this guy made a tutorial encrypt decrypt file with ruon
3:06:41
rails using the gpg me gem is this is so cool actually so we're
3:06:49
going to import a file which would be the public key then we're going to read
3:06:58
it encrypt okay this is
3:07:04
crazy this has so many downloads I guess this is already really popular let's go to the
3:07:12
GitHub B gpg me oh GN UPG I think that's what they use for
3:07:18
that encryption all right and we're going to learn about this stuff later we can just
3:07:23
hide that for now Mason Robert says love this idea some posts are hidden While others are
3:07:29
public but you need the code to see a hidden post setting to to have it automatic with a click or have to give
3:07:35
the code every time this is more this is kind of like a silly sort
3:07:42
of idea because there's so many better ways you could do it with just built-in rails patterns for
3:07:48
authorization I'm just thinking like what if it was kind of like pgp like everything's
3:07:54
encrypted so you can see what people are posting it's not actually like a private you could actually like hide the ones
3:08:00
that are hidden kind of I'm thinking this is a public board where it's just based off like you need the the right
3:08:06
key to see each post and you have to like the person has to basically share the key with you we
3:08:12
could have a feature to like share keys with other users and now they could
3:08:17
access your post that be
3:08:24
crazy I'm try to create this going do it with reals
3:08:30
new do encrypted social I'm just going to do the built-in
3:08:38
database and everything because we're using reals 8 but I will use Dash seed
3:08:43
for tnds
3:08:51
cool so now we're going to get a new I'm going try to mess around with it I don't think it's going to be that hard
3:08:57
I've already done so many social medias it's just like basically a few different features that we have to add
3:09:05
in now that we have it I'm going to CD into the app and
3:09:13
right away I'm going to add user accounts or actually I want to do actually I think I might
3:09:19
not even use device because I want to do it all based off a key that's usually
3:09:24
how it works so you need to have to you need to like generate a key for the user they'll have to download it to their system and then that's how they log
3:09:35
in it's kind of like it's all relying on this one gim I have to figure out how to
3:09:42
use this would be so cool
3:09:51
I try to add it bundle add gpg
3:10:01
me so then I might not even want to use the authentication generators either I
3:10:06
kind of want to do it all myself
3:10:20
just taking a second probably has to get a few native extensions like C different
3:10:25
libraries that I has to
3:10:31
use here we go so now I'm going to open up the code
3:10:38
and the first thing that I'll do is add in kind of like the homepage but the homepage I'm going to
3:10:44
use is just going to be the login page so I can generate that
3:10:50
view I'll do a controller pages and I'm going to add a
3:10:56
login
3:11:01
action then I'll go over to the config R RB go down to the rout and I'm going set
3:11:07
that to pages and then they login action like
3:11:14
that oops let me see what that looks like cool so
3:11:20
we have this basic login page it's now the route and now I'm going to go and start styling that
3:11:28
page so I'm going to first go over to the layout application file and I'm going to remove the
3:11:35
container so it gets rid of the padding and I can start to work on the front
3:11:41
ends I'll just replace all this and start off with a new app
3:11:47
or what's a new empty page and then try to style
3:11:52
this I wonder if I can do it like a split view that might be kind of cool so you guys can see me code and at the same
3:12:00
time view like the page on the side I could also add the live reload
3:12:06
gem someone was talking about that earlier how they didn't like how I had to reload let's go ahead and add this
3:12:13
and I'll show you how easy it is to add live reloading
3:12:22
so I'm going to add the gem and I'll make sure that it's in the development
3:12:27
group and then we can run the install command
3:12:40
whoops I think by default it's supposed to start the server but usually it doesn't do it so
3:12:47
I'm going to run the enable command to enable live
3:12:53
reload and then I'm going to do binev to restart and we should be ready to start
3:13:12
coding I'm just going to start off with a simple div see if the this
3:13:18
works yeah instantly reloaded so I didn't even have to press
3:13:25
reload y I'm going be right back real quick give me one
3:13:46
second
3:14:16
e
3:14:46
e
3:15:15
e
3:15:45
e
3:16:15
e
3:16:45
e
3:17:15
e e
3:18:14
wait seriously I've been reloading for a year yeah bro uh yeah this this actually does
3:18:21
help a lot I'm GNA start using this from now on Rel load because that's kind of it gives you that feeling of that you're
3:18:28
being productive just watch you don't ever have to leave your terminal or your code
3:18:35
editor ever again let's do a
3:18:45
class just like this new message on the page then if we want
3:18:51
to center it we can add our Center in classes like Flex Flex
3:18:57
call and then if we do item Center save you'll see it immediately puts it to the
3:19:03
center that's just such a good feeling justify center now it's in the
3:19:08
center if you want to edit like let's say instead of the background being blue we want to do a
3:19:14
gradient we can do a gradient to bottom right
3:19:19
right and do something like this now we have this nice looking
3:19:26
gradient we can do semi bolds maybe increase the size on here
3:19:33
there hello YouTube message we could probably do more than that though this apple was going to
3:19:40
be encrypted it's a social app based on
3:19:48
encryption I'm actually put that as the sub
3:19:54
header the social app on
3:19:59
encryption which no other social app does that because most people don't even want to
3:20:05
think about
3:20:10
decryption whoops Odin a princess hey good to see you and thanks for streaming
3:20:16
we met at an Austin Ruby beet up oh that's awesome oh that's really
3:20:23
cool I'm glad that you showed up I'm glad that I showed up and we met and
3:20:28
then yeah now you're watching my videos right now I'm just kind of messing around I've already been on
3:20:34
stream for like a couple hours I'm a little bit more tired than when I first started I'm still having fun and just
3:20:41
kind of like coding some stuff right now I'm I'm working on this concept app of a social media site where all of the posts
3:20:49
are encrypted so when you look at them like you can't read them it's just all encrypted and you need the correct key
3:20:56
to decrypt it so you could actually like you could pull down the post through an API you could just go there copy a post
3:21:03
but the only way that you can read it is if you can find the key and decrypt it
3:21:08
so I think that would just be like a fun idea to build it's nothing crazy but
3:21:14
it's something that's different than most of the other ideas out there
3:21:19
conx said man I had this idea but not the skills cheers to you man I hope you get this completed this is just like one
3:21:24
idea I don't know I had it out there when I was I was just taking a break like on the porch and I was like whoa an encrypted social media where it's all
3:21:32
like pgp encryption which means nobody can read your posts the people who are really about
3:21:38
their security they're going to like stuff like this cuz you might have like a handful of friends who you want to post to and the whole entire world will
3:21:45
never see you what you talked about no matter what because it's like it's that
3:21:51
encrypted guess that's kind of what they say about
3:21:58
Discord let's see am I be doing maybe just the sign up you know
3:22:04
what I'll do instead of putting like a link to sign up I'll just make the whole homepage also have a
3:22:12
form actually said yeah bro oh Mason Robert said oh he's he's on it let's get it get him fingers tight dude my fingers
3:22:20
are already like I'm my body does feel a little bit tired out but I think that's just what it's like I also got to work
3:22:26
on my ergonomics desk like this desk could be
3:22:32
more and much chair try to get it
3:22:37
right get back on it so what I'm going to do I'm going to do a form
3:22:43
with this is for logging in so let's do we actually need to create a
3:22:50
new route real quick go over to wait why is that
3:22:56
not here we go so we're over in the routes what I want to do is we have this
3:23:01
get let me delete that real quick let's add a post which will go to an off
3:23:07
controller let's do off create or we could just do off like I
3:23:13
don't know log in I think I like create better because we already have a login path kind of we do
3:23:23
Post actually I didn't do this right this is where this is where it's
3:23:29
going to we're going to post to we just do slash
3:23:36
off like this and now we need a matching off controller so I'm going to go over
3:23:41
to the app controllers an off controller
3:23:47
it's going to be off controller inherits from application controller and then we have the create
3:23:55
action so this is going to handle when a user tries to log in which I
3:24:01
guess that's we going I don't know kind of brings me back to the idea
3:24:07
was having where the user needs to get an encrypted key so when they log in
3:24:12
this would actually be with an encrypted key that matches the one on that the user has in the account we probably
3:24:19
start with just not even off now I think about it we probably want to start with
3:24:25
registration SL register to I like a register
3:24:34
controller do registrations post
3:24:40
register wait let's just do sign up that looks good
3:24:47
is going to be I wonder what path that would generate I'm just going to say
3:24:52
as sign up path then back in this login page which actually it's
3:25:00
at this point it's more like the registration we can go
3:25:05
to sign up
3:25:12
PS there we go there wasn't any errors so that means that it is working
3:25:20
working do flex f do label which what would it really be like
3:25:27
what would a user what sort of fields would a user be signing up
3:25:32
with probably
3:25:44
username that's really all is oh look at that hot reloading that is nice CU it
3:25:50
automatically put it over there what I'll do is I'll wrap this form in a
3:25:56
div give it a Max
3:26:07
with oops email and password Bean well yeah I'm kind of just getting
3:26:13
caught up on the whole planning of this app that's where it gets tricky whenever you're creating it but like what I'm
3:26:20
thinking is what if okay here's where I'm getting caught up yeah you guys are right thank
3:26:27
you I actually appreciate what you guys are saying like you're actually you're following long even though I'm kind of like I'm
3:26:34
struggling with the idea of how I'm going to build this so I just got to be straight up I got to be
3:26:41
transparent and what do you guys think I guess that's the cool thing because we're all hanging out here together you're
3:26:47
watching the stream what I was thinking though is if this is really encrypted you wouldn't
3:26:54
want it an email because an email ties back to your name like because you
3:26:59
signed up with the provider they can track your IP address like your email everything so if it was a truly
3:27:05
encrypted platform we probably wouldn't want to use an email so there would be like a bare
3:27:11
minimum of what you would actually do so maybe we wouldn't even have a here maybe it would just say like sign up and then
3:27:18
we could kind of like bring them to another page I like that
3:27:24
better what I'll do is I'll just put a div like Flex specifi Center and we can
3:27:30
put a simple sign up and then later we'll do the login
3:27:36
link too get back into the hanging things and like start doing more live streams this one's been a big one and I
3:27:43
don't want to keep going with it all right so the sign up link is going
3:27:48
to go to sign up path which right now the
3:27:53
signup path is for creating so actually I'm going to change that
3:28:01
to registration path and then we can have a different one for signing
3:28:11
up this part doesn't even really matter because usually I refer to it with the helper name
3:28:18
so actually we would have to go back to form but since we deleted it we don't really need to do
3:28:24
anything what we do want is a new page for
3:28:29
registering we could do a get
3:28:34
registrations through registrations new although at this point we might just
3:28:41
want to use the resources method but I also kind of want different
3:28:46
names for the new this is the sign up path but this one's the registrations
3:28:53
path it might get confusing but this is good for now we'll have a sign up
3:28:58
link and I'm add some classes real
3:29:09
quick we have a gradient all right that's cool
3:29:21
want to do rounded
3:29:27
full hey uh enjoy the mens what's good
3:29:34
bro uh said what are we building I'm building an encrypted social media
3:29:41
app every user that signs up is going to get a PG P token that's kind of what I'm
3:29:48
doing right now we're going to try to generate a
3:29:54
token with pgp I still kind of have to remember how this works a little bit I've used it
3:30:02
before basically you have like there's probably a website online online
3:30:13
tool essentially what happens is you can generate a key first of all you put all
3:30:19
your information let's just do that real quick we'll go through
3:30:30
here
3:30:36
um I'm going generate the key of the algorithm we'll do RSA then you can choose how secure you
3:30:42
want to do it let's do the more secure recommended ones there's also expiry duration so in our
3:30:49
app we could always like roll the keys every year or something or we could do never we also to do a
3:31:01
passphrase so we might do some sort of pass phrase
3:31:09
internally see Mason Robert said you're going to generate that token in the off controller
3:31:16
uh no what's going to happen so this is sign up now at first I was doing off but
3:31:21
then I realized I actually should start with creating an account so when you do
3:31:27
sign up I have to quickly add in this registrations
3:31:32
page wait so we need registrations
3:31:41
controller yeah what will happen is when you go to the registrations controller
3:31:46
I'm thinking we'll just ask for whatever sort of information we wanted to ask for
3:31:52
which at this point I don't really know what we need I guess it's right here but
3:31:58
this is kind of weird I don't even know if this stuff is really required the best place that I could
3:32:05
start is that the Ruby Jam which I'm going to use gpg
3:32:10
me I could look through here and try to figure out how to use this
3:32:29
to create a clear attex signature of the plane text okay cool
3:32:36
[Music]
3:32:46
you know what I want to use that guy's article he probably explains it way better so shout out to this dude who
3:32:51
wrote this article I'm about to use this for what I'm
3:32:56
doing so must have an imported recipients public key so maybe that's we
3:33:02
could tell them like you have to create a pgp key elsewhere look we have one right
3:33:08
now I can download the public and the private key and I'll show you how this works so we can sign a file so you have
3:33:16
to put your private key private key the pass phrase which oh
3:33:25
I I probably forgot the best phrase on though then you put your top secret
3:33:31
message rails is better than react
3:33:36
JS sign the message and this is the sign so this is what the post would look like on our social media that's what I was
3:33:42
saying it' be so funny because you just see this you be like what is this but that's some guys post and if you do have
3:33:49
the correct key so I'll show you how to decrypt it uh we could just copy this we go over
3:33:56
to decrypt so you have to pass in the receiver's private key and the signer
3:34:03
public
3:34:08
key why do they need so they need almost another private
3:34:14
key let's do
3:34:23
to have to reload probably Mason Robert says gather that info to create user generate the token
3:34:30
save the user and the token for later use create the user and show token but not save
3:34:39
it that's a good one cuz that see if I show the token like a one time thing and
3:34:45
don't save it that means it locks me out as a developer
3:34:51
anyone in the back end which is good because just in case you know like what
3:34:57
if I sell the app and then now some other guy who bought the app has access to all your private keys and they could
3:35:02
just decrypt it easily so that wouldn't be
3:35:12
good let me try to create a second token
3:35:19
ever it takes forever too so that's the thing I need to figure out how to do all
3:35:24
this with this gem which it seems easy so this part looks like it's about the encryption
3:35:33
process for which recipient you want to encrypt this
3:35:38
file recipient wait you have to put their email address signers that's funny that uses
3:35:45
email addresses so maybe we should use email
3:35:51
addresses I'm
3:35:58
confused look at that does pgp require an email address isz that doesn't sound
3:36:07
secure requires it why does it require an email
3:36:14
address that's so weird maybe this isn't the right tool I swear I had another
3:36:21
one so if we were going to if we're going to encrypt you have to put the receiver's
3:36:28
public key so this actually is kind of like a pain this would be really hard to make actually now that I think about it
3:36:34
that's why it's like pretty good encryption because it's like one to
3:36:39
one so for every person that you allow access we would need to generate one of
3:36:44
these for them which sounds like a pain but here's what I mean I have to do
3:36:52
the second token which I didn't download yet oh wait I think I exited
3:36:58
out here it is this is the second token now if I go over
3:37:06
to the encrypts I have to first put the second public token then I have to put
3:37:12
my private token then I put the message
3:37:20
then I encrypt oh and you need the password we could honestly rebuild this
3:37:26
like this is nothing crazy we could probably build the same sort of Technology with
3:37:32
rails then we download the encrypted message we go over to decrypt now what you need is the receiver's private key
3:37:39
so that's the second private key you need the signer public key so that's the guy who sent it to use public key then
3:37:46
you need wait oh then you put the encrypted message which you can use the
3:37:55
file click decrypt oh and you also need a password your
3:38:03
password we did it we successfully communicated this one small
3:38:11
message as you can see it's it's a pretty pain like it's pain in the dude all this stuff but that's what makes it
3:38:17
kind of secure it's security by making things more
3:38:23
difficult because you need like you need their public key that matches up to your private key because of the
3:38:31
message I would love to learn how to do one of these but it does kind of like it confuses me but I also feel like I
3:38:37
understand it we got it to work so obviously I understand it enough now we just have to figure out
3:38:44
how to do that so apparently you do need an email address so there we go problem
3:38:50
solved we were trying to figure out if we needed email
3:38:56
address so what was it we're gonna have a new and we're also going to have a
3:39:03
create it's missing the template I'm going to create the
3:39:10
view new. HTML I'll grab the login page drop it in
3:39:17
here actually I'm not going to use like most of this I'm just going to use the cool gradient this going to be a sign
3:39:25
up let me change this make the text smaller and I'll just
3:39:32
say create crypted
3:39:39
count one step at a time create the user first this is cool you're right I don't want to complicate it for anybody who's
3:39:45
watching this later on this is pretty this is pretty big
3:39:51
deal but I'm just trying to start off chill but you're right let's go and create that user
3:39:59
model go into the terminal and I'll run rails
3:40:05
new wait rails G model not real
3:40:11
new to generate a new model for the user
3:40:17
the user is going to have probably a lot of the things that we
3:40:23
just saw on that one website like what is this name email
3:40:28
address obviously the name doesn't have to be your real name you could just do it like a username kind of
3:40:34
thing comment that's not important so the other stuff all we need is email username same thing that most apps have
3:40:41
oh and passphrase so that's one thing we might want to
3:40:46
think about this passphrase right here is a secure passphrase that will allow
3:40:53
you to encrypt if you don't have the passphrase you cannot encrypt
3:41:01
messages so do we the thing is like do we want to make the user remember their
3:41:07
password and their private key
3:41:12
probably they would have to have their private key downloaded and then remember the
3:41:21
password because I'm thinking we could use a generic password but that's probably a terrible
3:41:27
idea yeah I don't want to do something it's too stupid all right so let's just let's just say that the user is going to
3:41:33
fill out that information the username email and the
3:41:40
password uh the email should probably be unique if if you think about
3:41:47
it seeing as b/d is default now without tnd can you do bin RI as well yes that's
3:41:54
a great question actually but you don't need to so the reason that you would do those
3:42:02
differently is actually kind of funny so rails is already available globally I'm
3:42:08
pretty sure because it's like a rake task or no it's not a rake task it's just it's because you already did a gem
3:42:13
Anda rails that's why can just say rails without the bin bdev there's no Dev like
3:42:20
they wouldn't make a Dev package that's Global so you can't just say like Dev or whatever you know what I mean so you
3:42:27
could say bin rails but it's only because they have the bin stubs and that's helpful when you're using Cal
3:42:33
like if we look at the docker file down here at the bottom you'll see that it's
3:42:39
using thrust for Thruster instead of just saying thrust because if you try to do this on a server
3:42:45
that's not configured it doesn't know that it has it globally like they never
3:42:50
exposed this method globally in like the bash RC or those type of files that's
3:42:57
why you have to use the bin SL rails it's kind of more like a pain like I wouldn't even really want to do this but
3:43:02
for the dev it's just because this is just a script like a
3:43:07
shell script that's all it is it's actually running this other file pro
3:43:13
file Dev just doing these two
3:43:20
things yeah that's a great question so back in here the username
3:43:26
should probably be unique
3:43:32
too unique username unique email some sort of
3:43:37
password um Here's Where It's Tricky though
3:43:46
reals has built-in passwords
3:43:52
now has secure password let me look into
3:44:05
this so adds methods to set and authenticate against a bcrypt password
3:44:27
Dev explained and running rails local to the project thank you yeah was pretty
3:44:33
cool all right what I'm confused is with bcrypt are you allowed
3:44:41
to read like are you able to read the data or do bcrypt not do
3:44:50
that
3:45:13
bcrypt Asing is oneway function oh so I have this kind of
3:45:21
confused pgp is encryption hashing is different so the problem with bcrypt is
3:45:28
actually a good problem because every so every time you use bcrypt and you put some sort of text in
3:45:36
it's going to encrypt it it's going to encode it into a certain set of characters just like base
3:45:42
64 coding would do so quickly I just want to do some some
3:45:49
Ruby I think we have Bas
3:45:55
64 fire it the base 64 is a type of encoding
3:46:02
which allows you to code any sort of message so if you say hello world you'll see it goes into this sort of like this
3:46:09
set of characters which will always be the same for this input which is perfect for something like like passwords where
3:46:16
you want to have a secure password that nobody else can read like there's no way to get the oh except for it's different
3:46:21
with Bas 64 because you actually could decrypt this this isn't really a great
3:46:26
example obviously this doesn't have any sort of random salt so this is the worst
3:46:33
encryption it's more like encoding which is kind of cool so the difference with bcrypt is when you hash
3:46:39
it with bcrypt you're not going to be able to get the thing back so I'm going to try to use that cuz that sounds
3:46:45
pretty fun b r so we're going to need to
3:46:53
install this first we'll just do it globally and I'll go back into my Ruby
3:46:59
console by the way I'm doing IRB I love doing RB whenever I want to do Ruby outside of rails like there's no rails
3:47:06
methods but it's all just the Ruby methods which is pretty
3:47:11
fun require bcrypt now I just want to have some fun with B
3:47:24
Crypts it looks like mostly just about
3:47:30
passwords check it out I want to read this real quick why you should use bcrypt if you store us your passwords in the clear then an attacker who steals a
3:47:36
copy your database has a giant list of emails and passwords some of your users will only have one password for the email account for their banking account
3:47:43
yeah that's crazy this is what it used to be like back in the day like a hacker think about how
3:47:49
easy it is if you're a developer you accidentally left your Port open to your postest
3:47:55
database and now anybody can just do a post request so some guy just gets smart
3:48:01
and like he finds your database URL starts making requests and then boom he
3:48:06
has all your customers passwords that doesn't happen now because of bcrypt so that's what they're
3:48:13
saying it's a One Way hash so even if the guy gets it's just a list of encrypted hashes that they aren't really
3:48:20
able to figure out although technically they could have some sort of
3:48:25
AI model which just does bcrypt over and over again but I think there's like there's also a secure thing about that
3:48:33
because uh it uses some sort of like master key
3:48:40
I think maybe I'm WR about this they call it salt
3:48:46
nothing I don't really remember everything but let's try to use it real quick so we can do something like
3:48:55
this now we have a bcrypt encrypted thing you know what I'm going to do I'm
3:49:00
going to go take this and try to ask Chad gbt if it can decrypt it see how
3:49:06
smart Chad gbt is hey I just encrypted
3:49:11
this password bcrypt can you tell me what it
3:49:18
is I'm just going to pass in that unfortunately I can't decrypt a
3:49:24
bcrypt hash bcrypt is a one-way hashing algorithm designed to be irreversible so see the
3:49:30
difference between well just encoding it encoding it there's no encryption or no
3:49:37
hashing if we grabb that space 64 and then did the same code
3:49:45
my password and we get this thing you might think that that's like that looks secure but it's really not
3:49:54
secure I just encoded my password Bas
3:50:01
64 let me tell me what it means this when it's decoded it gives
3:50:08
you this yeah obviously bcrypt way better
3:50:14
and then if you just did it in the plane open that's what I was about to do I was thinking that's kind of the trick for
3:50:21
the password I need to be able to decode it just for when I go to
3:50:28
like wait what am I saying wait what am I saying right
3:50:36
now I don't need to store the password
3:50:44
well that that explains that yeah we already said this we're not going to even store these that kind of makes it a
3:50:51
lot easier because if we had stored their their private token and their
3:50:56
password that's just a recipe for disaster on a Social Security on like a encrypted platform so rather we do a
3:51:04
onetime thing we generate their tokens that they have to download they then they'll just put
3:51:11
those in themselves on the website instead us storing it cuz we want to like probably storing it that's
3:51:18
how websites like telegram they make it really easy like
3:51:23
you don't have to put in a lot of this stuff that's kind of where I'm thinking
3:51:29
like how do I want to build it obviously you go on Discord or any of
3:51:36
those other apps and I think they say it's encrypted but it's a little bit different than just this this this is pretty hardcore
3:51:43
encryption
3:51:51
wow we're almost to four hours on stream right now it's pretty crazy this is the
3:51:56
longest stream I've ever done on my tech Channel I also stream on my beat Channel
3:52:04
I've done some long streams making beats but it's a lot of fun just to be on here coding hanging out connecting
3:52:11
with the followers just random people even stopped by
3:52:50
is pretty interesting it's kind of hard to [Music]
3:52:58
understand Crypt data part three so I bet he has a bunch
3:53:04
of other tutorials so we see oh right here introducing encryption decryption
3:53:10
create a private public key pair so this is what we need
3:53:16
first of all we need to install gnupg as our gpg
3:53:27
client so actually this is probably good for the model let's generate
3:53:34
that and then migrate the database
3:53:44
and then I'm going to do the Brew install wait I don't have Brew I'm on
3:53:50
you bun to so it's probably just going to be
3:53:56
pseudo appet but I'm going to see if there's something else I have to
3:54:03
do oh yeah it's just as simple as
3:54:11
that now we have gnu PG so to generate a gpg key pair it's as
3:54:17
easy as this okay then it kind of walks you
3:54:23
through the setup so we'll start with the first one what key size do you
3:54:30
want let's do actually let's just do the default so press enter please specify
3:54:36
how long the key should be valid I'll do does not ex expire yes so it needs to instruct the
3:54:44
user ID so put your real name wow that's
3:54:50
secure but um obviously when someone ask for your real name you just come up with
3:54:55
an like you know something else
3:55:00
uh aliot you can go to chat
3:55:06
gbt give me a good fake name for mygp
3:55:15
something that sounds legit legitimate but isn't easily traceable to you wow that's really
3:55:21
helpful it's good okay go with Quinton Quinton
3:55:30
briell although you might want to remember this stuff too so you need to actually like I don't know I don't think
3:55:36
the names I think the email address is important for later
3:55:42
on we got that the comment and say no
3:55:47
comment and then you selected this user ID I'll press
3:55:54
okay please enter your passphrase to protect your new
3:56:01
key oh so it needs to be
3:56:10
better what
3:56:15
oh I guess it worked but it says like I could have a better
3:56:21
password okay cool we now were able to generate a
3:56:28
key through the terminal I don't know where it went
3:56:38
though looks like there wasn't any Keys generated here
3:56:45
so it's probably in one of these
3:56:57
places wait I don't even know where it would end up I'm g go back to that
3:57:03
guide oh okay so
3:57:09
now we can get this whoops
3:57:15
get the private Key by running this with the correct email that's what I was saying I don't
3:57:21
think the user name even is important because we just need the email and password it's kind of like o already
3:57:26
built in although it was supposed
3:57:33
to oh I think it I think it created oh look at that I have a key. pgp we have
3:57:39
it there and then to get the public key kind of the same
3:57:53
thing now we have a public key the interesting the interesting
3:57:58
thing about this is it seems like these keys are stored inside of
3:58:05
this program gpg and optional you can encode in Bas
3:58:12
64 your key perhaps to save in a local
3:58:22
environment huh I guess that kind of works like the same exact
3:58:28
way you do B 64 which I was just showing you guys about that that's
3:58:40
cool thing is this is kind of tricky
3:58:45
like that was a long process to go through on the CLI generate the key I don't know if I could automate that in a ruby script I
3:58:53
mean I probably could but there's got to be something easier it might even be built into this
3:58:58
gpg me this has been around for a long time
3:59:06
too
3:59:17
wish I could find some better docks because kind of hard to
3:59:38
read what's gpg versus pgp
3:59:46
so gpg is open source and fore oh pgp is a proprietary solution oh
3:59:54
that's crazy so you have to license pgp I've been using it I didn't know you have to
4:00:00
license it gpg is open source so why don't we just do gpg
4:00:06
instead I need to stop looking at how to do pgp then so how to
4:00:20
gpg this is open source I don't want have to pay for a license that's crazy that's why I was
4:00:26
saying we could literally build this so this costs money to use just the email and password mixed
4:00:34
with some RSA encryption looks like you can change
4:00:40
that open location so you can send it the email through template or cloud like S3 yeah I agree
4:00:47
100% although if we're really going security I think doing the one time thing is
4:00:54
pretty good pretty good idea this has been a lot of fun I think I might even take a break right
4:01:00
now but this is where I'm going to restart next time I'll look at gpg
4:01:06
encryption I do really want to create this idea because it would be fun to have a platform like this and to also
4:01:12
show you guys how to do it it'll also motivate me to keep going on live because I might just do this series
4:01:18
on the live it's a lot of fun I've learned a lot already just from
4:01:25
this one coding session we just hit four
4:01:32
hours thanks for everyone stayed I know Mason you've been here since the start you've been right with me so that's
4:01:38
crazy I really appreciate you sticking around watching me code
4:01:45
I love to keep going too I'm just like kind of tired after doing this all day I gota
4:01:52
go yeah get some food stuff but that's where I'll come back next
4:02:01
time oh I see you said I can change the output location in the commands that's really
4:02:08
cool I need to add reload to my project yeah see we all learned something new today
4:02:14
definitely look up the Hotwire live reload it's a great program and by the way I love reals 8 I
4:02:21
mean it's pretty good I haven't even got to do the deploy yet but I'll be back online
4:02:27
soon like very soon I love being on here it's been awesome day see a bit bro all right bro
4:02:35
appreciate that all right





# Título Principal (H1)

## Subtítulo (H2)

### Sub-subtítulo (H3)

Texto normal.  
Este es un párrafo con un **texto en negrita**, *texto en cursiva*, y ***ambos estilos***.

---

### Lista ordenada

1. Primer elemento
2. Segundo elemento
3. Tercer elemento

### Lista desordenada

- Elemento A
- Elemento B
  - Sub-elemento B1
  - Sub-elemento B2
- Elemento C

---

### Enlace

[Ir a OpenAI](https://www.openai.com)

---

### Imagen

![Texto alternativo](https://via.placeholder.com/150)

---

### Código en línea

El comando `ls -la` muestra archivos ocultos.

---

### Bloque de código

```python
def saludar(nombre):
    print(f"Hola, {nombre}!")















