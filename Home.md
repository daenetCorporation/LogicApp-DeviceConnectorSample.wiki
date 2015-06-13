Welcome to the LogicApp-DeviceConnectorSample wiki!
This is a Sample Project which demonstrates how to implement Azure ApiApp with the PollTrigger, which is consumed by the LogicApp.

**ApiApp**
The ApiApp provides a PollTrigger which receives telemetry data from service bus queue. This ApiApp is used as connector in LogicApps.

**Logic App**
Logic App consumes telemetry data and posts every message to the HTTP endpoint by using http://requestb.in/.

**ConsoleApplication**
ConsoleApplication is the desktop app which demonstrates how to consume API App (connector)
