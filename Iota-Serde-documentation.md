As you may have seen on the [Casting-API-documentation](https://github.com/walksanatora/HexTweaks/wiki/Casting-API-documentation) alot of arguments labeled `Iota` well heres where I explain them. 

# the `iota$serde` field
this field is what tells hextweaks how to turn the lua table into a hexcasting iota. in most cases the format should be exactly like ducky peripherals. <br>
example:
```json
{
  "iota$serde": "hextweaks:pattern",
  "startDir": "SOUTH_EAST",
  "angles": "deaqq"
}
```
is ~~hexxy~~ Hermes Gambit. for most iota types they are directly copied format-wise from ducky

# but I can take iotas from hex to cc but not put them back
correct. that is because they are either<br>
A. too dangerous for you to be allowed to do that (gates, entity iotas)<br>
B. have no cc->hex setup<br>
for most addons it will be B.<br>
the reason you can do hex->CC is because there is a catchall incase it cannot convert the iota. and that catchall is just dumping the NBT and sending it to CC.<br>