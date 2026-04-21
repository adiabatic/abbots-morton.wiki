# Design notes

Starting with the Bold or Black version seems like the winning play — it’ll be the hardest to get right for tight, closed loops like in `e` and `·No`.

## Decisions

- The font’s primary inspiration will be “it looks like it was written with a pen”. No serifs.
- Ascenders and descenders will be almost twice as tall, if not twice as tall, as the x-height.

## Unanswered questions

- How tall should ascenders and descenders be? How do we measure this? The top of the stroke (varies by font weight), or the middle of the stroke?
- Is it OK to have Short letters extend above the Short height and below the baseline, at least a little bit, some of the time?
- Should the cap height be as high as the ascender height? (Probably not.)

# Inspiration

- [Monaspace Radon](https://lettermatic.com/custom/monaspace-case-study#:~:text=FIG.%206,-—%20Each%20of%20the) (extra-large blobs of ink on the ends)
- SF Pro Rounded / SF Compact Rounded (look at your watch)
- [Zed](https://www.typotheque.com/blog/zed-a-sans-for-the-needs-of-21century) (rounded)
- [The Manual](https://www.quikscript.net/quikscript-manual.pdf#page=13) (“Here are two ways of writing the same words. Which is written with fewer strokes of the pen?”)

(I tried looking at cursive Hebrew fonts, but they all cut down the tall things and end up looking like unicase text)

## ChatGPT’s contributions

### Readable typefaces with short x-heights

- [Garamond](https://en.wikipedia.org/wiki/Garamond) — sample: [Adobe Garamond on Adobe Fonts](https://fonts.adobe.com/fonts/adobe-garamond)
- [Bembo](https://en.wikipedia.org/wiki/Bembo)
- [Caslon](https://en.wikipedia.org/wiki/Caslon) — sample: [Adobe Caslon on Adobe Fonts](https://fonts.adobe.com/fonts/adobe-caslon)
- [Janson](https://en.wikipedia.org/wiki/Janson) — sample: [Janson Text on MyFonts](https://www.myfonts.com/collections/janson-text-font-linotype)
- [Ehrhardt](https://en.wikipedia.org/wiki/Ehrhardt_(typeface)) — sample: [Ehrhardt MT on MyFonts](https://www.myfonts.com/collections/ehrhardt-mt-font-monotype-imaging)
- [Baskerville](https://en.wikipedia.org/wiki/Baskerville) — sample: [Baskerville PT on Adobe Fonts](https://fonts.adobe.com/fonts/baskerville-pt)
- [Centaur](https://en.wikipedia.org/wiki/Centaur_(typeface)) — sample: [Centaur on MyFonts](https://www.myfonts.com/collections/centaur-font-monotype-imaging)
- [Palatino](https://en.wikipedia.org/wiki/Palatino) — sample: [Palatino Nova on MyFonts](https://www.myfonts.com/collections/palatino-nova-font-linotype)

### Where else a typeface gets readability

> * **Strong ascenders and descenders.** That gives words a more varied silhouette.
> * **Good letter differentiation.** Letters are not just big; they are distinct.
> * **Comfortable spacing and rhythm.** The line has a lively, easy texture instead of a flat block.
> * **Familiar text conventions.** Many traditional book faces are tuned for sustained reading, not for maximum apparent size.
> * **Appropriate use conditions.** They are often intended for print or larger text sizes, where a low x-height is less of a handicap.

> So a low x-height is not a problem by itself. It mainly becomes a problem when combined with things like:

> * text set too small,
> * poor printing or low screen resolution,
> * tight spacing,
> * weak counters,
> * too much stroke contrast.

### Rounded, professional-looking fonts

Rounded terminals can look very professional when the underlying skeleton is disciplined and the rounding is restrained. The references below are the ones I’d study first.


#### Most useful core references

* [[FF DIN Round](https://www.myfonts.com/collections/ff-din-round-font-fontfont)][ff-din-round] — one of the best models for “technical but softened.” It was redrawn rather than simply rounded off, which helps it keep a disciplined structure while feeling more approachable.
* [[Avenir Next Rounded](https://www.myfonts.com/collections/avenir-next-rounded-font-linotype/)][avenir-next-rounded] — a strong reference for polished, restrained softening.
* [[Gotham Rounded](https://www.typography.com/fonts/gotham-rounded/overview)][gotham-rounded] — good for sturdy, urban proportions with softer endings.
* [[SF Pro Rounded](https://developer.apple.com/fonts/)][sf-pro-rounded] — excellent UI inspiration, especially for pairing with rounded interface elements.
* [[Cera Round](https://type.today/en/cera_round)][cera-round] — a good example of geometric precision made warmer through circular stroke endings and softly rounded corners.

#### Slightly warmer brand references

* [[Proxima Soft](https://www.marksimonson.com/fonts/view/proxima-soft/)][proxima-soft] — a useful modern branding reference that keeps the underlying Proxima structure while softening the finish.
* [[Sofia Soft](https://www.myfonts.com/collections/sofia-pro-soft-font-mostardesign)][sofia-soft] — a cleaner geometric direction with careful spacing and kerning.
* [[Trade Gothic Next Soft Rounded](https://www.myfonts.com/collections/trade-gothic-next-soft-rounded-font-linotype)][trade-gothic-next-soft-rounded] — good if you want some editorial or advertising bite, especially because it includes normal, condensed, and compressed widths.
* [[Museo Sans Rounded](https://www.exljbris.com/museosansrounded.html)][museo-sans-rounded] — slightly more expressive, but very useful for studying display behavior.

#### Historical/context references

* [[VAG Rounded](https://www.monotype.com/fonts/library)][vag-rounded] — useful for lineage; a classic corporate rounded sans.
* [[Caslon Rounded](https://commercialtype.com/about/collections/caslon_rounded)][caslon-rounded] — worth studying historically; often cited as the first typeface with rounded terminals.
* [[Feature Display](https://type.today/en/feature_display)][feature-display] — a reminder that rounded terminals are not just a sans-serif move.

#### Easy open-source references

* [[Nunito](https://fonts.google.com/specimen/Nunito)][nunito] and [[M PLUS Rounded 1c](https://fonts.google.com/specimen/M+PLUS+Rounded+1c)][m-plus-rounded-1c] — both are useful open-source references for studying rounded-terminal behavior in more accessible families.

#### What to pay attention to

The details worth borrowing are the terminal radius, how open the apertures stay, whether the rounding is applied everywhere or only at selected cuts, and how dots, punctuation, and numerals follow the same logic. In the strongest examples, the professionalism comes from a rational skeleton first and soft endings second.

[ff-din-round]: https://www.myfonts.com/collections/ff-din-round-font-fontfont
[avenir-next-rounded]: https://www.myfonts.com/collections/avenir-next-rounded-font-linotype/
[gotham-rounded]: https://www.typography.com/fonts/gotham-rounded/overview
[sf-pro-rounded]: https://developer.apple.com/fonts/
[cera-round]: https://type.today/en/cera_round
[proxima-soft]: https://www.marksimonson.com/fonts/view/proxima-soft/
[sofia-soft]: https://www.myfonts.com/collections/sofia-pro-soft-font-mostardesign
[trade-gothic-next-soft-rounded]: https://www.myfonts.com/collections/trade-gothic-next-soft-rounded-font-linotype
[museo-sans-rounded]: https://www.exljbris.com/museosansrounded.html
[vag-rounded]: https://www.monotype.com/fonts/library
[caslon-rounded]: https://commercialtype.com/about/collections/caslon_rounded
[feature-display]: https://type.today/en/feature_display
[nunito]: https://fonts.google.com/specimen/Nunito
[m-plus-rounded-1c]: https://fonts.google.com/specimen/M+PLUS+Rounded+1c

