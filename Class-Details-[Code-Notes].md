Console Text Colours:

![](https://i.imgur.com/IRmXkcW.png)

***

`class BaseUnit`

Member Variables:

* `name : String`

* `race : Race`

* `health : float`

* `energy : float`

* `luck : float`

* `panic : float`

* `meleeDmg : float` - calculated with weapon damage and Might

* `meleeAcc : float` - calculated with weapon accuracy and Might

* `crit : float` - calculated with weapon crit, and Finesse, and Luck

* `rangeAcc : float` - calculated with weapon accuracy and Finesse

* `spellDmg : float` - calculated with spell damage and Astra

* `spellAcc : float` - calculated with spell accuracy and Astra

* `sMitigation : float` - calculated with armour resistance stat and Astra

* `dodge : float` - calculated with armour dodge stat, Agility, and Luck

* `inititative : float` - calculated with Agility

* `pMitigation : float` - calculated with armour defence stat and Toughness

* `debuffRes : float` - calculated with Acuity

* `panicRes : float` - calculated with Acuity

* `healStr : float` - calculated with heal strength and Empathy

* `buffSt : float` - calculated with buff strength and Empathy

* `debuffStr : float` - calculated with debuff strength and Contempt

* `panicSpreadMit : float` - calculated with panic spread resistance, Acuity, Empathy, and Contempt

***

`class Character : BaseUnit`

Member Variables:

* `background : Background` - background for the character that helps decide base stats

* `might : float`

* `finesse : float`

* `astra : float`

* `agility : float`

* `toughness : float`

* `acuity : float`

* `empathy : float`

* `contempt : float`

***

`class Enemy : BaseUnit`

Member Variables:


***