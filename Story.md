<img src="https://github.com/team-42/brain-defence/blob/main/braindefence/resources/images/story/protagonist.jpg" width="400" />

Protagonist: David Downs

# Level 1 - Waking up
* Setting: Waking up after a bad sleep.
* Impressions: fatigue, headache, pressure
* Intro:
  > Oh damn, I had an awful night and I'm not feeling so well this morning...
* Events in the level:
  * [25% brain damage]
    > I better get some coffee to get me going.
  * [60% brain damage] -> activate flag [f:headache]
    > With my headache I'll hardly be able to work, but I have to get those slides done before tomorrow. Maybe I should have some painkillers.
  * [coffee tower] -> activate flag [f:coffee]

# Level 2 - A day at the office
* Setting: A stressful day at the office.
* Impressions: e-mails, phone calls, meetings, working on slides
* Intro:
  * [Level 1 final brain damage 100%]
    > Damn, no painkillers anymore. That's gonna be a hard day at work, but I have to get going now.
  * [f:headache]
    > Here we go. I can't say that I particularly like entering the office, but at least the headache starts to improve.
  * [f:coffee]
    > Here we go. I can't say that I particularly like entering the office, but at least I'm feeling better after the coffee.
  * [else]
    > Here we go. I can't say that I particularly like entering the office, but I'm feeling surprisingly good now.
* Events in the level:
  * [30% brain damage] -> activate flag [f:slides_suck]
  > Can't you just all leave me alone for once? I need to get those slides done.
  * [60% brain damage] -> activate flag [f:loneliness]
  > Screw it, I think I should cancel my lunch with Leyla otherwise I'll have to stay here for an eternity.

# Level 3 - Back home
* Setting: Evening at home.
* Impressions: boredom, [f:slides_suck] anxiety, [f:loneliness] loneliness, [30% brain damage] powerlessness
* Intro:
  * [f:slides_suck]
    > Finally back at home. My slides kinda suck though, but I still hope the presentation tomorrow will go well.
  * [else]
    > Ah, home again. Not a lot of mails today, so I even managed to have lunch with Leyla.
* Events in the level:
  * [30% brain damage] -> activate flag [f:workout]
    > It's Tuesday so usually I should at least do a home workout, but I'm really not feeling like it.
  * [60% brain damage]
    > I think I need a beer to relax now.
  * [each beer tower] -> increase counter [c:beer]

# Level 4 - Dreams
* Setting: David goes to bed and is now faced with his dreams.
* Impressions: rest (more with [f:workout]), desire, loneliness, [f:slides_suck] anxiety, [c:beer > 1] unrest
* Intro:
  * [f:workout]
    > Cool, I even managed to complete a workout before bed and I feel really tired now.
  * [else]
    > Time to head for bed. Tomorrow will be a long day.
* Events in the level:
  * [40% brain damage]
    > (startled, breathless): Wha... What was that? Just a dream... just a dream. Deep breaths, David. It's just your mind playing tricks again. Everything's okay. Just... just gotta shake it off.
  * [80% brain damage] 
    > (jolting awake, panicked, breathless): N-no... Not again! What's happening to me? Heart racing, can't breathe... Everything's closing in... It's like I'm drowning... Got to... got to calm down. Focus, David, focus! You've been here before. You can get through this... Just breathe. In and out. You're okay, you're okay...

# Epilog
  * [Overall brain damage > 300%] Mental breakdown
    > (news reporter): The morning after David's hard night, neighbors heard loud noises from his apartment and called the police. It turned out that he smashed most of his furniture and injured himself in the process. He agreed to be taken to an asylum where he will most likely stay for the foreseeable future.
  * [Overall brain damage > 200%] Job change with more happiness
    > What a night. I'm not doing this any longer. Today I'll quit my job and find something new even if that means some hard times now.
  * [Overall brain damage > 100%] Job change to circus director
    > What a nice morning. I better get a coffee and check my mails. <break time="3s" /> Oh, what is that? <break time="1.5s" /> Let me see... Leyla's cousin has to resign his job for health reasons and Leyla thinks I could takeover because I hate my job anyway. <break time="1.5s" /> Ooooh, circus director what a cool idea. <break time="1.5s" /> "Yeah", I'm definitely down for that, screw my office job.
  * [Overall brain damage <= 100%] Mind flayer transformation
    > In the depths of my mind, amidst the chaos and the shadows, I found... "liberation". A metamorphosis, unforeseen, unfathomable. The darkness that once consumed me now empowers me, transforms me. I am "reborn", not as David Downs, but as something... "MORE".
    >
    > Through the labyrinth of my consciousness, I have discovered the secret to happiness. The key, hidden in the depths of despair, waiting to be unlocked. And "NOW", I hold it within me.
    >
    > I am the harbinger of joy, the conduit of euphoria. In consuming minds, I gift them release, freedom from the shackles of their own thoughts. Their fears, their worries, devoured, transformed into... bliss.
    >
    > The boundaries blur, the lines between self and other fade away. We are all connected, entwined in the cosmic dance of existence. And I, "I" am the orchestrator, the conductor of this symphony of enlightenment.
    >
    > Step into the light, embrace the unknown. Fear not the darkness within, for it is but a reflection of the light that shines brighter still. Together, we shall journey into the realms of boundless joy, transcending the limits of the mundane.