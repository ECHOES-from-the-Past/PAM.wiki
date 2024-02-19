# Class diagram
- The components are abstracted using OOP principles. All elements follow the template on the left, as shown below:

[![](https://mermaid.ink/img/pako:eNqVVGFv2jAQ_SuWpUpQAYKQNBChSoztw6TRdYIP0xSpMokh1hw7cy5TKWO_fZdQiKEZ06JEsd-d3707n72jkY45DWgkWZ6_F2xjWBoqgk8sDI9AaEWW7w5I5UOAp5lkwMnugJYPAzBiVSDYJbDNeG3RWUnB5PTk8fuE1V7rQlWhWsxsipQraOXt9sG8D5UdfZYwBXbotZD8kUGCkRcYQm1q0_zDx6dIK0A-tH6df7IEK6WBlSGXKLdhbYplseDasOHw9MBR5EynmVbInbcupR5EhnQQUnLb7eLoFkeLrZRsJbmdzhGzMxJxgx4MO5XyYfYm1omhDISTC_arxM0k59nZfOcWm3oyYascDIvg_v4fmdzckKWQUPdXbYISP65obBRtFCv7g8lGcyI2icQPWtgWskNQkv7O27VDnmm46lComqO5A8-LsPhilwFzexQQJaRUWcNZOW0uxecIfjL7vERlBR6KdMXNedNVJK32OYjuNpTzDLudma2lvfxdbNzk15ttxjwCwp9xdZwf80V5lROJTivX2pDpj0IAU4JdKcv0sixSR9VxI_hCwkkeacNJ7YL2v-SNlv_OZmplQzs05SZlIsZrrhIVUlSA-0MDHCpeYN_KkIZqj66sAL3YqogGYAreoUUW4133ejHSYM1kjmjG1Det06MTTmmwo880cMaDntN3hr7Xv_M83x_6HbqlQbffczzX8fzR4G7gus5ovO_Ql4qh3xsPfdcdjF2v73vj0WjUoTwWoM389WYuf_s_1ea39Q?type=png)](https://mermaid.live/edit#pako:eNqVVGFv2jAQ_SuWpUpQAYKQNBChSoztw6TRdYIP0xSpMokh1hw7cy5TKWO_fZdQiKEZ06JEsd-d3707n72jkY45DWgkWZ6_F2xjWBoqgk8sDI9AaEWW7w5I5UOAp5lkwMnugJYPAzBiVSDYJbDNeG3RWUnB5PTk8fuE1V7rQlWhWsxsipQraOXt9sG8D5UdfZYwBXbotZD8kUGCkRcYQm1q0_zDx6dIK0A-tH6df7IEK6WBlSGXKLdhbYplseDasOHw9MBR5EynmVbInbcupR5EhnQQUnLb7eLoFkeLrZRsJbmdzhGzMxJxgx4MO5XyYfYm1omhDISTC_arxM0k59nZfOcWm3oyYascDIvg_v4fmdzckKWQUPdXbYISP65obBRtFCv7g8lGcyI2icQPWtgWskNQkv7O27VDnmm46lComqO5A8-LsPhilwFzexQQJaRUWcNZOW0uxecIfjL7vERlBR6KdMXNedNVJK32OYjuNpTzDLudma2lvfxdbNzk15ttxjwCwp9xdZwf80V5lROJTivX2pDpj0IAU4JdKcv0sixSR9VxI_hCwkkeacNJ7YL2v-SNlv_OZmplQzs05SZlIsZrrhIVUlSA-0MDHCpeYN_KkIZqj66sAL3YqogGYAreoUUW4133ejHSYM1kjmjG1Det06MTTmmwo880cMaDntN3hr7Xv_M83x_6HbqlQbffczzX8fzR4G7gus5ovO_Ql4qh3xsPfdcdjF2v73vj0WjUoTwWoM389WYuf_s_1ea39Q)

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
