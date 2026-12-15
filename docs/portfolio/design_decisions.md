# Design and implementation

The introduction puts the person, HUST and AIR ahead of individual assignments. Three research directions lead to the corresponding sections on Research. Two concise ongoing studies precede the two MuJoCo views. The full gallery keeps engineering work together and gives shared resources a smaller final section. The CV draws its dates and distinctions from the same YAML as the home timeline.

## HugoBlox

The existing landing pages use local HugoBlox blocks in layouts/_partials/hbx/blocks. The profile block replaces the default two-column résumé arrangement so the author name heads the introduction. Its background uses the native Academic CV gradient_mesh renderer. Keep the two default orbs, diagonal indigo and teal wash, blur and pulse. Avoid opaque fills over this section. Reduced motion disables only the pulse. The research preview is a separate block so the mesh ends after the profile.

The homepage collection still selects featured pages by weight. The gallery groups those same bundles and reuses the portfolio view. Shared project detail, CV and Research layouts extend the theme base. The theme supplies navigation, search, appearance switch and attribution. The local get_logo_url partial unwraps the icon for structured data on the pinned kit.

## Visual language

The local stylesheet is assets/portfolio.css. The layout uses a 1120 px frame, 820 px reading measure and 760 px project articles. Georgia headings sit above system sans-serif text. Light and dark tokens use navy ink, teal links, blue for learning and warm dates for honors. Use words for status. The grid collapses at 740 px. Project scenes use 16:9 WebP, with SVG for diagrams and charts. The portrait goes through Hugo image processing.

## Reference observations

At 1440 px, [Austin Patel](https://austinapatel.github.io/) uses a compact photo and bio followed immediately by illustrated research entries. [Tyler Lum](https://tylerlum.github.io/) pairs a particularly prominent portrait with a clear technical identity. I chose an intermediate portrait size to keep the first projects close. [Mayank Mittal](https://mayankm96.github.io/) uses restrained navigation and a narrow reading column. [Shuran Song](https://shurans.github.io/) places a short profile and portrait together and uses dividers to pace sections. V2 reserves narrower lines for prose and uses more width for visual comparisons. The [Academic CV preview](https://hugoblox.com/templates/academic-cv/preview) remains the reference for the background.
