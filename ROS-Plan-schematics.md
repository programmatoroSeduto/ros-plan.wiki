🔗 [ROS Plan schematics](https://kcl-planning.github.io/ROSPlan/documentation/)

# Launch File Globals

```xml
<arg name="domain_path"	
	default="$(find pkg)/pddl/your_pddl_domain.pddl" />
<arg name="problem_path"
	default="$(find pkg)/pddl/your_pddl_problem.pddl" />
<arg name="output"
	default="screen" />
<arg name="problem_instance_topic"
	default="problem_instance" />
<arg name="planner_out_topic"
	default="planner_output" />
<arg name="node_name"
	default="node_name" />
<arg name="data_path"
	default="$(find pkg)/data" />
```

# Overall Arch

Some remark:

- `problem_instance` is a topic; see the launch file: you can rename it (not suggested)

![rosplan_demo_system](https://user-images.githubusercontent.com/49157912/176645960-9508f26f-8a0a-487c-b440-f4fd40560915.png)

# Knowledge Base

## Knowledge Base -- Schematic

![rosplan_knowledge_base](https://user-images.githubusercontent.com/49157912/176646109-e381b448-ff35-42fe-8ae9-d6eebce356a0.png)

## Topics and Services

**topics:**

```
/rosplan_knowledge_base/pddl_action_parameters
/rosplan_knowledge_base/status/update
```

**services:**

```
/rosplan_knowledge_base/clear
/rosplan_knowledge_base/domain/functions
/rosplan_knowledge_base/domain/name
/rosplan_knowledge_base/domain/operator_details
/rosplan_knowledge_base/domain/operators
/rosplan_knowledge_base/domain/predicate_details
/rosplan_knowledge_base/domain/predicates
/rosplan_knowledge_base/domain/types
/rosplan_knowledge_base/get_loggers
/rosplan_knowledge_base/query_state
/rosplan_knowledge_base/set_logger_level
/rosplan_knowledge_base/state/functions
/rosplan_knowledge_base/state/goals
/rosplan_knowledge_base/state/instances
/rosplan_knowledge_base/state/metric
/rosplan_knowledge_base/state/propositions
/rosplan_knowledge_base/state/timed_knowledge
/rosplan_knowledge_base/update
/rosplan_knowledge_base/update_array
/rosplan_knowledge_base/update_constraints_oneof
/rosplan_knowledge_base/update_sensed_predicates
```

## Launch File Statements

Launch file parameters:

```xml
<arg name="domain_path"	
	default="$(find pkg)/pddl/your_pddl_domain.pddl" />
<arg name="problem_path"
	default="$(find pkg)/pddl/your_pddl_problem.pddl" />
<arg name="output"
	default="screen" />
```

**How to launch the knowledge base:**

```xml
<!-- knowledge base -->
<node name="rosplan_knowledge_base" pkg="rosplan_knowledge_base" type="knowledgeBase" 
	respawn="false" output="$(arg output)">
	
	<param name="domain_path" value="$(arg domain_path)" />
	<param name="problem_path" value="$(arg problem_path)" />
	<param name="use_unknowns" value="false" />
	
</node>
```

Remarks:

- if the parameter `problem_path` is not set, then 
    
    - the state will contain no objects, 
    - any propositions will be false, 
    - and all functions will be initialised to zero.

- concerning `use_unknowns`, 
    
    - **false** : every not stated predicate in the problem file is assumed to be false
    - **true** : every not stated predicate in the problem file is *unknown*, then they will require explitic statement, otherwise the planner will raise an error. 

# Problem Interface

## Problem Interface -- schematics

![rosplan_problem_interface](https://user-images.githubusercontent.com/49157912/176646168-80244a57-2a67-4526-953c-dc2437410056.png)

## Topics and Services

**topics:** just one, which transmits the loaded plan. 

```
/rosplan_problem_interface/problem_instance
```

**services:**

```
/rosplan_problem_interface/get_loggers
/rosplan_problem_interface/problem_generation_server
/rosplan_problem_interface/problem_generation_server_params
/rosplan_problem_interface/set_logger_level
```

## Launch File Statement

Launch file parameters:

```xml
<arg name="domain_path"	
	default="$(find pkg)/pddl/your_pddl_domain.pddl" />
<arg name="problem_path"
	default="$(find pkg)/pddl/your_pddl_problem.pddl" />
<arg name="problem_instance_topic"
	default="problem_instance" />
```

**How to launch the Problem Interface:**

```xml
<!-- problem generation -->
<include file="$(find rosplan_planning_system)/launch/includes/problem_interface.launch">

	<arg name="knowledge_base"   value="rosplan_knowledge_base" />
	<arg name="domain_path"      value="$(arg domain_path)" />
	<arg name="problem_path"     value="$(arg problem_path)" />
	
	<arg name="problem_topic"    value="$(arg problem_instance_topic)" />

</include>
```

### How to trigger the problem generation

The launch file just initializes the node `problem_interface`. In order to generate the plan, you have to call this service:

```bash
rosservice call /rosplan_problem_interface/problem_generation_server
```

here are some infos about this service:

```
# rosservice info /rosplan_problem_interface/problem_generation_server
Node: /rosplan_problem_interface
URI: rosrpc://4eb7a141a7c0:46617
Type: std_srvs/Empty
Args: 
```

### How to trigger the problem generation -- using parameters

The service lets you to specify the problem file you want to load. bash command:

```bash
rosservice call /rosplan_problem_interface/problem_generation_server_params "problem_path: 'your/problem/path.pddl'
problem_string_response: false" 
```

parameters: (message type: `rosplan_dispatch_msgs/ProblemService`)

- `problem_path` : string (the path of the problem file)
- `problem_string_response` : bool (???)

here are some infos about this service:

```bash
# rosservice info /rosplan_problem_interface/problem_generation_server_params 
Node: /rosplan_problem_interface
URI: rosrpc://4eb7a141a7c0:46617
Type: rosplan_dispatch_msgs/ProblemService
Args: problem_path problem_string_response

# rossrv show rosplan_dispatch_msgs/ProblemService
string problem_path
bool problem_string_response
---
bool problem_generated
string problem_string
```

### Inspect the problem file

The problem file is transmitted through the topic `/rosplan_problem_interface/problem_instance`. To inspect it via console, here's the command:

```bash
rostopic echo /rosplan_problem_interface/problem_instance -n 1 -p
```

`-p` simply prints the output in a more pretty format, nothing special. `-n 1` print just one message (each message is the same). 

# Planner Interface

## Planner Interface -- Schematic

![rosplan_planner_interface](https://user-images.githubusercontent.com/49157912/176646209-d46902ed-7610-4ffa-886b-520de8fc6565.png)

## Topics and Services

**topics:**

```

```

**services:**

```

```

## Launch File Statement

Launch file parameters:

```xml

```

**How to launch the component:**

```xml

```

# Parsing Interface

## Parsing Interface -- Schematic

![rosplan_parsing_interface](https://user-images.githubusercontent.com/49157912/176646262-d97171a4-0dbd-4a34-9e22-725313c48ab5.png)

## Topics and Services

**topics:**

```

```

**services:**

```

```

## Launch File Statement

Launch file parameters:

```xml

```

**How to launch the component:**

```xml

```

# Plan Dispatch

## Plan Dispatch -- Schematic

![rosplan_dispatch_interface](https://user-images.githubusercontent.com/49157912/176646320-655c6d57-f3ef-4901-a704-cccc8b9f6733.png)

## Topics and Services

**topics:**

```

```

**services:**

```

```

## Launch File Statement

Launch file parameters:

```xml

```

**How to launch the component:**

```xml

```

# Flow -- KB to Problem Interface

![tutorial_01](https://user-images.githubusercontent.com/49157912/176647999-13f7a1b4-d061-4a42-b0cb-51b99302191c.png)

# Flow -- from KB to Planner Interface

![tutorial_02](https://user-images.githubusercontent.com/49157912/176657362-2268d031-607c-4f0a-a280-1d8ae03cdaf7.png)
