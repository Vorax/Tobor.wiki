## Tobor.settings
Settings for the robot are:
* **moveSpeed** — speed for the robot to move and spin at
* **armSpeed** — speed for the arm to move at
* **turnTime** — time in which it takes the robot to make a full rotation at the speed defined by `moveSpeed`
* **armTime** — time in which it takes the arm to change from one position to the other at the speed defined by `armSpeed`
* **releaseAngle** — the angle at which the pincers need to be to release the cube
* **holdAngle** — the angle at which the pincers need to be to clasp the cube

## Tobor.go()
`()`  
Makes the robot start moving forward, at the speed defined by `moveSpeed` in `tobor.settings`.

## Tobor.stop()
`()`  
Makes the robot stop moving.

## Tobor.spin()
`(direction)`  
Makes the robot spin indefinitely (see `tobor.go` for speed) until `tobor.stop` is called. Direction can be:
* **0** — left
* **1** — right

## Tobor.turn()
`(direction,angle)`  
Makes the robot turn by `angle` degrees in the direction of `direction` (see `tobor.spin` for details on `direction`)

## Tobor.lift()
`()`  
Lifts the pincers up by an amount specified by `armTime` in `tobor.settings`.

## Tobor.drop()
`()`  
Lets the pincers fall (see `tobor.lift` for details on speed).

## Tobor.hold()
`()`  
Squeezes the pincers to the the angle specified by `holdAngle` in `tobor.settings`.

## Tobor.release()
`()`  
Relaxes the pincers to the the angle specified by `releaseAngle` in `tobor.settings`.

## Tobor.on
`function(value)`  
Set each of the following, as functions, to listen for various collision events:
* **`Tobor.on.wall`** — triggers when seeing or no longer seeing a wall
* **`Tobor.on.ledge`** — triggers when seeing or no longer seeing a ledge
* **`Tobor.on.cube`** — triggers when seeing or no longer seeing a cube  
The value of `value`can be:
* **0** — seeing the object
* **1** — no longer seeing the object