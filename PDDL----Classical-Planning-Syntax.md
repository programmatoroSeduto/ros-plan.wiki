# PDDL -- Classical Planning Syntax

Here are some remarks about the plain PDDL syntax. As usual, copy and paste these patterns to make the overall code.

# 📚 Structure of a PDDL code

classical PDDL can deal with domain-specific deterministic discrete problems. It is not able to deal with time, neither with numerical values. 

## 📝 PDDL entities -- a glossary

- **Objects** : the elements part of the world. 
    
    Some versions of PDDL allows also to give a *type* to the objects, but classical planning doesn't allow it.

    the objects are specified in the problem file. 

- **predicates** : statements which can be true or false, corresponding to the aspects relevant for our problem. They can change during the execution of the plan, so they are *state variables*. 
    
    in particular, the problem file specifies a **init state** as well as a **goal state**.
    
    remember that **all unknown values are assumed to be false**. 

- **actions** : an action makes the state variables to change from one status to another one. The solution plan is a set of actions, if it exists. Each action has a **precondition** (prerequisite), i.e. a particular status which makes applicable the action, and a **effect** which specifies how the status changes after the action has been applied.

## 📝 PDDL Files

each file has extension `.pddl`. 

- **domain file** : overall informations about the problem. The domain file aims at giving the "mechanism" beneath the problem.
- **problem file** : the problem statement, given a specific context. This file makes a question, to be solved with a sequence of actions, the *plan*. 

## 📝 the main purpose

Given a bunch of informations: 

- the "mechanics" of the problem (as a set of state variables and actions to be performed given certain conditions)
- the entities of the problem
- starting status and *the goal to achieve*

find a plan capable which makes the problem to go from the starting state to the goal state, if it exists. 

# ⚙️ PDDL Syntax

⚠️ Notice that the general syntax has not a standard, hence it could change depending on the planner you're using for your project. 

PDDL uses a LISP-like syntax. 

## 🧰 Tools

**Comments**:

```lisp
; this is a inline comment
;; PDDL doesn't allow multiple lines comments
```

**Predicates Syntax**: each predicate affirms something depending on a bunch of objects. **all unknown values are assumed to be false by the planner**. Each argument is an object; you don't need to specify the type of the argument: it could be everything. 

```lisp
;; predicate with no arguments
(zero-predicate )

;; predicate with one argument
(your-predicate-name ?your-argument)

;; with as many arguments as you want
(pred ?a1 ?a2 ?a3 ?a4 ?a5 ?a6)
```

**logical expressions** : `(...)` represents a predicate. 

```lisp
;; and
(and (...) (...) (...))

;; or
(and (...) (...) (...))

;; not (your planner could not support it)
(not (...))
```

## 💻 Domain File

☝️ as usual, remember to replace `???` with what you need. 

☝️ `(domain ???)` : the problem statement refers to this domain through the domain name given here

Here's the overall structure:

```lisp
(define (domain ???)

;; it depends on your planner! usually this is enough:
(:requirements :strips)

(:predicates 
    ;; your predicates here ...
    ;  ...
)

;; and here your actions...
;  ...

)
```

### Action Syntax

An action has three element:

- `:parameters` : a set of objects on which to base the evaluation
- `:precondition` : a status which must be verified in order to be able to apply the action
- `:effect` : how the status changes, as logical expression

⚠️ Notice that the simplest planner (in the worst case) can decide to use a brute force approach to each action, trying with every possible combination of parameters for each action. That's why writing a good prrecondition is so important. 

```lisp
(:action ???action_name???
	:parameters ( ???list_of_the_params??? )
	:precondition (and 
		;; trivial checkings
		;; just list them
		
		;; other checkings
	)
	:effect (and 
		;; il robot si sposta da A a B
		(not (at-robot ?robot ?roomA))
		(at-robot ?robot ?roomB)
	)
)

```

## 💻 Problem File

☝️ see `(domain ???)` before : the problem statement refers to this domain through the domain name given here

```lisp

```

# ☝️ Good Practises and tricks

## Object Types

How to deal with types in a language that doesn't provide type checking? Just create a predicate giving the type of the object. 

For instance, if `?robot` is a robot, then a predicate like this `(robot ?robot)` should be true. 

## Data associated with a type

if `?a` has a object `?b`, then a predicate such as this `(has ?a ?b)` should be true. In this way, we can associate objects to other objects. 

# 📎 Useful Links

- [pddl editor online](http://editor.planning.domains) just to try a bit what the language can offer and how it works

