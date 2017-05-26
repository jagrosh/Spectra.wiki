While the `%roleme max` command can be used to assign a maximum number of roleme roles any user can have, it is possible to have multiple maximums based on the content of the roles' names. Instead of including an integer maximum, use the format `max:name|max2:name2|max3:name3` etc. Note: This does not change which roles are available to be added; check `%roleme list` to see the list of added roleme roles.

### Examples
**Role names**: `Red Color`, `Blue Color`, `Green Color`, `Gamer`, `Coder`<br>
**Desired Result**: Users can assign themselves one of the "Color" roles, and as many of the other roles as they want<br>
**Command**: `%roleme max 1:Color`<br>
<br>
**Role names**: `Team 1`, `Team 2`, `Team 3`, `Warrior`, `Magician`, `Archer`<br>
**Desired Result**: Users should be able to assign themselves one of the Team roles, and one of the class roles<br>
**Command**: `%roleme max 1:Team|1`<br>
<br>
**Role names**: `Cool`, `Fun`, `Funky`, `Happy`<br>
**Desired Result**: Users should be able to assign themselves to two of the roles (no special max needed)<br>
**Command**: `%roleme max 2`<br>
<br>
**Role names**: `Mario [Brawl]`, `Link [Brawl]`, `Pikachu [Brawl]`, `Mario [Melee]`, `Link [Melee]`, `Pikachu [Melee]`<br>
**Desired Result**: Users should be able to assign themselves one brawl role and one melee role<br>
**Command**: `%roleme max 1:Brawl|1:Melee`