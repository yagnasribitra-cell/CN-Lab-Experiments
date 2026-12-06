🌐 Computer Networks Lab Experiments

A collection of Computer Networks laboratory experiments implemented using Python. This repository contains practical implementations of networking concepts, beginning with DNS Client-Server communication.

---

📌 About the Project

This repository contains Computer Networks laboratory programs developed as part of academic practical work.

The first experiment demonstrates **DNS (Domain Name System) Client-Server Communication** using Python socket programming.

The project demonstrates how a client sends a domain name to a server, how the server resolves the domain name into IP address information, and how the response is returned to the client.

🎯 Objectives

- Understand the fundamentals of computer networking.
- Learn client-server communication.
- Implement socket programming using Python.
- Understand DNS name resolution.
- Explore how domain names are resolved into IP addresses.

 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Socket Programming | Client-server communication |
| DNS | Domain name resolution |
| VS Code | Development environment |
| Git & GitHub | Version control and project hosting |

## 📂 Project Structure

```text
CN-Lab-Experiments/
│
├── DNS_client.py
├── DNS_server.py
│
└── README.md
```

Experiment 1: DNS Client-Server Communication

### Description

This experiment implements DNS client-server communication using Python sockets.

**Working Process:**

1. The client enters a domain name.
2. The client sends the domain name to the server.
3. The server receives the domain name.
4. The server performs DNS resolution.
5. The server sends the IP address information back to the client.
6. The client displays the received response.

==> How to Execute

**Prerequisites:**
- Python 3 installed on your computer.
- VS Code or another Python editor.
- Internet connection for external domain resolution.

**Step 1: Clone the repository**

```bash
git clone https://github.com/yagnasribitra-cell/CN-Lab-Experiments.git
```

**Step 2: Open the project folder**

```bash
cd CN-Lab-Experiments
```

**Step 3: Start the DNS Server**

Open the first terminal:

```bash
python DNS_server.py
```

**Step 4: Start the DNS Client**

Open a second terminal:

```bash
python DNS_client.py
```

Follow the prompts in the client terminal.

*Note: Make sure the server is running before starting the client. Both programs must use matching connection settings.*

 📚 Learning Outcomes

After completing this experiment, I learned:

- Basics of DNS and domain name resolution.
- Client-server architecture.
- Python socket programming.
- Sending and receiving data over a network.
- Handling networking errors.

 🚀 Future Enhancements

- Add more Computer Networks laboratory experiments.
- Implement additional networking protocols.
- Improve error handling and user interaction.
- Include experiment screenshots and output demonstrations.

 👩‍💻 Author

**Yagnasri Bitra**

GitHub: [@yagnasribitra-cell](https://github.com/yagnasribitra-cell)

---

⭐ If you find this repository useful, feel free to explore and learn from the experiments.

**Computer Networks Lab | Python | Networking | Socket Programming**
