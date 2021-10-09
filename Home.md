Welcome to the PLANTsim wiki!

PLANTsim was developed by [Geraldo Ramalho](https://www.researchgate.net/profile/Geraldo-Ramalho) to emulate the behavior of an industrial process. It was designed to create a digital twin model of a didactic industrial process plant used to teach automation and industrial networks concepts and techniques to engineering students. PLANTsim has been used to demonstrate automation techniques and develop industrial controller programming and supervisory control skills. This software was developed in Python and is distributed as an open-source framework under MIT License. You are welcome to contribute to the improvement of PLANTsim.

[PLANTsim manual - Portuguese version](https://github.com/glbramalho/PLANTsim/wiki/PLANTsim-manual-%5BPortuguese%5D)


More information soon...

# PLANTsim modeling language

## Elements:
* Unity: procvar, sensor, actuator
* Procvar: level, temp (generic, flow_rate)
* Actuator: controller (PID), relay, transmitter, mixer
* Sensor: switch
* Memory: bit/word; r/o ou r/w

## Syntax (.plant):

* `<id>`: device or process variable identification
* `<id>` = <device>.<variable>.<property>
* `<value>` = True/False/number/logic_expression
* `<unity> <id> <prop1> <value1> [<prop2> <value2>...]`
* `<procvar_id> type <procvar_type> <prop1> <value1> [<prop2> <value2>...]`
* `<device_id> type <device_type> <prop1> <value1> [<prop2> <value2>...]`

### Basic format:
```
unity unity_id enabled <true/false>
  procvar
     pv_id <space> type <type> param_j <space> value_j [if <tag_id>]
  actuator
     tag_id <space> type <type> active <false/true> param_j <space> value_j
  sensor
     tag_id <space> type <type> active <false/true/expression> param_j <space> value_j
```
* Required: `procvar`
* Expression: logical expression using _ids_ (space not allowed)

### Example:
```
unity tk2 enabled true sequence 0 label tank_0
    procvar 
        level type level_var pv 8 wordr_pv 0 sp 10 wordw_sp 0 
              limits 0,50 sys generic() noise 0.01 loss 0
    actuator 
        fc type controller active false bit 5 flow 0.2 pid PID() 
           k 0.8,0.01,0 mv 0 from_pv level inlet true label ctrl_valve
        fv type relay active false bit 6 flow 0.1 from_pv tk3.level 
           inlet true label onoff_valve
    sensor
        lsh type switch active level>0.5 bit 16
        lsl type switch active level>0.01 bit 17
```

# PLANTsim GRAFCET language

## Syntax (.prg):
* `step` `<number>` `[True/False]`
* `action` `<type>` `<id>=True/False/number`[,<spc><action2>,<spc><action3>]
* `transition` `<prev_steps>` `to` `<nxt_steps>` `<expression>`

> can write more than one action per step, one action per line 

> one `action` can hold many actions separated by comma + space

### Example:
```
step 0 true
    action cont tk3.fv.active=true, tk3.fc.active=true
    action timed 10 tk3.fv.active
    transition 0 to 10,40 tk2.level.pv<=5
step 10 
    action cont tk3.fv.active=false
    transition 10 to 30 true
step 30 
    action cont tk3.fv.active=false
    transition 30 to 40 true
step 40 
    action cont tk2.fc.active=true , tk3.fc.active=false
    transition 40 to 0 tk2.level.pv>=7
```


# PLANTsim event simulation language

## Syntax (.sim)
* `<id>` é um identificador para variáveis de processo
* `<id>` = `<device>.<variable>.<property>`
* `<value>` = `True`/`False`/`number`

> attribution `<id>=<value>` ==> <id> receives <value>

> expression `<id>=<value>` ==> logical expression returning true/false

### Example:
```
at <time> <id>=<value>
if <logic_expression> <id2>=<value2>
at 24 tk3.level.sp=2000
if not(tk3.lsh.active) tk3.fv.active=false
```


# Ideas for students

* engineering projects
* academic research

