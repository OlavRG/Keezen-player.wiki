## Communication method
Communication is done through [Berkeley sockets](https://en.wikipedia.org/wiki/Berkeley_sockets).
All sockets use the `AF_INET` address family and `SOCK_STREAM` socket type. 

## Sending and receiving a message
For sending a message, the protocal is:
1. Convert your message into a json string
2. Encode the message to 'utf-8' format
3. Take the integer length of the message, and convert the length to four bytes (big-endian)
4. Append the length-bytes to the front of the message
5. Send it.

For receiving a message it is easier to read the example code.

## Headers and content
Messages are split in headers and content, like `{"header": 'board_state', "content": board_state}`

The header indicates the intent of the sender and tells the receiver the type of content in the message. All headers are agreed beforehand by server and client and should be finalized in this API. Content can be any data.

Some examples of messages:

    {"header": 'request_board_state', "content": ''}    # Client requests to see the board state from the server
    {"header": 'board_state', "content": board_state}    # Server sends a board state to a player
    {"header": 'card_play', "content": card_play}    # Client sends their move to the server

## Client example code:

    import socket
    import json

    MAX_MESSAGE_LENGTH_IN_BYTES = 4
    BUFFER_SIZE = 2048

    class ClientNetwork:
        def __init__(self, server_IP: str):
            self.socket_obj = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self.port = 5556
            self.server_IP = server_IP
            self.server_addr = (self.server_IP, self.port)

        def connect(self):
            try:
                self.socket_obj.connect(self.server_addr)
            except socket.error as e:
                print(e)

        def send(self, data):
            try:
                message = json.dumps(data)
                message_length = len(message.encode('utf-8'))
                size_header = message_length.to_bytes(MAX_MESSAGE_LENGTH_IN_BYTES, byteorder='big')
                self.socket_obj.sendall(size_header + message.encode("utf-8"))
            except socket.error as e:
                print(e)

        def receive(self):
            try:
                # Receive the length
                size_header = self.socket_obj.recv(MAX_MESSAGE_LENGTH_IN_BYTES)

                # Parse the header
                message_length = int.from_bytes(size_header[0:MAX_MESSAGE_LENGTH_IN_BYTES], byteorder='big')

                # Receive the message data
                chunks = []
                bytes_received = 0
                while bytes_received < message_length:
                    chunk = self.socket_obj.recv(min(message_length - bytes_received,
                                          BUFFER_SIZE))
                    if not chunk:
                        raise RuntimeError("ERROR")
                    chunks.append(chunk)
                    bytes_received += len(chunk)

                encoded_message = b"".join(chunks)
                test_dict = json.loads(encoded_message.decode("utf-8"))
                return test_dict
            except json.decoder.JSONDecodeError as error:
                print("JSONDecodeError: ")
                print(error)
            except ConnectionResetError as error:
                print("ConnectionResetError: ")
                print(error)
            except ConnectionAbortedError as error:
                print("ConnectionAbortedError: ")
                print(error)


    def main():
        server_ip = input("What is the server IP?")
        socket_to_server = ClientNetwork(server_ip)
        socket_to_server.connect()

        board_state = socket_to_server.receive()
        card_play = some_cool_keezen_bot(board_state)
        socket_to_server.send({"header": 'im_sending_a_card_play', "content": card_play})
