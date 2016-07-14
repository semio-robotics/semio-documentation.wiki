Semio provides an embeddable scripting language for application integration with interactions.

# Description

Semio script is a C-like weakly typed language similar to javascript. It does not, however, support functions or control flow (if and while). All statements **must** end with a semicolon.

## Identifiers

All identifiers, such as variables and function bindings, may only contain lower and upper-case letters. Camel-case style is encouraged.

Valid Identifiers:
```C
helloWorld = 5;
test = 2;
FOO = "bar";
```

Invalid Identifiers:
```C
hello23 = "test";
hello_world = 2;
```

## Math

Semio script supports standard arithmetic and logical operators. It also supports implicit casting between certain types of operands.

For example,
```C
numApples = 6;
debug.log("I have " + numApples + " apples");
```

## Builtin Objects And Functions

### `debug`

* `log(message)` - Print a message to the log.

### `interaction`

* `generate(utterance)` - Generate an utterance to be queued for play. Returns a handle (see `wait`).
* `wait(handle)` - Blocks script execution until the specified handle has completed.

### `ollobot`

* `setMotorVelocity(port, velocity)` - Move the motor at port 1 or 2 at a velocity between -127 and 127.
* `setLeftMotorVelocity(velocity)` - Move the left motor at a velocity between -127 and 127.
* `setRightMotorVelocity(velocity)` - Move the right motor at a velocity between -127 and 127.
* `setBlueLed(state)` - Turns on (true) or off (false) the blue LED
* `setGreenLed(state)` - Turns on (true) or off (false) the green LED
* `stop()` - Stops all movement and turns off LEDs

### `time`

* `sleep(milliseconds)` - Block script execution for a given number of milliseconds.

# Binding

Any Java class may be bound to the scripting language. Currently, however, these functions must use primitives for both their parameters and return value (`void`, `boolean`, `int`, `float`, `double`, and `String`).

To bind a class, call `ScriptInterpreter.addBinding(Object classInstance, String variableName);`

## Binding Example

```Java
public class MyMath {
  public int max(int a, int b) {
    return a > b ? a : b;
  }
}

...


InteractionPlayer player = new InteractionPlayer(interaction, new SpeechPlayStrategy(speech));
player.getScriptInterpreter().addBinding(new MyMath(), "myMath");

```

One would now be able to interface with `MyMath` via the scripting language:
```C
debug.log("The max of 40 and 50 is " + myMath.max(40, 50));
```