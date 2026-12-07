# Project Journal (insert cool title here)

## Week 1

### Testing

I'm testing out markdown and trying to figure out how I want to format my journal entries. I'm thinking of making myself a template to follow so I can have more structure for writing. It'll help me know where to get started.

List of elements that might be useful to mention in a journal entry:

> Every week each team will need to deliver/present/discuss actionable items as well as determine next steps (next set of actionable items). Each team will alternate > each week with meeting either Sabine(Instructor) or Mak (TA).

> a continuous record of research, decisions, sketches, prototypes, tests, and reflections of ones individual contributions within the team context. This individual > journal will constitute a significant portion of the final grade evaluation.

- Weekly goal recap (this week I'm trying to ...)
- What did I do (show your work + decisions (pros and cons lists), tests, sketches)
- What's next (set a goal for next week)

## Week 2

### Project Brief

We received our project and client! We're doing an interactive map of the Hochelaga archipelago for Elizabeth Miller. :)

Familiarizing myself with the project proposal/brief. I took the time to look at all the provided resources (there were quite a bit!).

I especially enjoyed watching the seagull documentary! Baby seagulls are just so cute :D

![baby seagull with hearts drawn around it](/assets/babySeagull.png)

Here's my personal notes I took afterwards. We decided as a team to take 20 minutes in class to familiarize ourselves with the material so I used that time to brainstorm and jot down all my ideas about the project. I also tried to write down what I believe Elizabeth Miller was expecting of us and what kind of requirements our project should follow.

![post it with notes about the project](/assets/NotesBrief1.webp)
![post it with notes about the project 2](/assets/NotesBrief2.webp)

### In Class Team Brainstorm

As a team, we wrote down (with crayons!) our thoughts about the project. As we shared our own visions, we also drew some mockups to try and explain how we saw the end goal.

Together, we made a list of all possible features we could think of. The goal for next week at the client meeting would be to narrow down those features to 3-4 of them, depending on what our client wants to prioritize (looks, scalability, ease of editing, artistic value, educational value...)

We also noted questions we need to ask.

![Big sheet of paper with messy crayon notes](/assets/brainstorm1.jpg)
![Big sheet of paper with messy crayon notes 2](/assets/brainstorm2.jpg)

(I did the stuff in orange and some of the pencil stuff.)

Tasks for next week:

1. Find images and examples to explain the ideas we discussed in class. (this way, it'll be easier to share the vision with Elizabeth Miller)
2. Think of other questions to ask

## Week 3

### Pre-meeting Preparation

While we had already compiled some good ideas and questions to present our client with, we still decided to do a little bit of additional research mainly in finding some visual examples to explain our vision.

So task list complete!

### First Client Meeting

We got to meet Elizabeth Miller! I'm very glad she's passionate about this project, it makes the work more enjoyable. Her feedback is relevant and it seems she has a good vision of what she's expecting of this project.

![The team with Liz](/assets/FirstClientMeeting.jpg)

I was surprised when I heard her mention a museum exposition, I had not thought about using the interactive map in that kind of context. Still, it's an interesting challenge to think about since it changes the conditions a user would be using this map in.

Speaking to Lizreally helped better understand the project but also learn more about her vision and preferred aesthetics (more mature looking, artistic, poetic, minimalism... Not my usual cartoon looks and bright colours). She also placed emphasis on some elements more than others for the focus of the map (like pollution and connection).

Here are some notes taken during the meeting:

![First Client Meeting Notes 1](/assets/NotesFirstClientMeeting1.jpg)

At the end of the meeting, we also all established goals for this project. I had no idea what kind of goal she meant so I tunnel visioned on the seagulls because that's my favourite part of the project.

Our goals are:

1. Scalable (Liz should be able to add in more information and connections to the map easily without having to go edit code)
2. Seagulls (this one is mine) Connections and paths between more than one species, showing the islands through another lense than just human.
3. Learning more about the archipelago (we want to learn while creating this project)
4. Usable and functional (Tianshun just wants the map to work lollll)
5. Good user experience for the audience despite it being unfamiliar to us (museum goers)

![First Client Meeting Notes 2](/assets/NotesFirstClientMeeting2.jpg)

Tasks we've set for next week:

- Create a Figma prototype (each) to share our vision of this project
- Living Learning Contract

We'll be meeting Liz again in 2 weeks to show her our prototype and see what she has to say about it!

## Week 4

### Individual prototype

(not feeling super motivated this week so forgive the not so great quality of the journal entry)
Figma prototypes.
Here's mine: [figma link](https://www.figma.com/design/HXR2wBSDPA4UMljTZuEXiT/CART470---Interactive-Map---Arielle?node-id=0-1&t=x8yQwjSnwBa1ajMb-1)

Essentially, I wanted to depict how the connections would appear and how the information is organized. I also thought about adding a season picker so that the map could change depending on the time of the year.

### In-class prototype presentation

In class, we looked at each others prototypes and tried to come up with one united vision. We noted down the main points we wanted to keepin our final prototype here:

![Features to keep](/assets/week4Notes.webp)

Tasks we've set for next week:

- Junming will work on the united prototype to show Liz.
- Sherwin is looking at examples for the visuals of our map (watercolour effect)
- Tianshun is reaching water interactions
- Jimmy is setting up the website and looking at databases
- I'm supposed to research how we could draw the connections on web

## Week 5

### Line research

Not fun.
I found a few resources explaining how to do it but it would mostly just be canvas drawing stuff.

Jimmy chose to use React so I'll have to learn that too.

Here are the resources I used:
[How to use Canvas in React](https://medium.com/@pdx.lucasm/canvas-with-react-js-32e133c05258)
[How to draw lines on a canvas](https://www.w3schools.com/graphics/canvas_lines.asp)

![I drew a line](/assets/drewALine.png)

### Line research: adding icons?

So, the goal here is to try and recreate the lines seen in the Figma prototype. (the decorated ones with cute little icons following the line)

While I did manage to do something with triangles, the way it was achieved does not seem sustainable for our project (I created a triangle based off of a "center" point and then moved that center point along the line to draw more instances of the triangle.) This will get much more complicated once we incorporate actual icons (that have more than just 3 points) and doesn't seem very good for scalability. If Liz wants to add a new icon shape herself, it's over....

So, the line thing is on-pause for now.

We might revisit it later.

### Components and React

Jimmy made us a nice list of the required components for the website prototype. I had to take the time to learn how React works, but I think I got the hang of it for very simple tasks.

Jimmy installed Tailwind to our project, which makes it easier(?) to write css. I'm not sure if I like it or not, since I have to google every single effect I want to add, which is slowing down my process, and it also makes the code harder to follow in some ways because I'm used to everything being spelled out in long (like in the css files). It does avoid having to constantly swap tabs between css and html though, so that's good at least.

I did 2 components (the easiest ones).
I worked on the island information and the zoom buttons.
The buttons don't actually zoom in yet, but there's a bit of scaffolding set up so once we have a better idea of the layout ofour webpage, I can try and figure that out.

### Prototype Page Layout

Since Jimmy finished all the components, I tried to put together a simple page by copying the layout from our Figma prototype.

I also worked with javascript a little to make a component appear and disappear.

Note to self: remember to spell your id tags properly
(I spent 30 minnutes trying to debug when it was a misspelling...)

![Preview of the webpage](/assets/webpagePreview.png)

### Goal for next week

Well, we're meeting Liz on October 21st, so I'm assuming we'll be getting some new direction from that.

If not here are some goals I would like to accomplish for next week:

- Figure out the line thing
- Figure out the zoom buttons

## Week 6

### Zoom buttons

So, technically, I sortof did figure out the zoom buttons (I made the image of the island scale bigger or smaller and put bounds on the zoom).

HOWEVER, Tianshun already figured it out and his works on the entire map, with his water animations, so we'll be using his code for that.

So... this week has not been the most productive, its midterm season and our team kinda agreed to chill a bit this time around.

### Midterm Client Meeting

Since our meetings are scheduled every 2 weeks, we just ended up meeting with Liz 1 week early for our midterm.

We showed her what we've done so far and got some good feedback.

Most importantly, she wants the visual style to look more united. Currently, we have mutliple different aesthetics that are clashing with each other. There's a cutesy-minimalistic UI thing, pirate look, more digital/classic web interface and colourful artsy watercolour.
(It's kind of all our individual styles but not coordinated at all). We decided to have Sherwin fix this, as Liz seemed to like his vision the best. He'll be making a figma prototype that will give us the visual direction we need.

I'm thinking something that leans more into the artsy watercolour look but also with hints of the pirate.

### Lines

This is still a work in progress. I would like to get it done this Wednesday though. I'll be working from home and hopefully use the entire class time to advance on the website!

## Week 7

### Lines (again)

Using the help of Claude (the AI), I got some lines to appear on the website. Essentially, I give a start point, end point and control point. The control point "pulls" on the line to get it to curve.

Then, the code will place a given image every x steps. (The distance between images is given as another parameter called spacing).

![A line of arrows going down a webpage](/assets/lines.png)

Since I'm using AI for this, I'm really trying to make sure I understand what's happening in the code. So I like to leave lots of comments for myself (but also my teammates!) so if ever anything needs to be changed, it is easy to do so.

I also checked and made sure the lines are clickable (they are) and set up a function for that. Currently, it just says an alert, but the goal is to have it open an information panel or lead to the connected island (not sure how we're organizing that yet, I'm not too fond of putting information behind hovers because of mobile).

### Lines Editor

This time I got the built in VSCode AI chat to help because I had no idea how to connect components together.
It's actually pretty simple now that I look at the code, we can just import a component into another component (I didn't know you could next things, you learn something new everyday I guess).

The editor's goal is to have Liz be able to add or remove connection lines between islands. Right now, the editor is separate from everything else, so it only serves to visually add lines on the page (and then gets erased when the page is refreshed).

While I did the css for the layout, I think the colours and visual style can change to be better adapted to the Figma prototype Sherwin has made for us.

![Form to add new lines and multiple lines of arrows on a webpage](/assets/linesEditor.png)

### What's next?

Next up for the lines, I want to add a way to remove connections. For this, maybe we should go for a list display of all the connections?

I think I need to actually sit down and think of the design of this, because I've just been jumping straight into coding without considering how things will mesh together.

We need a back-end design and I need to refocus and identify what it is we actually want Liz to be able to edit and change.

I think my team has come up with most of the individual parts for our website, so next up we just have to start putting things together, linking to the database and adding the styling.

## Week 8

### Reevaluating goals

Tianshun did the connections line thing T_T

I think I will focus more on visual design, so making some Figma prototypes and maybe editing the CSS rather than doing code.

### Monday work session

I've come to the realization I work much better when I'm with other people in regards to group projects. There's lesssecond-guessing myself and wondering if the team would approve because they're literally there to check and approve in real time.
That's why I decided to schedule an online meeting where our team can work together.

I mostly worked with Sherwin, although Jimmy was there as support too. Tianshun and Junming were unavailable but that's ok since I mostly wanted Sherwin there to ensure I respected his visual guide. Hopefully this way the project looks more cohesive and has one main aesthetic rather than a bunch of separate parts.

### Website Styling

We started off trying to style the website.

We thought adding more islands in to make the main map page would be a good way to start but unfortunately the Island component and code is very complicated. I gave up after an hour of messing around, I think this is best left to Tianshun (since he made that part, he would know best how to edit it) or Jimmy (our top programmer).

I moved on to work on the Islands List. Together with Sherwin, we styled it up and made it pretty. It unfortunately is not mobile friendly, to do that I think we would have to make it collapsible, but I rather focus on the desktop version for now, as deadlines are approaching and it is looking more and more difficult to get anything done on time.

![List of Islands on a cardboard background](/assets/IslandList.png)

The CSS organization has been a bit frustrating to work with, since we have 3 different files that may or may not be overriding each other. Tailwind is NOT helping the situation, I have to look at multiple places to change one thing, and I always need to look up the tailwind way of css, which slows down the worflow (both me and Sherwin are used to regular CSS). Finally, there's also some inline CSS in the components and HTML that also needs to be reviewed so.... It's taking longer than predicted to style the website.

We then moved on to styling the Preview of the Islands, but we'll have to review that, as Jimmy told us later on that we don't have enough space on the database for 3 images (oops, should have remembered that earlier).

![Island Preview website component, styled](/assets/IslandPreview.png)

### Figma Design of Admin Page

After considering styling the zoom controls, we decided to move away from coding and turn to designing. In Figma, we designed an admin interface that would allow Liz to add new islands and connections to the database/website. We followed Jimmy's requirements, since he knows best how the database integration would work and how information should be organized.

![Admin main page](/assets/adminDesign2.png)

![Admin Island Edit page](/assets/adminDesign.png)

### Ditching the Connection Lines Editor

We're getting rid of the connection lines editor. It's heavy on the database and seems like more work than necessary. It feels like a useless feature, since this level of control might feel like too much to Liz. I'm not sure editing how the lines curve is that important.

Instead, we'll think of a way to generate the lines automatically (but only in focus view) by dividing up the 270 degrees and just making the lines shoot out from there.

We also won't be adding any connection lines to the overall map view (with all the islands) because it causes a lot of issues when we want to add new islands.

As deadlines approach, we're cutting out lots of features to try and hopefully reach a workable end result, rather than a mess of unconnected elements.

### What's next

I'd like to try and style the zoom controls. Right now they're in slider form, but I want to try and make them into buttons like my original zooms and Sherwin's design. They should be smaller and out of the way. This would help the Island Preview breather a little better too.

I'm a bit worried since the looks of the controls are tied with their functionality but hopefully the code will be editable?

We meet with Liz on Wednesday, so she might provide us with some new direction, but I'm thinking we just need to continue to try and assemble everything together.

Jimmy is kinda struggling in his database intergration and looking through everyone else's code so I hope I'll be somewhat able to help out?

Unfortunately, next weekend half our team is doing a game jam so I'm not sure how productive we'll all end up being...

## Week 9

### Meeting with Mak

The team has been made aware all our parts look really disjoint. Mak is right, we should most definitely work on that, which is why we're planning on organizing an additional meeting to review our visual style and make sure everyone is on the same page.

Mak also told us we should think about how this will be displayed in a museum setting.
While our team is kinda overwhelmed just trying to have something functional, it probably would be good to come up with some ideas.

I'm just not sure when we'll have the time to do that...

And if we do come up with something, we probably won't be able to incorporate it into our website in time. (It'll have to be more of a pitch or proposal than an implemented final result)

### Meeting with Liz (again)

We met again with Liz to let her know where the project is at.
She reallyyy liked the Credits page and its aesthetic, so we'll be trying to emulate that style in the other parts of our website too.

She seems to gravitate more towards mature visuals, with muted colours and fancy serif fonts.

The island placement was a big puzzle for our team. We had no idea how to position islands if they are added afterwards. We suggested a grid, but Liz explained it would be better to have something somewhat geographically accurate (positionally), so that the audience knows where islands are situated in relation to each other.

However, their depiction and size can still remain abstract. It might even be better not to follow real life proportions, since Montreal would take the center spot again (being so big in comparison) and Liz wants to emphasize the importance of all the islands.

So, we'll be trying to place as many islands into the website as we can, so Liz won't have to go and place them herself later down the line.

Liz also said she wanted to film a behind the scenes video and will be asking us questions about the process. Not sure if I should lie and say everything went great or tell the truth and complain. I feel like there's a nice middle ground somewhere for that.

### The great Figma Meeting

Coordinating the visual style.

We need to make sure the whole team knows where we're going and NOT to stray.

With the limited time left, we can't get distracted by fancy new features, we need to get everything done and make it look cohesive and united.

We agreed on copying the credit's style, while still keeping the paper textures and watercolour effects from our initial design.

![Screenshot of the figma design](/assets/Figma.png)

Jimmy drew all over it to split up the components and organize the different parts. We split the work amongst ourselves from there.

I really hope this meeting was productive and that we'll be able to finish this project with minimal hiccups from now on.

### My assigned tasks

I'll be reworking the islandList component to include the language picker and other nav elements.

I'm also going to create the Island Component and try my best to figure out how best to label the islands without the title being illegible or in the way.

Gamejam went good btw hehe

## Week 10

### The Island List Component

I worked a bit with Sherwin since he gave me the assets needed to modify the component according to the figma design.

I copied the nav code to do the links between the different pages(like the credits and intro). I think it looks very nice now!

I learnt some new things with css transitions and animations, so that the component could slide up and tuck away if the audience pressed the button.

It was a challenge to get it to tuck away nicely, since the size of the component (height) would resize dynamically with the screen, making it very difficult to determine it's final position, when it is tucked away.

After a lot of frustration messing in the CSS, I turned to AI.

Yep. We are at the point in the semester where I can no longer spend 3 hours trying to understand condescending people on stack overflow....

Anyways, AI came up with a simple way to size it dynamically (which frankly, I should have been able to come up with too).

Here's what it looks like now:

![Island list newly styled](/assets/IslandList2.png)
![Island list tucked away](/assets/islandList3.png)

There's still the pop ups to deal with, but I was going to wait to meet up with my team so we can decide whether we keep them or not (since they're not in the figma design).

![Island list's pop up open](/assets/islandList4.png)

### Island Component

Attempted to work off of Sherwin's orginal island component, since the ones used in the currents code was wayyy too complicated for me to understand.

I learnt about states and got the island to toggle between 2 images just like our plan.

I also worked on adding the label with the island name!

![Green watercolor island with the word placeholder across the middle](/assets/placeholderIsland.png)

### Leaflet Map

I have received an example map!!! With helpful comments!!!

So... I actually started out really well, and was able to get a map going, without the markers. Unfortunately, as I kept trying to get the markers to work with my Island Component, react doesn't react well to Leaflet.

After some arguing with AI and some helpful suggestions from a friend, I realized there's a specific version of Leaflet that works with React.

So I got that.

I used AI to incorporate everything, I did my best to leave comments above almost every line to try and teach myself what was happening, but also to hopefully guide Jimmy when he's going to do the database integration.

### Next

We have our meeting with Liz on the 25, so she'll be able to give us some feedback.
I think I'll mainly be focusing next week on CSS and maybe some data organization, to make sure everything that needs to go in the database is split up correctly.
Not sure what Sherwin's progress is like, but if he needs help, I might work on some icons alongside him.

## Week 11

### Rough start

I think it is time I vent a little so forgive my unprofessionalism here.

Remember how hard I tried to get the Leaflet map to work? I also stated multiple times in team meetings that that was what I was going to work on + I sent progress pictures and messages in our discord server to let people know what I'm working on + we share a github...

Well, it seems that effort was fruitless as my other teammates decided to work on features that either override what I worked on or are just plain incompatible.

Which, would not have bothered me as much if they let me know ahead of time. THere's a lack of communication here that is very frustrating because I'm not sure why I lost their trust. Why do they no longer trust my work, and how do I make it better?

It feels like everything I do is redone, and if I'm that useless in the programming department, I'd rather just be told directly so I could focus my efforts on something more productive rather than waste time on something that will inevitably be overriden and erased.

### The Disastrous Client Meeting

Just want to preface that our client is wonderful and the disaster was not her fault.

There has been a very big pivot in the direction of our map.
We are now going for a realistic map look, and removing all of the watercolour visuals.

While Liz did ask for our opinion on it, I was too emotional to be able to respond maturely, so I kept to myself the whole meeting (yeah, I need to work on that, I know...). She did notice the tension though and was really kind about it, trying to encourage the team and let us know how great our work is.

I disagree with the change, but since it is nearing the end of the semester, an argument would be unhelpful. It is best to just get this project over with.

I also am well aware my abilities and productivity is behind on my other teammates, I take a lot of time to do very little, so my opinion doesn't hold as much weight, since I'm not the one who will be doing most of the work anyways.

Liz gave us some cookies though so that was a nice ending.

### What now

I'm pretty upset our agreed design wasn't followed since it does put a wrench in my plans and schedule but it can't be helped.

We split up tasks again, and Jimmy decided I should work on the information preview for the islands.

I think that will be good for me, since it's pretty separate, and it is one of the last surviving elements from our original figma (so I can still try and use our design to guide me).

We set up a meeting for Sunday, so I can work alongside Jimmy to hopefully get the database connected too.

### The Island Preview Sidebar

This time, I'm working directly in other people's code, so I've enlisted the help of my buddy copilote to help decipher things I don't understand, but also to find what certain variables mean or where some code connects to (there's a lot of files at this point in the project).

For this task, I'm in a Discord call with Jimmy sharing my screen (I need all the help I can get).

I used the inspector to find out what the sidebar was named, and to find the correct file to edit.

I then went through the code, made sections with comments and tried to understand what was going on.

Turns out most of it was svg drawings, so I shoved it in a region block and hid it from view.

That helped a lot since I could now only focus on the database stuff.

With Jimmy's wonderful drawings and some explanations from Copilote (I argue with the AI more than I should), I successfully connected the database to the component.

![Jimmy's sketch explaining variables](/assets/jimmySketch1.png)
![Jimmy's sketch explaining props](/assets/jimmySketch2.png)

I tried to follow our agreed upon figma design, while mixing in the new style and keeping others code intact.

In the end, I was really proud of what I managed to do!

I tried to incorporate Sherwin's assets in a new way, so they don't go to waste too.

(The watercolour images are not going to be used, they are placeholders right now to actual site pictures of the location).

I filled out some random info into the database for testing.

![Sidebar](/assets/sidebar1.png)
![Sidebar](/assets/sidebar2.png)
![Sidebar](/assets/sidebar3.png)
![Sidebar](/assets/sidebar4.png)

The language thing isn't completely set up yet, since we need a way for the audience to change it, so right now it can be manually changed in the code with a variable.

I made dropdowns for the connections. I put placeholder icons to match our figma. I asked Sherwin if he could make me some nicer ones. I also took care of what happens when Liz chooses to disable some islands or connections (they don't display or show a little error message). I wanted Sherwin to also make me a visual for that, but my other two teammates have a very specific style they want to get to, so they told him not to make anything (no icons either).

I have no idea what they're planning, since they don't really share anything, but I have a feeling they will be changing up my work.

Let it be known I actually tried to do stuff on this project, even if nothing I do ends up in the final result lol.

### Final thoughts

We were suggested to do a minigame using Sherwin's watercolour islands. I said no.

I'm setting boundaries now.

I no longer have the time to spare to work on things that won't be used in the project, so I have decided that from now to the presentation date, I will only be working on asset intergration (specifically Sherwin's drawings and Liz's data/descriptions/images). Anything else I'm not doing. (unless I am asked very very nicely)

No idea how this project will turn out but it's out of my hands now!

I just hope Liz likes it.

## Week 12

### Database links

This was done quickly in class, but from Junming's code I took data from the database and restructured it into datastructures he wanted to work with.

Thanks to what I did previously, I was able to re-use some code and save some time.
I just had to make sure I was naming the new "connection" object correctly with all the parameters, so that when Junming uses it in his code, everything meshes properly.

### I did nothing this week

Ok so, I really did not work on the project anymore than that for this last week. (I did finish my 20 page report for that class I wanted to drop though!)

For this journal entry, I think I'll be going over the entire semester, seeing what I learnt, what I'm proud of and what I can do better next time.

### What I learnt

#### React.js

This was my first time ever using React and the transition was a bit rough for me. I kept trying to do regular javascript and being stumped by React's fancy rules. (states...)
Since this was a team project, I also couldn't use my regular coding technique of writing a bunch of nonsense until it works, I actually had to try and keep things clean and organized (there may still be some garbage commented out here and there...)
I think this will be useful for me, as I've failed a job interview for not knowing React before. Maybe if I try applying again I'll pass this time!
I think what was the most useful with React was the connection dropdown previews (don't look for them on the final, they're not there). From that small part, I was able to understand how components can be re-used and dynamicall change depending on the content of the website. Very cool not having to hardcode every connection and filling the code file with a bunch of copy pasted elements!

#### Tailwind

This was also a new tool. And I am confident in saying I do not like it. While it could be practical in different contexts, it was not for this project. I feel like it was overwhelming to constantly have to look up the Tailwind version of CSS rules, and also fighting overrides coming from all over the place.
This project could probably have benefitted from a few well-organized common css files, where there would be less struggle trying to find what is overriding what.
I did make good use of the inspector function on my browser for that though!

#### Database integration!

This was unexpected. In all my previous projects, I always stayed far far away from the database as it was a very scary thing. Thanks to Jimmy's help however, I was able to connect it to React components, and it actually wasn't as complicated as I thought (probably thanks to Jimmy's great set up work). I think with this it has helped me overcome my fear of databases and I can more confidently incorporate them into future projects.

#### Using AI

While I've used AI in programming projects before, this semester has really taught me that sometimes you just need to give up. While I could have tried to continue doing everything manually and reading every line of code, AI can do it faster.
I found 4 ways to use AI in ways that don't hurt my personal ego as much:

1. Finding things
   Asking AI to find where some code is, or where certain functions are called is very usesful and saves a lot of time. Since this was such a big project AND I didn't write most of the code present, finding things was much more difficult than on personal projects. AI was able to quickly go through the files and give me exact line numbers of things I was looking for.

2. Explaining code
   This is helpful when I see new terms or programming expressions I have never seen before. I've really tried going through Stack Overflow for this, but AI is much more agreeable and helpful, I can ask follow up questions and argue with it directly when its being unhelpful.

3. Solving errors
   This was a big one. Sometimes a simple spelling error can take hours to debug. With AI, I can at least solve the simpler errors. Some logic ones are more difficult for AI to solve, but copilote is pretty skilled.

4. Step by step breakdowns
   Sometimes, it is hard to know where to start. Especially when there are so many different components that all have to be connected together and functions I'm not sure belong where. With AI, I can ask it to make me a step-by-step breakdown of what should be done first, how components should be integrated with each other and where I should write certain functions. (I used this for my Leaflet map attempt).
   This works +-, since the project changes a lot week to week, I was not always able to follow every step, but AI isn't my boss so I can disobey it when I need to.

#### The importance of communication

yeah... see what can be done better next time section...

### What I'm proud of

Let's be positive here!

I'm proud of learning database integration because of how much I used to avoid it.

yeah that's about it.

Proud I survived the semester!!!

### What can be done better next time

#### Communication

I think we really should have planned out our project better right at the start. The moment we split up to each do our own thing was when the project started to fall apart.

Nobody had the same vision for this project, and despite our efforts to make things match, it never worked out.

I think we should have spent much longer on ideation and creating clearer mockups. That way, we could have divided the work up more fairly, and we wouldn't have had as many integration issues.

UML diagrams and all the things we learnt in software engineering could also have helped with the project structure. Our files are very messy and some connections are rough. Making a class diagram (even just a sketch) could have helped the team understand how the different components would mesh together, allowing us to work together rather than against each other.

There was also just a lot of overall frustration and anger on my end. I think I should have used class time to get into arguments more. Group discussions usually ended up with everyone nodding and agreeing with me, yet next week they would have done the opposite of what we agreed on. If I had been less shy and started up more arguments, maybe we could have gotten to hear different opinions and we could have found better compromises or solutions.

Outside of class, I think we should also have scheduled some team work meetings. While I did do a lot of cowork with Jimmy, it could have been beneficial to have the others be there too, so we could help each other out and be more aware of what each of us are doing.

Finally, task distributions could have been better.

I think my skillset is not programming, so it may have been nice to have gone for a more artistic and less techy-programmy approach.
I feel like our team focused very hard on the technical programming side of things, leaving only Sherwin on asset creation. Perhaps we could have come up with a better initial idea that would have better represented the team's skills...

### yep

I think the final website looks beautiful, but I can't say I had anything to do with it. While I did work hard on something this semester, my final contribution to the website has been very little. I did learn new things though, so it wasn't all for nothing!

And of course, I hope Liz loves the website!
