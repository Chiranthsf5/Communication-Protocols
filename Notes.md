# **I2C (Inter-Integrated Circuit) Protocol**

- **I2C:** Inter-Integrated Circuit bus protocol.
- **2-wire protocol:** Uses two communication lines:
  - **SCL (Serial Clock Line)**
  - **SDA (Serial Data Line)**
- Can interface up to \\(2^7 = 128\\) devices (7-bit addressing).
- Low bandwidth.
- Short-range communication.
- Supports multiple masters and multiple slaves (unlike SPI, which normally uses one master).
- **Standard Mode:** 100 kbps.
- **Fast Mode:** 400 kbps.
- **Ultra-Fast Mode:** Up to 5 Mbps.
- **Synchronous communication:** Sender and receiver are synchronized using a common clock.
- **Serial communication:** Data is transferred serially through the SDA line.
- Clock is initiated and controlled by the master to coordinate data transfer.
- Devices are identified using their respective slave addresses.
- **Half-duplex communication:** Data can be transmitted or received, but not simultaneously.
- No need to set a baud rate before communication (unlike UART). Communication speed can be adjusted during runtime.
- Uses a 7-bit or 10-bit addressing system to target a specific IC or device.
- Easy to scale by connecting multiple devices to the same bus.

## **Steps involved in I2C communication**

1. Initially, both SDA and SCL lines are pulled HIGH.
2. The master initiates communication by sending a **START condition** (SDA transitions from HIGH to LOW while SCL remains HIGH).
3. The master sends the **7-bit slave address**, followed by 1 bit indicating the R/W operation:
   - `1` → Read
   - `0` → Write
4. The addressed slave sends an **ACK (Acknowledgement) bit**:
   - `0` → Acknowledgement.
5. An 8-bit data packet is transferred from the master to the slave.
6. The slave sends another **ACK bit (**`0`**)**, indicating that the data has been received.
7. The master sends a **STOP condition** (SDA transitions from LOW to HIGH while SCL remains HIGH).

Note: Formatting and wording have been organized while retaining your original points.


<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/a238cd9a-6e35-49c2-8c51-e004519647f1" />

HOW PRACTICALLY HAPPENS :

WRITE;

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/382edf75-c4ec-44d5-9a3a-209101db2fec" />

READ:

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/59948cd2-ba5b-4773-a37a-db8631b37a4e" />

CLOCK STRECHING:

if master is seding data at high frequency and and slave is not ready to respond than slave will pull down the clk to zero so there will no data corruption,using this also baud rate can be set.

ADVANTAGES :                                                               DISADVANTAGES:
-only 2 wire                                                          -slower than SPI        
-multiple master multiple slave                                       -only 8 bit DATA transfer
-ACK/NACK conformation that each fame is tranferred succesfuly.       -More complicated hardware internal layout


