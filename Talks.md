## Talk: Bram van Dammen @bramus
- front end developer
- Eigen bedrijf
- VRT 
- Blog bram.us

The cascade is the algorithm that determines the winner from a group of competitors 

De cascade bepaalt via verschillende stappen:

Origin and importance
De origin met een hogere prioriteit heeft een hogere importance. Normal user agent declarations -) Normal user declarations -) Layers -) Normal author declarations -) animation declarations -) Important author declarations-) important layers -) important user declarations -) important user agent declarations -) transition declarations 

Context 
For normal rules the outer context wins and for important the inner context wins

Element attached styles
Alles wat in een style attribute zit is zal winnen

Layers 
You get to slice up some styles in several layers. 
The cascade are bepaalt by order of appearance 
@layer reset {}
Base
@layer components {} 
Utilities. Utilities wins

Maximaal 1 Anonymous layer

Predefined layer order @layer reset, base, components, utilities. Unaltered styles hebben altijd de hoogste prioriteit

Externe css files kunnen ook in layers gezet worden

Specificity 
The declaration met de hoogste specificity wins. 
(A,B,C) id’s, pseudo (bij :is, :not, :has telt de hoogste), normale selectoren. CSS Specificity calculator link, specificity package npm 

Order of appearance 
The last one in declaration order wins


## Talk: Nils Binder
- css wizard
- 9elements
- Blog

David Carson magazine designs ‘Raygun’

Final CodePen: https://codepen.io/enbee81/pen/dypOZqP?editors=1100

My Personal Website (forgot to show this): https://ichimnetz.com/

9elements website: https://9elements.com/

Nils his blogposts: https://9elements.com/blog/author/nils/

Border-radius tool: https://9elements.github.io/fancy-border-radius/

