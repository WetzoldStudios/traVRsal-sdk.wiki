# Introduction

Interactions allow the player to manipulate objects in the game world. This can be grabbing an object, pushing a button or anything else. Most interactions should be modeled through the use of physics which ensures that these feel natural, and allow indirect interactions like throwing an object against a button to push it as well.

There are **ready-made** components to get started and the ability to go for custom approaches either **through physics** or the **XR Toolkit**.

# Ready-Made Components

* `/Base/Button`: a steel button to push that will toggle an assigned boolean variable
* `/Base/Lever`: a lever to pull down (catering also for smaller players) that will toggle an assigned boolean variable

# Creating a Custom Button

This is easy to achieve. Typically a button consists of at least two pieces, a back plate and an element that is pushed againt that. Steps:

* create the backside, add a `collider` and a kinematic `rigidbody`
* create the push element (oriented to be pushed on the z-axis) in it's default location with a `collider` and a non-kinematic (and most likely non-gravity) `rigidbody`
* add a `Spring Joint`, add the back plate as the `Connected Body` and activate `Auto Configure`
* add a `Button` component, and set `Max Local Z` to the current `local Z` value of the transform
* activate editor gizmos to get a visualization of the push length
* adjust the `Min Local Z` until the gizmo is at the wanted position in front of the back plate
* add a `Variable Action` component
* connect the `On Button Down` and `On Button Up` events to `VariableAction.ToggleAction`
* add a `Joint Helper` component and lock all entries except `Lock Z Position`

# Grabbing Objects

In order to make an object grabbable, two things need to be done:

* correctly model the `physics properties` of the object including the collider and rigidbody
* assign an `XR Grab Interactable` component, leaving it on default values is already enough