Collapsing Cookies into Black Holes
===================================

This is an article about physics
directly inspired by [this `minutephysics` video](https://www.youtube.com/watch?v=brmjWYQi2UM).

The most common (and most spectacular) way of forming a black hole is during a supernova.
The star runs out of fuel.
With nothing to fuse anymore,
there's nothing preventing gravitational collapse,
which compresses the nucleus of the star into a small object.
The shockwave ejects the outer layer into outer space.
If the start had enough mass to begin with,
this small astronomical object becomes a black hole.

But there is another, less glamorous way of forming a black hole:
simply adding more "stuff" to some existing object.
The intuition is as follows.
With a sphere of radius `r` and mass `M`,
the gravitational pull at the surface of the sphere is proportional to `M/r^2`
(i.e. increases with the mass, but decreases with the _square_ of the radius).
But, as long as the density remains constant,
the mass itself is proportional to `r^3`.
This means that if we keep the density constant and enlarge the radius
(i.e. we add more of the same "stuff" to the sphere)
the gravitational pull at the surface will be proportional to the radius `r`,
meaning it will increase.
At some point,
the escape velocity at the surface will be large enough that not even light can overcome it;
this is the point where our sphere becomes a black hole.

Well,
the thing I want to make a black hole of,
is,
obviously,
cookies.
Specifically,
the chocolate chip cookies that we clicked on so much.

Density of Cookies
------------------

Getting authoritative and accurate measurements of chocolate chip cookies on the internet
is notoriously difficult.

The first result on Google for "density of chocolate chip cookies"
is [this page from Aqua-Calc](https://www.aqua-calc.com/page/density-table/substance/chocolate-blank-chip-blank-cookies-coma-and-blank-upc-column--blank-708423080653).
This page lists this as the description of "CHOCOLATE CHIP COOKIES, UPC: 708423080653".
UPC is Universal Product Code, i.e. barcode.
[If we track this barcode](https://www.upcitemdb.com/upc/708423080653),
we learn that the product name is "Firenza Chocolate Chip Cookies All Natural Mix";
i.e. a cookie _mix_, rather than actual, baked cookies.

The most prominent paper on this subject is
[this 1980 article by Hwang and Yakawa](https://doi.org/10.1111/j.1365-2621.1980.tb06563.x).
The researchers took measurements of "one variety of cookies obtained from a local supermarket";
the density of the cookies was determined to be `0.5259g/cm^3`.
They further measured in detail cookies manufactured in the bakery where the study was conducted.
But none of the cookies measured by them are _chocolate chip_ cookies;
the closest one is Cookie II,
which is made "of sugar, fat, and cocoa bases"
(Hwang and Yakawa, 1980, page 1400).

And scrolling down towards more results was equally unrewarding,
with none of the pages actually citing the sources of their numbers.

Fine, I will do it myself
-------------------------

I went to a local supermarket and bought five different chocolate chip cookies,
from three different brands.
(These are industrialized chocolate chip cookies,
but since I want to make a black hole with them,
it is actually a good thing that they can be mass-produced.)
I used a ruler I had lying around to measure the diameter of the cookies to within 0.1cm.
Because cookies are not exactly circular,
I measured the diameter twice for each cookie, in orthogonal directions,
kinda like measuring the two axis of an ellipse.
Then I split the cookies in half and measured the thickness approximately at the middle of the cookie.
In total, 38 cookies were measured;
the averages are as follows.

|            | Diameter | Thickness | Calculated volumes | Weight | Calculated Density |
|------------|----------|-----------|--------------------|--------|--------------------|
| Cookie I   | 5.4cm    | 0.85cm    | 19.5cm^3           | 10g    | 0.51 g/cm^3        |
| Cookie II  | 5.3cm    | 0.83cm    | 18.3cm^3           | 10g    | 0.55 g/cm^3        |
| Cookie III | 5.2cm    | 0.88cm    | 19.0cm^3           | 10g    | 0.53 g/cm^3        |
| Cookie IV  | 5.0cm    | 0.91cm    | 18.2cm^3           | 10g    | 0.55 g/cm^3        |
| Cookie V   | 5.0cm    | 0.86cm    | 17.1cm^3           | 10g    | 0.58 g/cm^3        |

These figures are rounded to two decimal places for thickness and density,
one decimal place for diameter and volume,
and nearest integer for the weight.

The average density, rounded to three decimal places, is 0.544 g/cm^3,
which is the value I will use in the remainder of the article.

I'm modeling cookies as cylinders.
A priori this would mean that I would have to scale down that density
to account for [packing problems](https://en.wikipedia.org/wiki/Sphere_packing);
but the cookies will crumble,
so I will assume that our sphere of cookies has a uniform density of about 544 kg/m^3.

Was the previous section just an excuse for me to go buy and eat a bunch of chocolate chip cookies?
-------------------------------------------------------------------------------------------

No, of course not. It was all in the name of Science™.

I encourage you to replicate my experiment and report your numbers too.

The Schwarzschild Radius of Cookies
-----------------------------------

With a density of `d kg/m^3`,
a sphere of radius `r` meters will have volume `4/3 pi r^3` cubic meters
and thus mass of `M = 4/3 pi r^3 d` kilograms.
The [formula for the escape velocity](https://en.wikipedia.org/wiki/Escape_velocity#Calculation)
at the surface of our sphere is

    sqrt(2 G M / r),

where `G = 6.6743 * 10^(-11) m^3/kg/s^2` is the universal gravitational constant.
This will match the speed of light `c` precisely if

    sqrt(2 G M / r) = c
    2 G M / r = c^2
    r = 2 G M / c^2.

This number is the [Schwarzschild radius](https://en.wikipedia.org/wiki/Schwarzschild_radius)
of our object.
Plugging in `M` gives the equation

    r = 2 G * 4/3 * pi * r^3 * d / c^2.

Grouping the term `r` then gives

    r = c / sqrt(8/3 * G * pi * d).

Plugging in `c = 299792458 m/s`, `G = 6.6743 * 10^(-11) m^3 / (kg*s^2)`, `pi = 3.14159`
and the density `d = 544 kg/m^3` calculated above
gives us about `r = 5.4 * 10^11 m` for radius at which our sphere of cookies collapses into a black hole.

To calculate the _number_ of cookies,
we go back to the mass equation `M = 4/3 pi r^3 d`.
The mass of this sphere is about `3.66 * 10^38 kg`,
and given that each cookie weighs about 10g,
we need `3.66 * 10^40` (i.e. **36.6 duodecillion**) cookies to make our black hole.
