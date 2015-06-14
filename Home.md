Welcome to the LogicApp-DeviceConnectorSample wiki!

This is a Sample Project which demonstrates how to implement Azure ApiApp with the PollTrigger, which is consumed by the LogicApp. Solution in this sample contains following components:

**ApiApp**

The ApiApp provides a PollTrigger which receives telemetry data from service bus queue. This ApiApp is used as connector in LogicApps.

**Logic App**

Component which consumes telemetry data sent from sensors and posts every received message to the HTTP endpoint by using http://requestb.in/.

**ConsoleApplication**

ConsoleApplication is the desktop app which demonstrates how to consume API App (connector)

**WebDevice**

Web application which posts telemetry data to the queue. This application uses Service Bus Java Script SDK: http://developers.de/blogs/damir_dobric/archive/2014/08/12/jumpstart-azure-service-bus-javascript-sdk.aspx

**Pi2 Device**

This project contains also the Raspberry Pi2 code running on WIndows10, which sends telemetry data to the same queue. This project is not a part of solution, but s separate solution can be found here: https://github.com/daenetCorporation/Pi2TelemetryWithGpio/wiki.

