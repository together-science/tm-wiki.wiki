<a name="multichar"></a> 
## Variable names and other identifiers

By default, together.math uses single-character variables like "x", "y", "a" etc., and also single-greek letter names like "alpha" The "Allow multi-character variable names" setting in both the document settings and each section's settings makes it possible to switch that, so you can use variable names like "mass" or "position" or "length". 

BUT: This comes with a tradeoff. When multi-character names are allowed, together.math doesn't know whether "ax" is the product of "a" and "x", or another variable named "ax". It will always interpret these as a variable name. Consequently, if you want to write something like 

"ax^2 + bx + c"

in multi-char mode, you need to insert space between the names:

"a x^2 + b x + c". '

This is subtle and hard to see. We recommend sticking with single-character mode. We switched the default to single-character because we made this mistake too often, and we should know better!

<a name="units"></a> 
## Units included in together.math

together.math includes an understanding of all [SI](https://www.nist.gov/pml/owm/metric-si/si-units), in many but not all scales, and many useful imperial units. These can be enabled in document or section settings. 

To work with other units, declare them as variables in terms of the units below.

### SI Base units
* A: ampere
* cd: candela
* K: kelvin
* kg: kilogram
* m: meter
* mol: mole
* s: second

## Derived units
* Bq: $\frac1s$ (Becquerel)
* C: $1 A*s$ (Coulomb)
* F: $1 \frac{A^2}{kg * m^2 * s^4}$ (Farad)
* GHz: 1000000000*s^(-1)
* GJ: 1000000000*kg*m^2*s^(-2)
* GOhm: 1000000000*A^(-2)*kg*m^2*s^(-3)
* GOmega: 1000000000*A^(-2)*kg*m^2*s^(-3)
* GW: 1000000000*kg*m^2*s^(-3)
* GeV: (801088317/5000000000000000000)*kg*m^2*s^(-2)
* Gy: m^2*s^(-2)
* H: A^(-2)*kg*m^2*s^(-2)
* Hz: s^(-1)
* J: kg*m^2*s^(-2)
* L: (1/1000)*m^3
* MHz: 1000000*s^(-1)
* MJ: 1000000*kg*m^2*s^(-2)
* MOhm: 1000000*A^(-2)*kg*m^2*s^(-3)
* MOmega: 1000000*A^(-2)*kg*m^2*s^(-3)
* MPa: 1000000*kg*m^(-1)*s^(-2)
* MV: 1000000*A^(-1)*kg*m^2*s^(-3)
* MW: 1000000*kg*m^2*s^(-3)
* MeV: (801088317/5000000000000000000000)*kg*m^2*s^(-2)
* N: kg*m*s^(-2)
* Ohm: A^(-2)*kg*m^2*s^(-3)
* Omega: A^(-2)*kg*m^2*s^(-3)
* Pa: kg*m^(-1)*s^(-2)
* S: A^2*kg^(-1)*m^(-2)*s^3
* Sv: m^2*s^(-2)
* T: A^(-1)*kg*s^(-2)
* T_G: 273*K
* TeV: (801088317/5000000000000000)*kg*m^2*s^(-2)
* Torr: (166653/1250)*kg*m^(-1)*s^(-2)
* V: A^(-1)*kg*m^2*s^(-3)
* W: kg*m^2*s^(-3)
* Wb: A^(-1)*kg*m^2*s^(-2)
* am: 0 // todo: fix
* au: 149597870700*m
* bar: 100000*kg*m^(-1)*s^(-2)
* cm: (1/100)*m
* degC: K
* eV: (801088317/5000000000000000000000000000)*kg*m^2*s^(-2)
* fm: (1/999999999999999)*m // todo:fix
* ft: (381/1250)*m
* g: (1/1000)*kg
* hPa: 100*kg*m^(-1)*s^(-2)
* in: (127/5000)*m
* kA: 1000*A
* kF: 1000*A^2*kg^(-1)*m^(-2)*s^4
* kHz: 1000*s^(-1)
* kJ: 1000*kg*m^2*s^(-2)
* kN: 1000*kg*m*s^(-2)
* kOhm: 1000*A^(-2)*kg*m^2*s^(-3)
* kOmega: 1000*A^(-2)*kg*m^2*s^(-3)
* kPa: 1000*kg*m^(-1)*s^(-2)
* kV: 1000*A^(-1)*kg*m^2*s^(-3)
* kW: 1000*kg*m^2*s^(-3)
* k_B: (1381/100000000000000000000000000)*K^(-1)*kg*m^2*s^(-2)
* kat: mol*s^(-1)
* keV: (801088317/5000000000000000000000000)*kg*m^2*s^(-2)
* km: 1000*m
* kmol: 1000*mol
* l: (1/1000)*m^3
* lambda: (125671/8888160)*m
* lb: (45359237/100000000)*kg
* lbf: (2224111/500000)*kg*m*s^(-2)
* lm: cd
* lx: cd*m^(-2)
* mA: (1/1000)*A
* mF: (1/1000)*A^2*kg^(-1)*m^(-2)*s^4
* mJ: (1/1000)*kg*m^2*s^(-2)
* mN: (1/1000)*kg*m*s^(-2)
* mOhm: (1/1000)*A^(-2)*kg*m^2*s^(-3)
* mOmega: (1/1000)*A^(-2)*kg*m^2*s^(-3)
* mPa: (1/1000)*kg*m^(-1)*s^(-2)
* mSv: (1/1000)*m^2*s^(-2)
* mTorr: (166653/1250000)*kg*m^(-1)*s^(-2)
* mV: (1/1000)*A^(-1)*kg*m^2*s^(-3)
* mW: (1/1000)*kg*m^2*s^(-3)
* mbar: 100*kg*m^(-1)*s^(-2)
* meV: (801088317/5000000000000000000000000000000)*kg*m^2*s^(-2)
* mg: (1/1000000)*kg
* mile: (201168/125)*m
* min: 60*s
* mm: (1/1000)*m
* mmol: (1/1000)*mol
* mph: (1397/3125)*m*s^(-1)
* muA: (1/1000000)*A
* muF: (1/1000000)*A^2*kg^(-1)*m^(-2)*s^4
* muJ: (1/1000000)*kg*m^2*s^(-2)
* muOhm: (1/1000000)*A^(-2)*kg*m^2*s^(-3)
* muOmega: (1/1000000)*A^(-2)*kg*m^2*s^(-3)
* muPa: (1/1000000)*kg*m^(-1)*s^(-2)
* muSv: (1/1000000)*m^2*s^(-2)
* muV: (1/1000000)*A^(-1)*kg*m^2*s^(-3)
* muW: (1/1000000)*kg*m^2*s^(-3)
* mug: (1/1000000000)*kg
* mum: (1/1000000)*m
* nF: (1/1000000000)*A^2*kg^(-1)*m^(-2)*s^4
* nOhm: (1/1000000000)*A^(-2)*kg*m^2*s^(-3)
* nOmega: (1/1000000000)*A^(-2)*kg*m^2*s^(-3)
* nSv: (1/1000000000)*m^2*s^(-2)
* nV: (1/1000000000)*A^(-1)*kg*m^2*s^(-3)
* ng: (1/1000000000000)*kg
* nm: (1/1000000000)*m
* oz: (45359237/1600000000)*kg
* p: (166653/62500)*kg*m^(-1)*s^(-2)
* pF: (1/1000000000000)*A^2*kg^(-1)*m^(-2)*s^4
* pOhm: (1/1000000000000)*A^(-2)*kg*m^2*s^(-3)
* pOmega: (1/1000000000000)*A^(-2)*kg*m^2*s^(-3)
* pm: (1/1000000000000)*m
* psi: (6894757/1000)*kg*m^(-1)*s^(-2)
* rad: 1 (radian)
* sr: 1 (steradian)
* yd: (1143/1250)*m
