# PDDL -- other types of Planning

🔗 more info [here](https://planning.wiki)

# PDDL 2.1 -- temporal and numerical planning

🔗 see [PDDL2.1 on planning.wiki](https://planning.wiki/ref/pddl21)

## Domain File

### Requirements

🔗 see the [requirements of PDDL2.1](https://planning.wiki/ref/pddl21/req)

Here's an example of requirements for PDDL2.1:

```lisp
(:requirements :durative-actions :fluents :duration-inequalities)
```

In particular,

- [`:fluents`](https://planning.wiki/ref/pddl21/req#numeric-fluents) -- it adds numerical quantities, the so-called *fluents* or also *functions*. The planner can change the value of a fluent during the planning, and use it as a predicate. 
- [`:durative-actions`](https://planning.wiki/ref/pddl21/req#durative-actions) -- it adds another type of action called `(:durative-action ...)` which takes into account also the duration of the action. 
- [`:durative-inequalities`](https://planning.wiki/ref/pddl21/req#durative-inequalities)

### functions -- fluents

🔗 see also [`:continuous-effect` requirement on planning.wiki](https://planning.wiki/ref/pddl21/domain#continuous-effects)

```lisp
(:functions
    (predicate ?obj1 ?obj2 ...)
    ;; ...
)
```

Here are the operations allowed on the fluents. You can use them both in actions or in durative actions. 

```lisp
;; simple operations
(+ (sample-capacity) (battery-capacity))
(- (sample-capacity) (battery-capacity))
(/ (sample-capacity) (battery-capacity))
(* (sample-capacity) (battery-capacity))

;; comparison
;; > , >= , < , <= , =

;; particular operations -- increase and decrease
(increase (battery-level ?r) 10)
(decrease (battery-level ?r) 10)
;; a more complicated form
(increase (battery-level ?r) (charge-available - ?solarpanel))
(decrease (battery-level ?r) (power-needed-for-work - ?task))
;; used a lot -- continuous effect (#t is the frame time)
(increase (fuel ?tank) #t)
(decrease (battery ?battery) (* 5 #t))

;; assignment
(assign (battery-level ?r) 10)
(assign (battery-level ?r) (max-charge ?r))
```

### Durative Actions

🔗 see [durative actions](https://planning.wiki/ref/pddl21/domain#durative-actions)

```lisp
(:durative-action <action_name>
    :parameters (<arguments>)
    :duration (= ?duration <duration_number>)
    :condition (logical_expression)
    :effect (logical_expression)
)
```

Condition is interesting. You can specify the conditions at the beginning of the action, at the end of the action, and at the end of the action. In particular, here are the syntaxes:

```lisp
;; condition before starting the action
(at start (at ?rover ?from-waypoint))

;; condition relative to the end of the action
(at end (>= (battery-amount ?rover) 0))

;; the conditon holds for the entire action
(over all (can-move ?from-waypoint ?to-waypoint))
```

These statements can be employed even in the `:effect` section. 

Here below is an example of durative action, just to understand how it works:

```lisp
(:durative-action move
	:parameters
		(?r - rover
		 ?fromwp - waypoint
		 ?towp - waypoint)

	:duration
		(= ?duration 5)

	:condition
		(and
			(at start (rover ?rover))
			(at start (waypoint ?from-waypoint))
			(at start (waypoint ?to-waypoint))
			(over all (can-move ?from-waypoint ?to-waypoint))
			(at start (at ?rover ?from-waypoint))
			(at start (> (battery-amount ?rover) 8)))

	:effect
		(and
			(decrease (fuel-level ?t) (* 2 #t))
			(at end (at ?rover ?to-waypoint))
			(at end (been-at ?rover ?to-waypoint))
			(at start (not (at ?rover ?from-waypoint)))
			(at start (decrease (battery-amount ?rover) 8))
			(at end (increase (distance-travelled) 5))
			)
)
```

## Problem file

### init numerical fluents

just use the syntax `(= (<predicate> <args>) <value>)`

```lisp
(:init
    (= (battery-amount r1) 100)
    (= (recharge-rate r1) 2.5)
    ...
)
```

### Metrics

We could ask the planner to maximize or minimize a fluent or a list of fluents during the search of a plan. 

☝️ This is NOT a replacement of the `(:goal ...)` statement, but just a constraint, which could be applied or not. The planner will do (presumably) the best to satisfy this constraint. 

```lisp
;; try to minimize something
(:metric minimize (<numeric_operation>))

;; try to maximize something
(:metric maximize (<numeric_operation>))
```