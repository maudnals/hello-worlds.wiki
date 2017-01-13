## Support
~~Warning: ES6 must be supported.~~

## Workflow
Wanted to try it on an HMD as early as possible. To do so: wifi IP/correct port -> Can be seen in HMD and debugged in chrome's remote debugging. 

## Text
Installed Kframe, useful for text and **templating**, i.e. clean and light code.
https://github.com/ngokevin/kframe
Caution: not compatible with AFrame's latest version (0.4).

## About A-Frame
//aframe.io/docs/0.1.0/guide/entering-vr.html
AFRAME uses an entity-component-system pattern.
Component = a reusable and modular chunk of data that is plugged into an entity to add appearance, behavior, and/or functionality. We attach and configure a component to an entity using an HTML attribute for a component name and a inline-style-like syntax for the properties.  
A-Frame Learnings + tips/workarounds: 
* Everything must be an entity, can't wrap stuff in a div!  
* Animations (+ transitions) are tricky, esp. visibility.  
* Mobile browsers bug on .append() --> can not really append elements dynamically. So first create them, then set the attributes dynamically.
* Feedback on fuse: http://stackoverflow.com/questions/41490513/a-frame-cursor-with-visual-feedback

## JS patterns 
Revealing module pattern.
https://toddmotto.com/mastering-the-module-pattern/
For instance, updateView() covers updateSky(), updatePlanets() and updateText().
=> Make a variable-function called renderer, only updateView needs to be exposed.
Call from elsewhere via renderer().updateView();

## Speech synthesis API
* https://codepen.io/SteveJRobertson/pen/emGWaR  
* https://developer.mozilla.org/en-US/docs/Web/API/SpeechSynthesis
* To change the voice: http://stackoverflow.com/questions/21513706/getting-the-list-of-voices-in-speechsynthesis-of-chrome-web-speech-api

## JS learnings
* Document.addEventListener("DOMContentLoaded")

## Perf
A simple img size reduction + jpg compression (check visually if works - used 75% jpg compression in sketch export)
=> load time went from 5s to 1s.