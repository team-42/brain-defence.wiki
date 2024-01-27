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