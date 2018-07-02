`class BaseUnit`

Member Variables:

* `name : String`

* `race : Race`

* `health : float`

* `energy : float`

* `luck : float`

* `panic : float`

* `meleeDamage : float` - calculated with weapon damage and Might

* `meleeAccuracy : float` - calculated with weapon accuracy and Might

* `criticalChance : float` - calculated with weapon crit, and Finesse, and Luck

* `rangedAccuracy : float` - calculated with weapon accuracy and Finesse

* `spellDamage : float` - calculated with spell damage and Astra

* `spellAccuracy : float` - calculated with spell accuracy and Astra

* `spellMitigation : float` - calculated with armour resistance stat and Astra

* `dodgeChance : float` - calculated with armour dodge stat, Agility, and Luck

* `inititative : float` - calculated with Agility

* `physicalMitigation : float` - calculated with armour defence stat and Toughness

* `debuffResistance : float` - calculated with Acuity

* `panicResistance : float` - calculated with Acuity

* `healStrength : float` - calculated with heal strength and Empathy

* `buffStrength : float` - calculated with buff strength and Empathy

* `debuffStrength : float` - calculated with debuff strength and Contempt

* `panicSpreadMitigation : float` - calculated with panic spread resistance, Acuity, Empathy, and Contempt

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