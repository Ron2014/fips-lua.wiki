```c
/* statlist -> { stat [';'] } */

##

/* stat -> ';' (empty statement) */
/* stat -> ifstat */
/* stat -> whilestat */
/* stat -> DO block END */
/* stat -> forstat */
/* stat -> repeatstat */
/* stat -> funcstat */
/* stat -> localfunc | localstat */
/* stat -> labelstat */
/* stat -> retstat */
/* stat -> breakstat */
/* stat -> 'goto' NAME */
/* stat -> exprstat */

##

/* ifstat -> test_then_block [ELSE block] END */
/* whilestat -> WHILE cond DO block END */
/* block -> statlist */
/* forstat -> FOR (fornum | forlist) END */
/* repeatstat -> REPEAT block UNTIL cond */
/* funcstat -> FUNCTION funcname body */
/* localfunc -> LOCAL function NAME body */
/* localstat -> LOCAL NAME {',' NAME} ['=' explist] */
/* labelstat -> (skipnoopstat) '::' NAME '::' */
/* retstat -> RETURN [explist] [';'] */
/* exprstat -> suffixedexp (func | assignment) */

##

/* test_then_block -> [IF | ELSEIF] cond THEN block */
/* cond -> expr */
/* fornum -> NAME = exp1,exp1[,exp1] forbody */
/* forlist -> NAME {,NAME} IN explist forbody */
/* funcname -> NAME {fieldsel} [':' NAME] */
/* body ->  '(' parlist ')' block END */
/* explist -> expr { ',' expr } */
/* skipnoopstat -> stat */
/* suffixedexp -> primaryexp { '.' NAME | '[' yindex ']' | ':' NAME funcargs | funcargs } */
/* assignment -> ',' suffixedexp assignment */
/* assignment -> '=' explist */

##

/* expr -> subexpr */
/* exp1 -> expr */
/* forbody -> DO block */
/* fieldsel -> ['.' | ':'] NAME */
/* parlist -> NAME { ',' NAME } [',' ...] | ... */
/* primaryexp -> NAME | '(' expr ')' */
/* yindex -> '[' expr ']' */
/* funcargs -> '(' [ explist ] ')' */
/* funcargs -> constructor */
/* funcargs -> STRING */

##

/* subexpr -> (simpleexp | unop subexpr) { binop subexpr } */
/* constructor -> '{' [ field { sep field } [sep] ] '}' */

##

/* simpleexp -> FLT | INT | STRING | NIL | TRUE | FALSE | ... | constructor | FUNCTION body | suffixedexp */
/* field -> listfield | recfield */
/* sep -> ',' | ';' */

##

/* listfield -> exp */
/* recfield -> (NAME | '['exp1']') = exp1 */
```