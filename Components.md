# Class diagram
- The components are abstracted using OOP principles. All elements follow the template on the left, as shown below:

[![](https://mermaid.ink/img/pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg?type=png)](https://mermaid.live/edit#pako:eNqVVG1r2zAQ_itGUEiKE-I4bhMTClmyD4O1dLSwMfzlIiuNqCx5kgzN2uy37-y8WOrSbjM2tu4e3z16TnfPhKqckZRQAcYsODxoKDIZ4JVzzajlSgb3H3aWBhNYVpQCLAued9b6Ams1X1Zo7AV2U7LWo8o6BIjZEfHraGtRq0o2qTqgH6qCSdsx3e7Ovc2km32-Bmnd1Csu2C3YtW-5gcIhUTA-V9JiXM92C9qwfO9B5t-uPy8UbfIHLVAqCzW3e29fkiFuropSSYQbJy7q6a_mTFvg0m5884IZqnkjReuw3Arnd6MqTVnmAKiSxuqKWqU77bbCowzdFlrW27v--Gml9I3PtvNa252qGYkyEpz3evVXv3-Oi7uNELA8UNqV4GBzq8Bzh_Te_1Xp_C-CHQkcY77DoY3n86jtb3Gx7MmpeakMb_X-p-S-cm563-MSmE5hiUUCaq-u3qDFhT3ZCEpLqM8fiJPuNX9YC3xsB-stwgCzqEfm1NyUyr4LqGQb43SH-fu6--LurJReXynqiGtYiUcR9MaJW79e6TR9QXn_yJEGWCgmc3Pgcna2A-GBP_yJ5ziY_ai4BcnhHcozjzIGEoo2HRzgbdcsMFRp5nQ4-v-T8ewVYxKSgukCeI6jtEmeEcyEWpEUP3PQjxnJ5BZxUFl1t5GUpNjGLCRVmeMw3U9ekq5AGLSWIL8r5a1J-kyeSBqNo_7wchRPLiaTSTSIoyQkG5L2LpL-OEniZBzH8SiJBsNtSH42IaJ-FMXDy2QwGVyMR5eTURQSlnOcINf72V-_tr8BjILaSg)


# Explanation
- In an .mei file, the structure of a neume and syllable are as follows:
```xml
<!-- Example of an Aquitanian chant -->
<score>
  <scoreDef xml:id="...">
    <staffGrp xml:id="...">
      <staffDef n="1" lines="1" notationtype="neume" xml:id="...">
    </staffGrp>
  </scoreDef>

  <syllable xml:id="...">
    <syl wordpos="i" con="d" xml:id="...">pa</syl>
    <neume xml:id="...">
      <nc loc="1" xml:id="..."/>
      <nc loc="1" xml:id="..."/>
      <nc loc="2" tilt="ne" xml:id="..."/>
    </neume>
    <neume xml:id="...">
      <nc loc="4" xml:id="..."/>
      <nc loc="4" xml:id="..."/>
      <nc loc="5" tilt="ne" xml:id="..."/>
      <nc loc="2" xml:id="..."/>
    </neume>
  </syllable>
  <!-- more <syllable> elements -->
</score>
```
- From the structure above, we can "encapsulate" the neume and syllable into classes, following OOP principles. The classes are as follows:
  - `Syllable` for the `<syllable>` element, which contains:
    - `syl` for the `<syl>` element
    - NeumeComponent for all the `<nc>` elements. Due to two different notation types, we have 2 classes (below). Each class contains different attributes and methods, while both inherit same attributes such as `xml:id` and `tilt`, and methods such as `highlight()`.
      - `NeumeComponentAQ` for the Aquitanian notation
      - `NeumeComponentSQ` for the Square notation
