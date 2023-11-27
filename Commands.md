**Arguments separator: `,`**

| Command | Args | Example | Result |
| -- | -- | -- | -- |
| `r` / `range` | [start=1]: start number <br/> [step=1]: step number <br/> [padding=0]: left-padding number | `r,1,5,3` | 001\|<br/>006\|<br/>011\|<br/> |
| `a` | [start=0]: start number <br/> [step=1]: step number | `a,0,3` | a\|<br/>d\|<br/>g\| |
| `A` | [start=0]: start number <br/> [step=1]: step number | `A,-3` | X\|<br/>Y\|<br/>Z\| |
| `uuid` | [separator="-"]: separator str | `uuid,*` | b5117aa8\*4d36\*4a2e\*b9eb\*1adb4708ab1b | 
| `UUID` | [separator="-"]: separator str | `UUID,+` | 3FE4A872+F2C6+4662+9613+6E533765476D | 
| `l` / `lower` | | `l` | AbcD -> abcd |
| `u` / `upper` | | `u` | AbcD -> ABCD |
| `df` / `del_first` | regex: regex expression **(Java)** | `df,\d` | A123bcD -> A23bcD |
| `da` / `del_all` | regex: regex expression **(Java)** | `da,\d` | A123bcD -> AbcD |
| `rf` / `rep_first` | regex: regex expression **(Java)** <br/> replacement: replacement str | `rf,\d,-` | A123bcD -> A-23bcD |
| `ra` / `rep_all` | regex: regex expression **(Java)** <br/> replacement: replacement str | `ra,\d,-` | A123bcD -> A---bcD |
| `p` / `paste` | regex: regex expression **(Java)** | Clipboard text: A,B,C<br/>Command: `p,,` | 1\|<br/>2\|<br/>3\| <br/> ↓ <br/> 1A\|<br/>2B\|<br/>3C\| |
| `rp` / `repeat` | value: str <br/> [times=2]: repeat times | `rp,*,10` |  -> ********** | 
| `pangu` | | `pangu` | 今天是2023年03月09日Thursday还有一天就放假了。-> 今天是 2023 年 03 月 09 日 Thursday 还有一天就放假了。|
| `p2m` | [n]: new line  | `p2m` | a, b:str, c=None -> {'a': a, 'b': b, 'c': c,} |
