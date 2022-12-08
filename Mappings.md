## Unity Scene 
1. Add the Unity project in `polaris/unity/` to Unity Hub
2. Open `polaris/unity/EskySettings.json`, to include your headset offsets and update your `"displayWindowSettings"` to suit your monitor + headset display layout.
3. Open the Unity project.
4. Open the polaris~ scene: `polaris/unity/Assets/Scenes/Experiences/polaris_study.unity`

## Hand Menu
polaris~ features a hand menu that shows to the right of the the left palm when it is facing the participant. The button toggles streams of particles from the users hands.

## Particles
The particle streams make use of the PureData patch located at `polaris/unity/Assets/StreamingAssets/PdAssets/polaris_study_hands/main.pd`. Feel free to open that up and check out the mappings.

## Orbs
The orbs make use of the PureData patch located at `polaris/unity/Assets/StreamingAssets/PdAssets/polaris_study_sphere/main.pd`. Feel free to open that up and check out the mappings. ParticleForcefields are active on the floating Orb GameObjects, which means that the hand particles flow in interesting ways between the orbs.

More contextual information about musical parameter mappings can be found in the publication and blog for this project. Additionally, the NIME presentation and experience demonstration provides audio-visual aid in understanding the parameter mappings.

<div align="center">
<br>

[![Publication](https://img.shields.io/badge/Publication-NIME-green?style=flat-square&logo=readthedocs&logoColor=white)](https://doi.org/10.21428/92fbeb44.8abb9ce6)

[![Project](https://img.shields.io/badge/Project-Blog-blue?style=flat-square&logo=jekyll&logoColor=white)](https://sambilbow.com/projects/polaris/)

[![{Presentation}](https://ytcards.demolab.com/?id=eCdQku5hFOE&title=Presentation&lang=en&timestamp=1655660340&background_color=%230d1117&title_color=%23ffffff&stats_color=%23dedede&width=250&duration=548 "Presentation")](https://youtu.be/eCdQku5hFOE)
[![{Demonstration}](https://ytcards.demolab.com/?id=lCBgMs8ULj0&title=Demonstration&lang=en&timestamp=1634924340&background_color=%230d1117&title_color=%23ffffff&stats_color=%23dedede&width=250&duration=529 "Demonstration")](https://youtu.be/lCBgMs8ULj0)

</div>