## 8. Macroinstructions

"macro" 명령으로 새 명령어(instruction)을 만들 수 있다.

```assembly
  macro null
    db 0
  end macro

  null            ; "db 0" is assembled here
```

매크로명령어(macroinstruction)은 매개변수를 가질 수 있다.

```assembly
  macro lower name,value
    name = value and 0FFh
  end macro

  lower a,123h    ; a = 23h
```

매개변수보다 인수가 적으면 값이 없는 매개변수는 빈값을 가지게 된다.

식별자가 '?'로 끝나면 대소문자 구별이 없음을 나타내고, '*'로 끝나면 반드시 값이 주어져야 한다. ':'를 하고 기본값을 줄 수 있다.


```assembly
  macro prepare name*,value:0
    name = value
  end macro

  prepare x       ; x = 0
  prepare y,1     ; y = 1
```

인수에 ','가 있으면 전체를 '<', '>'로 감싸야 한다.

```assembly
  macro data name,value
    name:
    .data db value
    .end:
  end macro

  data example, <'abc',10>
```

'&'로 끝나는 매개변수는 나머지 모든 인수에 대응한다.

```assembly
  macro id first,rest&
    dw first
    db rest
  end macro

  id 2, 7,1,8
```

매개변수 앞에 '`'를 붙여서 사용하면 대응 인수 값이 문자열로 인용된다.

```assembly
  macro text line&
    db `line
  end macro

  text x+1        ; db 'x+1'
```

"local" 명령으로 매크로명령어 안에서만 유용한 변수를 만들 수 있다.

```assembly
  macro measured name,string
    local top
    name db string
    top: name.length = top - name
  end macro

  measured hello, 'Hello!'        ; hello.length = 6
```

재정의되는 심볼 안에서 참조되는 심볼은 이전값을 가진다.

```assembly
        macro zero
                db 0
        end macro

        macro zero name
                label name:byte
                zero
        end macro

        zero x
```

매크로명령어 이름이 ':'로 끝나면 재귀호출이 가능하다.

```assembly
        macro factorial: n
                if n
                        factorial n-1
                        result = result * (n)
                else
                        result = 1
                end if
        end macro
```

"macro" 명령은 다른 매크로 명령 안에 내포될 수 있다.

```assembly
        macro enum enclosing
                counter = 0
                macro item name
                        name := counter
                        counter = counter + 1
                end macro
                macro enclosing
                        purge item,enclosing
                end macro
        end macro

        enum x
                item a
                item b
                item c
        x
```

매크로명령어가 "macro"나 "end macro" 명령 자체를 사용할 때는 "esc" 명령을 사용한다.

```assembly
        macro xmacro name
                esc macro name x&
        end macro

        xmacro text
                db `x
        end macro
```

'!'로 끝나는 매크로명령어는 if 조건 블록 안에서도 동작한다.

```assembly
        macro proc name
                name:
                if used name
        end macro

        macro endp!
                end if
                .end:
        end macro

        proc tester
                db ?
        endp
```

"end if" 명령은 "end.if" 매크로명령어에 대응한다.

```assembly
        macro proc name
                name:
                if used name
        end macro

        macro end?.proc!
                end if
                .end:
        end macro

        proc tester
                db ?
        end proc
```

'?' 하나는 특별한 매크로명령어로 각 줄을 인수로 모든 줄에 대해 호출된다.

```assembly
        macro comment? ender
                macro ?! line&
                        if `line = `ender
                                purge ?
                        end if
                end macro
        end macro

        comment ~
                 Any text may follow here.
        ~
```

## 9. Labeled macroinstructions

```assembly

```
