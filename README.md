# UART Controller with FIFO Buffer (Verilog HDL)

## 📌 Overview
This project implements a complete UART (Universal Asynchronous Receiver Transmitter) system in Verilog HDL with FIFO buffering for both transmission and reception.

The design uses FSM (Finite State Machine) based architecture to ensure reliable asynchronous serial communication.

---

## 🚀 Features
- UART Transmitter (TX)
- UART Receiver (RX)
- Parameterized FIFO (configurable depth)
- One-hot encoded FSM
- Start, Data, Stop bit handling
- Frame error detection
- FIFO buffering to prevent data loss

---

## 🧱 Module Description

### FIFO Module
- Parameterized depth (default = 8)
- Read and write pointers
- Status flags: full, empty

### UART Transmitter (uart_tx)
- One-hot FSM design
- States: IDLE, LOAD, LATCH, SEND, STOP
- Frame Format:
  - 1 Start bit (0)
  - 8 Data bits
  - 1 Stop bit (1)

### UART Receiver (uart_rx)
- FSM-based design
- States: IDLE, START, RECEIVE, STOP
- Mid-bit sampling
- Frame error detection
- Stores data in FIFO

### Top Module (myfirst)
- Integrates UART TX and RX
- Provides simple interface

---

## ⚙️ Parameters
- clk_per_bit : Clock cycles per UART bit
- depth       : FIFO size

---

## 📡 UART Frame Format
| Start | Data (8-bit) | Stop |
|------|-------------|------|
|  0   |  D0 - D7    |  1   |

---

## 🔄 Working

### Transmission
1. Data is written into TX FIFO
2. UART reads data when FIFO is not empty
3. Data is framed and transmitted serially

### Reception
1. Start bit detected
2. Data bits sampled
3. Stored into RX FIFO
4. Frame error flagged if stop bit invalid

---

## 🧪 Simulation Ideas
- Loopback test (TX → RX)
- FIFO full/empty testing
- Frame error testing
- Baud rate variation

---

## 🛠️ Tools Used
- Verilog HDL
-  QuestaSim 

---

## 📂 File Structure
fifo.v  
uart_tx.v  
uart_rx.v  
top.v  
README.md  

---

## 📈 Future Improvements
- Baud rate generator
- Parity bit support
- Interrupt system
- AXI interface

---

## 👨‍💻 Author
Ravi Patel

