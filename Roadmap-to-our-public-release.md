This is an initial brain dump of what we're looking to have completed for Webaverse to be considered ready for our first proper public release

## To-do
- [ ] add any outstanding tasks to this list
- [ ] associate tickets with each task on this list for tracking status and accountability
- [ ] add any required details to all listed tasks to avoid ambiguity and ensure expectations are well understood
- [ ] identify any roadblocks preventing us from clearing this list

## UI
- [ ] Create enough of a UI subsystem that it is not a usability/discovery issue for the app. This is a dance between engineering, design, and playtesters.

## Demo scene (terrain system)
- [ ] We need a sufficiently interesting looking terrain, sky, grass, water, etc. for the demo scene. This is actually not a very high bar since we can just use static assets and even use third party things and still look great. However, ideally we show off a procedural generation system with this, because that is the future direction.

## Audio
- [ ] Source male voice pack to go along with the current female
- [ ] Add grunts/vocalizations on actions (e.g. sword swing)
- [ ] Select and integrate either custom or Pond5 ambiance/battle tracks
- [ ] Ensure the speech synthesis endpoint can handle the load

## Avatar animations
- [ ] Finish out corner cases in the animations system. Every interaction in the demo scene looks nice, without obvious blend glitching.

## Win condition
- [ ] The current plan is to use AI synthesis for the demo scene, so there is an overarching win condition (such as kill boss mob for XP), and the player has many options to accomplish that goal by environmental means or speaking to AIs, which help you out when asked.

## Debugging
- [ ] All objects/totums in the demo scene should function and be bug-free in their controls.

## AI subsystem (playtesting)
- [ ] The AI responses and interactions are tweaked to be fun and interesting for the audience. Tuning this will require engineering to playtest extensively. Might need community help here.

## Tokens integration
You should be able to:
- [ ] claim the token at the end of the quest
- [ ] bring your tokens into the world from your wallet

## Deployment Stability
- [ ] We should be able to handle some amount of concurrent users without crashing/being slow. This should be load tested.

## Documentation
(nice to have)
- [ ] Each totum type (e.g. glb, vrm, js) should be documented, with tutorial videos on producing content of that type. Anyone could do this in parallel.

## Vampire mode
(nice to have)
- [ ] Load an auto-world for user's wallets and tokens, via eth://contractAddress/tokenId in totum, and https://app.webaverse.com/avaer.eth on the app side.

## Homespace saving
(stretch goal)
- [ ] If would be nice if the token let you create/save your homespace using the tools.