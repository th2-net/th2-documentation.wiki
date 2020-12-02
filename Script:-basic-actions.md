1. CommonFactory and Stubs

CommonFactory is a class from th2-common which describes the connections between script and th2 boxes. 
We should provide to CommonFactory the path to the following configurations: 
grpc.json with information about host and ports of act and check1 boxes.
Data source: Kubernetes Dashboard → Services or kubectl get services
Example:

{
  "services": {
    "Act": {
      "service-class": "ActService",
      "endpoints": {
        "act": {
          "host": "<kubernetes cluster hostname>",
          "port": <external port of act pod>
        }
      },
      "strategy": {
        "name": "robin",
        "endpoints": ["act"]
      }
    },
    "Check1": {
      "service-class": "Check1Service",
      "endpoints": {
        "check1": {
          "host": "<kubernetes cluster hostname>",
          "port": <external port of check1 pod>
        }
      },
      "strategy": {
        "name": "robin",
        "endpoints": ["check1"]
      }
    }
  }
}

mq.json with information about routing-key from script-entry-point to estore.
Data source: Kubernetes Dashboard → Config Maps → script-entry-point-app-config or RabbitMQ estore-pin queue.
Example:

{
  "queues": {
    "event-store-pin": {
      "attributes": [
        "event",
        "publish"
      ],
      "exchange": "<queue exchange. demo_exchange by default>",
      "filters": [],
      "name": "<routing-key from script-entry-point to estore>",
      "queue": "not_necessary"
    }
  }
}

rabbit.json with RabbitMQ credentials.
Data source: Kubernetes Dashboard → Config Maps → rabbit-mq-app-config and RabbitMQ.
Example:

{
  "host": "<kubernetes cluster hostname>",
  "vHost": "<vHost from RabbitMQ. Equal to namespace name by default.>",
  "port": "<external port of RabbitMQ>",
  "username": "<RabbitMQ username>",
  "password": "<RabbitMQ password>",
  "exchangeName": "<queue exchange. demo_exchange by default>"
}

Then we should generate Stub objects for act, check1 and estore from this CommonFactory.
Example:

from th2_common.schema.factory.common_factory import CommonFactory
from th2_grpc_act_template.act_template_service import ActService
from th2_grpc_check1.check1_service import Check1Service

factory = CommonFactory(
    grpc_router_config_filepath="grpc.json", 
    rabbit_mq_config_filepath="rabbit.json",
    mq_router_config_filepath="mq.json")
grpc_router = factory.grpc_router
act = grpc_router.get_service(ActService)
check = grpc_router.get_service(Check1Service)
estore = factory.event_batch_router

act, check and estore are stubs used for direct communication with th2 boxes.

2. Message Creation

In this part, we look at the creation of a message object for subsequent sending to the system. For future use, we must wrap our message in a Message object. Follow these steps to create a Message:

1. Create instance of class Message from th2-grpc-common
2. Fill field metadata with instance of class MessageMetadata from th2-grpc-common. Be sure to fill in the field message_type, because a connectivity encode our message based on the dictionary and on message_type.
3. Fill fields with a dictionary where the keys are strings with the name of the field, and the values are instances of class Value.

from th2_grpc_common.common_pb2 import Message, MessageMetadata, ConnectionID

message = Message(
  metadata=MessageMetadata(message_type='NewOrderSingle', 
  id=MessageID(connection_id=ConnectionID(session_alias=session_alias))), 
  fields=message_fields)

Let’s take a closer look at the dictionary message_fields

from th2_grpc_common.common_pb2 import Value

{ 'ClOrdID': Value(simple_value="NewOrder1"),
'SecurityID': Value(simple_value="5221002222"),
'SecurityIDSource': Value(simple_value="8"),
'OrdType': Value(simple_value="2"),
'Side': Value(simple_value="1")}

The dictionary contains pairs, where the keys are strings with the name of the field, and the values are grpc objects named Value. In the example above, we see simple values without any repeating groups. Below, we can take a closer look at repeating groups in the grpc message:

from th2_grpc_common.common_pb2 import Value, ListValue, Message, MessageMetadata

{'TradingParty': Value(
  message_value=Message(
    fields={'NoPartyIDs': Value(
      list_value=ListValue(
        values=[Value(message_value=Message(
          metadata=MessageMetadata(messageType='TradingParty_NoPartyIDs'), 
          fields={
            'PartyID': Value(simple_value='Trader1'),
            'PartyIDSource': Value(simple_value="D"),
            'PartyRole': Value(simple_value="76")
            })),  # and other repeating groups 
        ]))}))}

This part is quite complex, but let’s figure it out and start from the inner wrap. We can see a dictionary that contains simple values of one of the repeating groups in NoPartIDs. We must wrap this dictionary in a Message with the type TradingParty_NoPartyIDs, pass it to a Value object and pass this object to a list. The list should contain all repeating groups wrapped this way. After that, we should pass the list to the ListValue object and then pass this object to a Value object as a list_value. This Value object should be added to another dictionary as a value pair with the 'NoPartyIDs' key and pass the dictionary as a Message without a message type to a Value object.

