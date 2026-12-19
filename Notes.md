I2C : -inter integrated circuit bus protocol,-2 wire protocol-can interface 2^7=128 devices,-low band width ,short range communication,
multiple master and muliple slave unlike(spi)[but normally one master],standard mode-100kbps,fast mode-400kbps,ultrafast mode-upto 5mbps,
synchronus(sender and receiver are active and present simultaneousl),serial clock serial data(serial communication),clock initiated by master and controal data transfer,and devices being addressed are slave,half duplex(either can send or recieve data),no need to set baud rate before communication(unlike UART)-in run time speed can be adjusted,uses 7/10 bit adressing ystem to target specific ic or device,easy to scale  
STEPS:
-1.Initially both the lines are pulled to high,master initiate the communication by sending start bit 0(normally high).
-2.Master send 7 bit slave address,and also 1 bit 0 or 1 r/w bar 1 -->read,0 -->write
-3.slave which is addressed send acknowledgement bit 0 means slave is ready
-4.8 bit datat trasnferred from master to slave
-5.slave send acknwoledgement bit 0 -->that data is bieng recieved
-6.Master sends stop bit 0 with respect to  clock


<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/a238cd9a-6e35-49c2-8c51-e004519647f1" />

HOW PRACTICALLY HAPPENS :

WRITE;

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/382edf75-c4ec-44d5-9a3a-209101db2fec" />

READ:

<img width="700" height="355" alt="image" src="https://github.com/user-attachments/assets/59948cd2-ba5b-4773-a37a-db8631b37a4e" />

CLOCK STRECHING:

if master is seding data at high frequency and and slave is not ready to respond than slave will pull down the clk to zero so there will no data corruption,using this also baud rate can be set.

