# Características:
* Multiplataforma: roda em macos, Windows, Linux
* Modelagem da planta em linguagem de alto nível
* Comunicação MODBUS TCP (Mestre ou Escravo): SCADA, EcoStruxure Basic
* Simulação de dispositivos de controle PID
* Simulador de eventos
* Programação em linguagem GRAFCET adaptada para texto
* Interface de texto simples
* Configuração por meio de arquivos de texto

## Sintaxe PLANTsim:
* PLANT: Linguagem de modelagem e definição dos componentes da planta
* SIM: Linguagem do simulador de eventos
* PRG: Linguagem de programação GRAFCET adaptado para texto

# Arquivos:
* PLANTsim.exe: executável
* PLANTsim.ini: arquivo de configuração
* PLANTsim.sim: simulador de eventos
* PLANTsim.plant: modelagem da planta
* PLANTsim.prg: programa GRAFCET
* PLANTsim.log: log da simulação (não implementado)
* PLANTsim.dic: tradução (não implementado)

# Modos de operação:
* Modbus TCP MASTER: comunica com CLP escravo
* Modbus TCP SLAVE: comunica com SCADA mestre
* Simulator: simula sequência de eventos
* Program: simula processo programado em GRAFCET


# Memória MODBUS:
* 32 bits r/o, offset 0: sensores digitais (eventos)
* 32 bits r/w, offset 2: atuadores digitais (on/off)
* 16 words r/o, offset 4: sensores analógicos (variáveis de processo)
* 16 words r/w, offset 20: setpoints e variáveis manipuladas

## Endereçamento depende do modo de operação:
* Master (CLP escravo): bits: 0-63; words: 0-31
* Slave (SCADA mestre): words: 0-3 (64 bits); words: 4-35 (32 words)
* Simulador: bits: 0-32, 0-32; words: 0-15, 0-15
* Programa GRAFCET: bits: 0-32, 0-32; words: 0-15; 0-15

## Memória:
É possível compartilhar um endereço com mais de 1 ID (dispositivo) para acionamento simultâneo

Por exemplo: 
* em caminhos alternativos ou paralelos dois ou mais atuadores precisam ser ativados simultaneamente: `tk3.fc4` e `tk2.fc5` juntos simulam uma única bomba que transfere líquido tanto para `tk3` quanto para `tk2`.
* as variáveis manipuladas `tk3.fc4.mv` e `tk2.fc5.mv` também podem possuir o mesmo endereço - neste exemplo, é mandatório


# Arquivo de configuração (.ini)

```
plant_file PLANTsim_example.plant # arquivo com definição da planta
log_file PLANTsim.log # arquivo para armazenamento do log (em implantação)
save_log True # ativa armazenamento do log
verbose True # mostrar mensagens detalhadas
sim_file PLANTsim_example.sim # arquivo com regras dos eventos da simulação
sim_execute False # ativa simulador de eventos
sim_timeout 5*60 # tempo máximo de execução da simulação
prg_file PLANTsim_example0.prg # arquivo com programa GRAFCET em texto
prg_execute false # executar programa GRAFCET
prg_timeout 5*60 # tempo máximo de execução do programa
memory_ini_addr 0 # endereço inicial da memória
bit_length 32 # quantidade de bits de leitura e de escrita
word_length 16 # quantidade de words
bit_s_addr 0 # endereço inicial da word com os bits somente leitura
bit_a_addr 2 # endereço inicial da word com os bits leitura/escrita
word_s_addr 4 # endereço inicial das words somente leitura
word_a_addr 20 # endereço inicial das words leitura/escrita
comm_timeout 5*60 # tempo máximo sem receber dados
server_port 1502 # porta do serviço MODBUS (slave) - não usar padrão 502
slave_ip 192.168.0.123 # endereço IP do escravo 
slave_port 502 # porta MODBUS no escravo (default = 502) 
slave_addr 1 # endereço MODBUS do escravo
```  

## Elementos PLANTsim:
* Unity: procvar, sensor, actuator
* Procvar: level, temp (generic, flow_rate)
* Actuator: controller (PID), relay, transmitter, mixer
* Sensor: switch
* Memory: bit/word; r/o ou r/w

