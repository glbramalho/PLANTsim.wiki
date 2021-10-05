Welcome to the PLANTsim wiki!

PLANTsim was developed by Geraldo L. B. Ramalho to emulate the behavior of an industrial process. It was designed to create a digital twin of a didactic industrial process plant used to teach automation and industrial networks concepts. PLANTsim can be used to demonstrate automation techniques and
to develop industrial controller programming and supervisory control skills. This software was
developed in Python and is distributed as an open-source framework to teach industrial
automation concepts and techniques to engineering students.

[PLANTsim insights - Portuguese version](https://github.com/glbramalho/PLANTsim/wiki/PLANTsim-manual-%5BPortuguese%5D)


More information soon...

# PLANTsim modeling language

## Elements:
* Unity: procvar, sensor, actuator
* Procvar: level, temp (generic, flow_rate)
* Actuator: controller (PID), relay, transmitter, mixer
* Sensor: switch
* Memory: bit/word; r/o ou r/w

## Sintaxe (.plant):

* `<id>`: identificador para as variáveis de processo
* `<id>` = <device>.<variable>.<property>
* `<value>` = True/False/number/logic_expression
* `<unity> <id> <prop1> <value1> [<prop2> <value2>...]`

## Example:
```
unity tk2 enabled true sequence 0 label tank_0
    procvar 
        level type proccess_var pv 8 wordr_pv 0 sp 10 wordw_sp 0 
              limits 0,50 sys generic() noise 0.01 loss 0
    actuator 
        fc type controller active false bit 5 flow 0.2 pid PID() 
           k 0.8,0.01,0 mv 0 from_pv level inlet true label ctrl_valve
        fv type relay active false bit 6 flow 0.1 from_pv tk3.level 
           inlet true label onoff_valve
    sensor
        lsh type switch active false bit 16 from_pv level > 0.5
        lsl type switch active false bit 17 from_pv level > 0.01
```

# PLANTsim GRAFCET language

# PLANTsim event simulation language

# Ideas for engineering students

