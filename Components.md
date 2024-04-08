# Class diagram
- The components are abstracted using OOP principles. All elements follow the template on the left, as shown below:

[![](https://mermaid.ink/img/pako:eNqVVW1r2zAQ_itCIyQtTojjuE1MKWTpBoO1dLRsY_jLxVYSUVnyJBmaddlv39lubLlruw2_SXeP7h7d6c4PNFEpoxHt9R5iSQiX3EakGhLSt1uWsX5E-iswrO-50s-gOawEM_0GTkpccrfRqpBpuerNeyivw8J9-cHXvteLZSwTAcZccNhoyGpAyjVLLFeS3L6tJRWGWJblAixrHREC1mq-KlA4JHaXs1aj8tIEiEWD-NXIWtS6kJWrAehNkTFpB-boqOHpel9uQVrX9ZoLdg1225VcQeaQyBhfKmnRbkd2Ddqw9FGDzL9efrxQSeWftECpLJTcbjv7kgxxS5XlSiLcOHYxg93ZkmkLXNpdV3zBTKJ5FYpWYbkVznKjCp2w2AEkShqri8QqPWi35TVhOGqhebm9y3cf1kpfddkOnsa2jmpM_ZiS4-GwHI1Gxzi52QlRHiw3BQeZmwWeOqQf9V-UTv8SsIZAY_MVDq29Lo9S_hIXy-6dnOfK8Dbe_-S8GznXfVfjEjg7gxUmCRJ7fv4CLS7ss4WgtITy_IF4Vr3lm63Axw4w38Ij6EXdMSfnJlf2VUAhWxvPV1h3Xzef3J3lslNXKnGCa1iORxH0zrFbfp7E6ewnhvcPHxHBRDGZmgOXXq8G4YE_rMRzTBbfC25BcniF8qJDGQ0JlVQVTPDGdklMojRzKhz1_8l48YQx9WjGdAY8xeZdOY9p1ZhjGuEwZWsohI2pV6vaxlzr30wn5RVTbMdoCgqrbnYyoRFWOvNokafYbx-b80GYg_ymFE7XIEw9p9EDvaeRP_NHk9NpMD-Zz-f-OPBDj-5oNDwJR7MwDMJZEATT0B9P9h79UZnwR74fTE7D8Xx8Mpuezqe-R1nKscdc1v-j6re0_w0-YAYw?type=png)](https://mermaid.live/edit#pako:eNqVVW1r2zAQ_itCIyQtTojjuE1MKWTpBoO1dLRsY_jLxVYSUVnyJBmaddlv39lubLlruw2_SXeP7h7d6c4PNFEpoxHt9R5iSQiX3EakGhLSt1uWsX5E-iswrO-50s-gOawEM_0GTkpccrfRqpBpuerNeyivw8J9-cHXvteLZSwTAcZccNhoyGpAyjVLLFeS3L6tJRWGWJblAixrHREC1mq-KlA4JHaXs1aj8tIEiEWD-NXIWtS6kJWrAehNkTFpB-boqOHpel9uQVrX9ZoLdg1225VcQeaQyBhfKmnRbkd2Ddqw9FGDzL9efrxQSeWftECpLJTcbjv7kgxxS5XlSiLcOHYxg93ZkmkLXNpdV3zBTKJ5FYpWYbkVznKjCp2w2AEkShqri8QqPWi35TVhOGqhebm9y3cf1kpfddkOnsa2jmpM_ZiS4-GwHI1Gxzi52QlRHiw3BQeZmwWeOqQf9V-UTv8SsIZAY_MVDq29Lo9S_hIXy-6dnOfK8Dbe_-S8GznXfVfjEjg7gxUmCRJ7fv4CLS7ss4WgtITy_IF4Vr3lm63Axw4w38Ij6EXdMSfnJlf2VUAhWxvPV1h3Xzef3J3lslNXKnGCa1iORxH0zrFbfp7E6ewnhvcPHxHBRDGZmgOXXq8G4YE_rMRzTBbfC25BcniF8qJDGQ0JlVQVTPDGdklMojRzKhz1_8l48YQx9WjGdAY8xeZdOY9p1ZhjGuEwZWsohI2pV6vaxlzr30wn5RVTbMdoCgqrbnYyoRFWOvNokafYbx-b80GYg_ymFE7XIEw9p9EDvaeRP_NHk9NpMD-Zz-f-OPBDj-5oNDwJR7MwDMJZEATT0B9P9h79UZnwR74fTE7D8Xx8Mpuezqe-R1nKscdc1v-j6re0_w0-YAYw)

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
