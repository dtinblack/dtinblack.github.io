---
layout: post
title: "A Swiss Roll and a Mathematical Surprise"
date: 2026-11-26
categories:
  - Mathematics
tags:
  - mathematics
  - problem-solving
image: /assets/images/cakes-and-maths.jpg   
image_alt: "Explaining a mathematical theorem through baking."
image_artist: "Aliaksandra Tsesarskaya"
image_source: https://www.saatchiart.com/en-gb/print/Painting-Cupcake-s-colorful-dessert/1635258/10672159/
redirect_from:
  - /cakes-and-maths
---
Sometimes an important mathematical insight can pop up where you least expect it. One such example is in baking.

Imagine you are preparing cakes for an important party. You buy some [Swiss rolls](https://en.wikipedia.org/wiki/Swiss_roll), which are cakes shaped like soft cylinders. But when you get them home, they look a bit boring, so you decide to slice them up and dip the cut faces in either white or dark chocolate.

But there is a problem. Your best friend wants a slice that has one face covered in white chocolate and the other in dark chocolate. Of course, the practical solution is to set aside a slice with differently coloured faces for them. But suppose you didn't want to do that, yet still wanted to guarantee that there would be at least one slice with different coloured faces. What could you do?

Rather than carrying out lots of experiments, which would leave a trail of slices dripping in chocolate, you decide it would be better to establish some rules that guarantee at least one slice has differently coloured faces.

First, place the slices side by side in a row, with their cut faces touching. This leaves just two exposed faces: one at each end of the row.

The rules you come up with are as follows:

1. The exposed face at the beginning of the row is white.
2. The exposed face at the end of the row is dark.
3. Where two slices touch, their touching faces must be the same colour.

The third rule is important: it means the chocolate colour continues uninterrupted across the joins.

But can you *prove* that these rules will always guarantee that at least one slice has differently coloured faces?

Suppose, for the sake of contradiction, that your friend cannot find a slice they like.

That means every slice must have either two white chocolate faces or two dark chocolate faces.

Now start at the left-hand end of the row. Following rule 1, the first exposed face is white.

Because the touching faces must have the same colour, according to rule 3, the colour carries through each join. Therefore, every slice must have white chocolate on both faces.

Consequently, the colour must remain white all the way along the row. But, according to rule 2, the last exposed face must be dark! That is a contradiction.

In other words, we have reached two conclusions that cannot both be true: the last face must be white, but it must also be dark.

Therefore, our original assumption must be wrong.

We have proved that your friend will find a slice they like without examining any of the slices individually. It doesn't matter whether you have 10, 100 or a million slices; there will always be at least one slice with differently coloured faces.

The essential idea is this: we start with white chocolate and finish with dark chocolate. Somewhere along the way, the colour must change. Since the colour can change only within a slice, at least one slice must have differently coloured faces.

This is a powerful idea in mathematics. Sometimes, before we can find the answer to a problem, we first need to prove that an answer must exist. This approach appears in many areas of mathematics, including an important result known as [Sperner's lemma](https://en.wikipedia.org/wiki/Sperner%27s_lemma), which is closely connected to [fixed-point theorems](https://en.wikipedia.org/wiki/Fixed-point_theorem).

Next time you are baking, put aside the practical aspects of what you are doing and mix in a little imagination. You never know; it may turn out to be a fundamental mathematical insight!
