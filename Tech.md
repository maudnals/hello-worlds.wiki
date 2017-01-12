* Deploy, so that you can try it on an HMD as early as possible. To do so: 
** I deployed the project in GitHub pages on the second day 
** I followed the simple steps at https://aframe.io/docs/0.1.0/guide/entering-vr.html 

That was it. Then, I could access the project in a mobile browser **in VR** on the URL https://maudnals.github.io/hello-worlds/

* Install Kframe, useful for text and **templating**, i.e. clean and light code.
https://github.com/ngokevin/kframe

* AFRAME uses an entity-component-system pattern
** Component: a reusable and modular chunk of data that is plugged into an entity to add appearance, behavior, and/or functionality. We attach and configure a component to an entity using an HTML attribute for a component name and a inline-style-like syntax for the properties

Src favicon http://www.favicon.cc/?action=icon&file_id=872831

## JS patterns 
Revealing module pattern.
https://toddmotto.com/mastering-the-module-pattern/
For instance, updateView() covers updateSky(), updatePlanets() and updateText().
=> Make a variable-function called renderer, only updateView needs to be exposed.
Call from elsewhere via renderer().updateView();

## Speech synthesis API
* https://codepen.io/SteveJRobertson/pen/emGWaR  
* https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis

## Learnings 
* Everything must be an entity, can't wrap stuff in a div!  
* Animations (+ transitions) are tricky, esp. visibility.  
* Document.addEventListener("DOMContentLoaded")
