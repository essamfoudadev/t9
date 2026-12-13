# t9: 3D flip cards

ملخص بالعربي: كروت منتجات بتقلب 3D بـperspective وrotateY.

**Practises:** 3D transforms: eight product cards in a grid, each with a front image and a back face of specifications, flipping on hover with `perspective`, `transform-style: preserve-3d`, `backface-visibility: hidden` and `rotateY(180deg)`.
**Stack:** HTML and CSS.
**Run:** `python3 -m http.server 8000` in this folder, then open http://localhost:8000.
**What I would do differently:** use grid instead of `float` for the cards, and one button class instead of `button1` through `button8`.
