Input to the ATL checker is a pair consisting of a CGS (concurrent game structure ) and a property written as ATL (alternating-time temporal logic). This page describes a language called LCGS which can be used to define a CGS for the checker. The LCGS language gives a lazy description of the CGS, which means, that model checker does not have to store the entire state space of the structure, but instead the model checker can evaluate actions, transitions, and labels as required. This is beneficial if the state space is big as it allows us to save some memory at cost of slightly slower exploration of the state space. However, in many cases, the local algorithm allows us to terminate early, and thus the total amount of exploration time is actually less.

Concurrent game structures (CGS) are state machines, where the transitions depend on the combination of choices made by independant players. Additionally, labels are given to some of the states. It is these labels, that we can use in our query.

Below is a Mexican standoff between three cowboys modelling using LCGS. Each of them can choose to wait, or shoot the cowboy to their right or to their left. If a cowboy is shot twice, he dies.

```
const max_health = 2;

player billy = cowboy [opp_right=clayton, opp_left=jesse];
player clayton = cowboy [opp_right=jesse, opp_left=billy];
player jesse = cowboy [opp_right=billy, opp_left=clayton];

template cowboy

    health : [0 .. max_health] init max_health;
    health' = max(health - opp_right.shoot_left - opp_left.shoot_right, 0);

    label alive = health > 0;

    [wait] true;
    [shoot_right] health > 0 & opp_right.health > 0;
    [shoot_left] health > 0 & opp_left.health > 0;

endtemplate
```

## Expressions and types

### Types
LCGS only has one type: Integer. All expressions evaluate to an integer. However, boolean operators are also present in the language. In a boolean expression, the value 0 acts as false, while every other value is true. The value of a boolean operator is also either 0 or 1.

### Operators
Operators:

* addition := "+" 
* subtraction := "-"
* multiplication := "*"
* divion (floored) := "/"
* unary negation (negative) := "-"
* unary negation (not) : "!"
* equality := "="
* inequality := "!="
* greater than := ">"
* less than := "<"
* greather than or equal := ">="
* less than or equal := "<="
* logical and := "&&"
* logical or := "||"
* implication := "->"

### Identifiers
Identifiers refer to (or is) the name of a declaration. Identifiers must start with a letter, but can otherwise contains letters, numbers, and underscore.

In expressions identifiers can have two parts seperated by a period `.`, e.g. `controller.working`. In this case the first part is the owner of the declaration. So for this example, we are refering to the `working` declaration of the player called `controller`. If the owner is not given, it is infered. If you are in a template, LCGS will look for a declaration with the given name in that template. If that does not exist, it will assume you are referring to a global declaration.   

## Declarations

In short LCGS has 6 different kinds of declarations:

* **Constants** - Values that never changes.
* **Variables** - Values that changes and are part of the overall structure's state. A variable declaration also describes how the value updates during a transition based on the previous state and the actions of the players.
* **Templates** - A template for a player. Essentially a code block of actions, variables, and labels.
* **Players** - A player that can take actions. Players are constructed from a template but can optionally rename parts of the template. This makes it easy to create players with similar behaviour. All players must have at least one action, but can also have variables and labels.
* **Actions** - These define what players can do and when.
* **Labels** - These are propositions that can be referenced in ATL formulas.

Each declaration defines a part of the CGS.

### Constants

A constant is simply what the name suggests: A constant value, that will not change.
```
const MAX_ROUNDS = 4;
```

If constants refer to other constants, the other constant must be declared above it.

```
// const baz = foo + bar   // Not okay since foo and bar appears below it 
const foo = 2;
const bar = foo * 3
```

Do not be afraid to use constants. All expressions are evaluted as much that as possible before the state exploration starts. This means that even a complex expressions like `x > y ? x * y / z + 20 : max(y, z)` is reduced to a single number as long as both `x`, `y`,  and `z` are constants.

### Variables

In LCGS in CGS's states are a combination of state variables' values. State variables are declared in a variable declaration.

```
power : [0..100] init 100;
power' = max(0, power - 1);
```

Variable declaration consists of two statements, which much follow each other (no declarations in between). The first statement declares the name, the range, and the initial value. The second statement declares how the variable is updated during transitions.

Variables must have a range, as LCGS uses this map every possible combination of state variable values to an id. However, LCGS does not prevent you from using a CGS where the update expression can go out of range. You will instead get a runtime error, when it happens. LCGS can only handle up to 2^32 different states. So the product of all the sizes of the ranges of all variables, cannot exceed 2^32.

The upper bound, lower bound, and initial value can be constant expressions. That is, any expressions that be evaluated at load-time. 

The update statement - the second half of the declaration - define how the state variable updates during transitions. The left-hand side of the `=` must be the variables name (again yes) followed by a `'`. The right-hand side is an expression for the new value. In this expression you can refer to constants, state variables, and even player actions. When refering to a state variable, its value is the variables value in the previous state. You can also use the name of the declaration, that you are declaring to use the variables previous value. In the example below, `flipflop` to go back and forth between 0 and 1 regardless of which actions are taken.
```
flipflop : [0..1] init 1;
flipflop' = !flipflop;
``` 
Below is a very similar behaviour, but `flip` and `flop` are now two different variables, where the update expressions refer to the other.
```
flip : [0..1] init 1;
flip' = flop;

flop : [0..1] init 0;
flop' = flip;
```
In many cases, you want the variable to update based on players' actions. When referring to a player's action in an update expression, the action will have a value of 1 (true) if the player took that action or a value of 0 (false) if the player took another action.
```
// When Bob goes to work he earns 100 bucks
money : [0..1000] init 200;
money' = max(0, min(1000, money + bob.work * 100 - RENT)); 
```

### Templates

TODO

### Players

TODO

### Actions

TODO

### Labels

TODO
