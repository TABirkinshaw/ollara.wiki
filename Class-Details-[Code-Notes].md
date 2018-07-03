`class BaseUnit`

Member Variables:

* `name : String`

* `race : Race`

* `health : float`

* `energy : float`

* `luck : float`

* `panic : float`

* `MeleeDamage : float` - calculated with weapon damage and Might

* `MeleeAccuracy : float` - calculated with weapon accuracy and Might

* `CriticalChance : float` - calculated with weapon crit, and Finesse, and Luck

* `RangedAccuracy : float` - calculated with weapon accuracy and Finesse

* `SpellDamage : float` - calculated with spell damage and Astra

* `SpellAccuracy : float` - calculated with spell accuracy and Astra

* `SpellMitigation : float` - calculated with armour resistance stat and Astra

* `DodgeChance : float` - calculated with armour dodge stat, Agility, and Luck

* `Inititative : float` - calculated with Agility

* `PhysicalMitigation : float` - calculated with armour defence stat and Toughness

* `DebuffResistance : float` - calculated with Acuity

* `PanicResistance : float` - calculated with Acuity

* `HealStrength : float` - calculated with heal strength and Empathy

* `BuffStrength : float` - calculated with buff strength and Empathy

* `DebuffStrength : float` - calculated with debuff strength and Contempt

* `PanicSpreadMitigation : float` - calculated with panic spread resistance, Acuity, and Contempt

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