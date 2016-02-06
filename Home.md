# Welcome to the startJade wiki!

As indicated on the main page, this program's goal is to give you a way to launch your [JADE](https://jade.tilab.com) program without using the jade's GUI.


This is a maven project managed with Eclipse.

### How to launch the program within Eclipse:

1. Import the project as a maven one
1. Right-Click on your project and select _Maven Update_
3. Right-Click on your project and select _Maven/Maven install_ (It will download all the dependencies)
4. Select the Principal.java file, Right-Click and select _run as../Java application_.

The example 1 is then automatically trigerred.

Two new frames will appear : One is the rma and the other is the sniffeur. At the same time, you will see in the console several messages :

    INFOS: Service jade.core.event.Notification initialized
    févr. 06, 2016 1:24:04 PM jade.core.PlatformManagerImpl localAddNode 
    INFOS: Adding node <Container-3> to the platform
    févr. 06, 2016 1:24:04 PM jade.core.PlatformManagerImpl$1 nodeAdded
    INFOS: --- Node <Container-3> ALIVE ---
    févr. 06, 2016 1:24:04 PM jade.core.AgentContainerImpl joinPlatform
    INFOS: --------------------------------------
    Agent container Container-3@127.0.0.1 is ready.
    --------------------------------------------
    Launching containers done
    Launching the rma agent on the main container ...
    Launching  Sniffer agent on the main container...
    Plaform ok
    Launching agents for example 1 ...
    Agent0 launched on container1
    Agent1 launched on container2
    Agent3 launched on container2
    Agent2 launched on container3
    Agents launched...
    Press a key to start the agents -- this action is here only to let you activate the sniffer (see documentation)

*DO NOT PRESS A KEY NOW, OR YOU WILL NOT SEE ANYTHING IN THE JADE's GUI*

In all examples, the "pause" when launching the platform  is indeed here to give you the possibility to activate the sniffer agent from its GUI in order to sniff the agents and to graphically see the message passing process. In any case, I choose here to print the message sent/received on the standard output.

The rma gives you the platform details. You can unfold the AgentPlarforms item to see the differents containers and the created agents. The sniffeur agent's goal is to sniff the messages exchanged among the agents.
For sake of clarity in the source code, I do not activate the sniffer and let you do it from the graphical interface of the sniffeur.

1. In the sniffeur frame , unfold the _AgentsPlatforms_ and the containers.
1. Then, right click on _Agent0_ and select _Do snif_ this agent. A new box will appear in the sniffeur frame.
1. Do the same for the others agents.

You can then press a key in the console and you will see the message passing both in the console and in the sniffeur's GUI.

In the case of example 1, the console shows you the following messages:


    Starting agents...
    the sender agent Agent0 is started
    ----> Message sent to ( agent-identifier :name Agent1@127.0.0.1:8888/JADE ) ,content= 1
    the receiver agent Agent1 is started
    <----Message received from Agent0 ,content= 1
    Agents started...

You can select the example to trigger by changing the value of the _EXAMPLE_TO_RUN_ variable in the _Principal.java_ class.