# Online Chat Application (Java)

## Overview
This project implements a simple online chat application using Java socket programming. 
It demonstrates fundamental concepts of network communication, including client–server 
architecture, message broadcasting, and multithreading. The system allows multiple clients 
to connect to a central server and exchange text-based messages in real time.

## Features
- Multi-client communication
- Unique user ID assignment
- Real-time message broadcasting
- Concurrent client handling using threads
- Text-based user interface

## Project Structure
ChatServer.java  
ChatClient.java  
README.md  
Screenshots/  

## How It Works

### Server
- Listens for incoming client connections using `ServerSocket`.
- Assigns each client a unique user ID.
- Stores active clients in a thread-safe map.
- Broadcasts messages to all connected clients except the sender.
- Handles each client in a separate thread.

### Client
- Connects to the server using `Socket`.
- Sends user input to the server.
- Receives broadcast messages through a background thread.
- Displays messages in a simple console interface.

## How to Run

### 1. Start the Server
Compile and run:
javac ChatServer.java
java ChatServer

### 2. Start Clients
Open multiple terminal windows and run:
javac ChatClient.java
java ChatClient

Each client will:
- Connect to the server
- Receive a unique user ID
- Send and receive messages

### 3. Chatting
Type any message in the client terminal and press Enter.  
All connected clients will receive the broadcast.

## Requirements Satisfied
- Socket programming  
- Multi-client communication  
- Message broadcasting  
- Thread management  
- Text-based user interface  
- Clean and documented code

## Screenshots
(Add your screenshots here)