## Definição da planta (.plant):

* `<id>`: identificador para as variáveis de processo
* `<id>` = <device>.<variable>.<property>
* `<value>` = True/False/number/logic_expression
* `<unity> <id> <prop1> <value1> [<prop2> <value2>...]`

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

### OBSERVAÇÕES

Uma unidade (`unity`) define um tanque, reservatório, reator, forno ou outro dispositivo de processamento
Uma unidade deve conter, no mínimo, a definição das variáveis de processo (`procvar`)
Variáveis de processo podem ser calculadas, como em `flow_meter()`, a partir de outras variáveis de processo

Variáveis de processo intermediárias, como na transferência entre uma bomba e uma válvula de segurança, devem necessariamente conter uma cláusula `if` para serem habilitadas apenas quando o dispositivo correspondente estiver ativo (ligado).

```
unity sis enabled true label security_instrumented_system
    procvar
        x02 type aux_var pv 0 if fv02
        x23 type aux_var pv 0 if fv23
    actuator
        fv02 type relay active true bit 16 flow 0.1 from_pv x02 
				to_pv tk2.lvl inlet true label onoff_valve
        fv23 type relay active true bit 18 flow 0.1 from_pv x23 
				to_pv tk3.lvl inlet true label onoff_valve
```

Caminhos alternativos ou paralelos acionados por um único atuador na planta física precisam ser modelados como sendo dois (ou mais) dispositivos independentes. Compartilhar a memória para serem acionados simultaneamente. Ver `fc1` e `fc2` no exemplo:

```
unity tk2 enabled true sequence 0 label tank_0
    procvar 
        level type proccess_var pv 8 wordr_pv 0 sp 10 wordw_sp 0 
limits 0,50 sys generic() noise 0.01 loss 0
    actuator 
        fc1 type controller active false bit 5 flow 0.2 pid PID() 
 k 0.8,0.01,0 mv 0 to_pv tk0.level inlet true label ctrl_valve
        fc2 type controller active false bit 5 flow 0.2 pid PID() 
 k 0.8,0.01,0 mv 0 to_pv tk3.level inlet true label ctrl_valve
```

As variáveis de processo que são relevantes durante a transferência de uma unidade para outra precisam estar presentes em todas as unidades. Ver `ph` no exemplo:

```
unity tk0 enabled true sequence 0 label tank_0
    procvar 
        lvl type level_var pv 8 wordr_pv 0 limits 0,50 sys generic() 
			noise 0.01 loss 0
        ph type ph_var pv 8 wordr_pv 0 limits 0,50 sys generic() 
			noise 0.01 loss 0
unity tk2 enabled true sequence 0 label tank_2
    procvar 
        lvl type level_var pv 8 wordr_pv 0 limits 0,50 sys generic()
			 noise 0.01 loss 0
        ph type ph_var pv 8 wordr_pv 1 limits 0,50 sys generic() 
			noise 0.01 loss 0
```

Variáveis de processo no destino são atualizadas como média móvel ponderada entre o valor de origem e de destino, com maior peso para este último. A velocidade de atualização no destino é inversamente proporcional ao nível do tanque. Quando o tanque destino está vazio, as variáveis são 100% copiadas da origem para o destino.

Caso exista um misturador e ele esteja acionado, o cálculo da média é acelerado na atualização dessas variáveis de destino.


## Simulador de eventos (.sim): 
* `<id>` é um identificador para variáveis de processo
* `<id>` = `<device>.<variable>.<property>`
* `<value>` = `True`/`False`/`number`
* Sintaxe:
```
<id> <value> ==> <id> recebe <value>
<id> = <value> ==> expressão lógica true/false
```

* Comandos:
```
at <time> <id> <value>
if <logic_expression> <id2> <value2>
at 24 tk3.level.sp 2000
if not(tk3.lsh.active) tk3.fv.active false
```

## Linguagem GRAFCET adaptada para texto (.prg):
* `step` `<number>` `[True/False]`
* `action` `<type>` `<id>=True/False/number`
* `transition` `<prev_steps>` `to` `<nxt_steps>` `<expression>`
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

# Interface 


Monitor das variáveis de processo

Monitor das memórias

Barra de status

