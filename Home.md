C- 에는 몇 종류의 Kind가 필요한가. 

+ declarations - function or variable
+ 일반 variable 과 array 구분해서 설정해야할듯. 

'=' 는 operation인간 assign이라는 별도의 stat인가

### 변경사항

scan.c 의 reserved word 부분은 C- 에 맞게 변경

util.c에 
new\<type\>Node 함수들 추가 

print tree 를 C-에 맞게
 
배열이나 함수 선언시 type이 ID와 같은 층위에 있게하는 건 좀 생각해봐야할듯.

```
x = a[low]
```
가 안된다.


```
var         : saveName
                 { $$ = newExpNode(IdK);
                   $$->attr.name = savedName;
                 }
            | saveName
                 { $$ = newExpNode(ArrIdK);
                   $$->attr.name = savedName;
                 }
              LBRACK exp RBRACK
                 { 
/* 여기서 세그*/
                  $$->child[0] = $3;
                 }
            ;
```

해결함

---

함수 타입이 안나옴.  
파라매터로 가는 어레이 구분 안함
파라매터도 decl 표시 해야하나?
variable decl 없음  

괄호 추가해야하나. 귀찮아질거 같은데 

---

```
sel_stmt    : IF LPAREN exp RPAREN stmt
                 { $$ = newStmtNode(IfK);
                   $$->child[0] = $3;
                   $$->child[1] = $5;
                   $$->child[2] = NULL;
                 }
            | IF LPAREN exp RPAREN stmt ELSE stmt
                 { $$ = newStmtNode(IfK);
                   $$->child[0] = $3;
                   $$->child[1] = $5;
                   $$->child[2] = $7;
                 }
 
```

shift - reduce conflict
```
/*
sel_stmt    : IF LPAREN exp RPAREN stmt
                 { $$ = newStmtNode(IfK);
                   $$->child[0] = $3;
                   $$->child[1] = $5;
                   $$->child[2] = NULL;
                 }
            | IF LPAREN exp RPAREN stmt ELSE stmt
                 { $$ = newStmtNode(IfK);
                   $$->child[0] = $3;
                   $$->child[1] = $5;
                   $$->child[2] = $7;
                 }
            ;
*/
sel_stmt    : IF LPAREN exp RPAREN stmt sel_stmt_alt
                 { $$ = newStmtNode(IfK);
                   $$->child[0] = $3;
                   $$->child[1] = $5;
                   $$->child[2] = NULL;
                 }
            ;

sel_stmt_alt : ELSE stmt 
            {
              $$ = newStmtNode(ElseK);
              $$->child[0] = $2;

            }
             |";"/* Empty Rule*/
            ;
```
The ambiguity can be eliminated by introducing auxiliary
nonterminals
