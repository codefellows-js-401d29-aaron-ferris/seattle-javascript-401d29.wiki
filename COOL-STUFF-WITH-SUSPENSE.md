# SUSPENSE
  
Dan Abrimov Last year in the beginning of March had a speech as JSConf about new toys they were bringing out for react. The focus for the speech was how we can provide the best experience over different capabilities of internet.
  
The focus of Dan was on code splitting, and for the second half of his talk, he talked about suspense.
  
## Have I encountered suspense?

Whether you think you have or not, the liklihood is that you have. Ever seen a spinning pinwheel instead of a rendered object before it comes up? There you go!

## So what is suspense?

* A type of code splitting
* Import Suspense from React
* Wrapper for React element you want to apply it to
* Ability to pause any state update until the data is ready
* Ability to add async loading to any component
* Can wait to render whole tree when it’s ready
* If rendering takes too long, can control the loading states
  
## That sounds like more than what you told me before. Give me a better example.
  
Hold onto your britches, because this one is spicy. So when you're looking at a feed, you scroll down to see more content, and when you get to the end, it pauses for a second before loading more. That is the magic of suspense. Think of it this way: if your computer had to load EVERYTHING that was in the feed, your computer would take FOREVER, and you'd have ore than you'd ever want to read. Suspense can tell you when to load stuff, when to render stuff together, so it renders only so many stories, and when you scroll the bottom, it loads more, then renders it. 
  
## So how does this help User Experience?
  
* You know that something is loading, and you can see that it is going
* If their connection is fast, it renders everything at once, to prevent FOUS or other mishaps.
* If their connection is slow, after a delay you can tell it to render essentials, and have certain things waiting.
* The amount of things your page has to render is smaller, so your app can run faster
* This existed before, but it was hard to make happen. This makes a standard for good UX through the internet
