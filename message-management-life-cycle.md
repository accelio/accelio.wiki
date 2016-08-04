The following summarizes the logic behind message management life cycle
One way messages are one directional messages where message is sent from sender side to receiver side. Responses are not allowed:
On the sender side:

1. sending message: xio_send_msg

2. message completion: on_ow_msg_send_complete - at this stage it safe to release message resources.
On the receiver side:

1. receiving message callback: on_msg

2. release message resources: xio_release_msg – should be done after message buffers are no longer needed.

3. Sending response: Not allowed

Request/response are one bidirectional messages where message is sent from sender side to receiver side. Receiver must send response to sender:
On the sender side:

1. sending request: xio_send_request

2. request completion: Not available

3. receiving response callback: on_msg

4. release response resources: xio_release_response - should be done after response buffers are no longer needed.
On the receiver side:

1. receiving request callback: on_msg

2. sending response: xio_send_response

3. response completion: on_msg_send_complete – at this stage it safe to release response resources.


If you need more clarification do not hesitate to contact me

Eyal