After we create a grpc message, we can send it to **act**.

**3. Act Component and Message Sending**

To send messages in the system, we should send a grpc request to the **act** component. **act** sends our message to the connectivity queue and waits for a response message based on the **act** rule that we use in our request. For example: if we send a NewOrderSingle message and use the corresponding **act** rule, then **act** will wait for the ExecutionReport message as a response and return it as a result of rule execution. We can also send any message to the connectivity queue without waiting for a response using the sendMessage method. Follow these steps to send a Message:

1. Create an instance of class **PlaceMessageRequest** from **th2-grpc-act-template**.
2. Create an instance of class **ActStub** using the **CommonFactory**.
3. Call a suitable method of **ActStub** and pass the **PlaceMessageRequest** to it.

Let's look closer at these steps on the example:

from th2_grpc_act_template.act_template_pb2 import PlaceMessageRequest

request_to_act = PlaceMessageRequest(
  message=message, 
  connection_id=connectivity, 
  parent_event_id=event_id, 
  description=send_description)

Parameters from the example above:

1. **message** - in this parameter we should pass our message created in section 2.
2. **connection_id(DEPRECATED)** - we should pass the instance of ConnectionID class from th2-grpc-common: ConnectionID(session_alias=connectivity)
where connectivity is a string with the name of the connectivity component that we want to use.
3. **parent_event_id** - in this parameter, we should pass the instance of EventID class from th2-grpc-common with a uuid.EventID(id=str(uuid.uuid1()))
EventID is an important part of report creation, and we should use the same EventID for the actions that we want to put together in a report.
4. **description** - in this parameter, we should pass a string with the description of this action for the report. It is recommended that business logic should be described.

Then we should call a method that corresponds to the **act** rule. In the example above, we call the **placeOrderFIX** rule that should wait for the ExecutionReport message and return it to us.

act_response = act.placeOrderFIX(request_to_act)

As a result of placeOrderFIX, we get a response from **act**. This response can contain a message from the system that matched the rule used. If we used the sendMessage rule, then the response will contain the information on the message we sent being added to the queue.

**4. Message Filter Creation**

In this part, we will review message filters. Filter creation for the **check1** and message creation for **act** are similar. But with filters, we should use other objects. 

Follow these steps to create a MessageFilter:

1: Create an instance of class **MessageFilter**.
2. Fill field **messageType** with string value of expected **message type**.
3. Fill **fields** with a dictionary where the keys are **strings** with the name of the expected field, and the values are instances of class **ValueFilter**.

from th2_grpc_common.common_pb2 import MessageFilter

message_filter = MessageFilter(
  messageType='ExecutionReport', 
  fields=filter_fields)

This part is similar and filter_fields is a dictionary, but now we should use the ValueFilter component instead of Value. Let's move on to the dictionary.

from th2_grpc_common.common_pb2 import ValueFilter, FilterOperation

{'ClOrdID': ValueFilter(simple_filter='clordid', key=True),
'Side': ValueFilter(simple_filter='1'),
'Price': ValueFilter(operation=FilterOperation.NOT_EMPTY),
'LeavesQty': ValueFilter(simple_filter='0', operation=FilterOperation.NOT_EQUAL),
'OrderID': ValueFilter(simple_filter=act_response.response_message.fields['OrderID'].simple_value)}

In the example above we can see some variation of field checks.

1. We mark the field 'ClOrdID' as key, that means that **check1** will make a comparison only if the 'ClOrdID' field values are the same. All other fields are not keys, that means if the value differs from what is expected, we can look at the comparison table in the report.
2. We expect a ‘Side’ field with value '1'.
3. We expect non-empty value in the Price field. (similar with Sailfish *)
4. We expect that the LeavesQty field is not '0'.
5. We expect that the OrderID field is equal to the OrderID field in the message that comes as a response from **act**. Please note that using this method for same message verification (if the message from **act** response is the same message that we need to verify) is unacceptable.

Let’s look at the repeating group description in the filter.

from th2_grpc_common.common_pb2 import ValueFilter, MessageFilter, ListValueFilter, FilterOperation

{'TradingParty': ValueFilter(
  message_filter=MessageFilter(
    fields={'NoPartyIDs': ValueFilter(
      list_filter=ListValueFilter(
        values=[ValueFilter(
          message_filter=MessageFilter(
            fields={
              'PartyID': ValueFilter(simple_filter='Trader1'),
              'PartyIDSource': ValueFilter(simple_filter="D"),
              'PartyRole': ValueFilter(simple_filter="76")
              })),  # and other repeating groups 
        ]))}))}

It looks similar to a message object, but we don't need to set a message type for repeating groups. After creating the filter object, we can use it as part of the request to **check1**.

