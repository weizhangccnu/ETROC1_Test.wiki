# ETROC1 DAQ system user's guide
## 1. Introduction
The ETROC1 DAQ system block diagram is shown in below figure. It has 5 main parts: ETROC1 Array Test Board, FPGA evaluation board, PC, Si5338 evaluation board, and some instruments. 
* The ETROC1 Array board is the target test board of this DAQ system. 
* KC705 FPGA evaluation board is the bridge between the ETROC1 Array test board and PC. It configures the ETROC1 chip and receives 1.28 Gbps serial data that comes from DMRO (Diagnostic Mode Readout) via integrated GTX IP.
* PC as host communicates with KC705 FPGA evaluation board to sent configuration command and receive data via 1000M ethernet cable. It also can configure Si5338 Evaluation board via USB cable to change output clock frequency and delay and remotely control instruments through USB cable or GPIB cable. All the configuration commands are based on python script on PC.
* Si5538 evaluation board mainly provides 160 MHz clock for KC705 EVB as GTX reference clock.
* Instruments such as power supply, clock generator, and oscilloscope are used to provide proper supply voltage and clock to ETROC1 Array test board or monitor output signals of ETROC1 Array test board.

[<img src="https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/ETROC1_DAQ_Block_Diagram.png" width="800"/>](https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/ETROC1_DAQ_Block_Diagram.png)

In order to achieve good performances and correct test results, the interconnection between each part should be stable and firm.

## 2. Hardware 
#### **1. Power Supply**
  * The ETROC1 Array test need 6 group 1.2 V power supply for ETROC1 chip and 1 group 3.3 V power supply for differential-to-single-end chip and voltage reference. Each power supply detail information is listed as below.
  * VDD_Discri = 1.2 V, IDD_Discri_Max < **11.7** mA （**PS: the label between VDD_Discri and VDD_CLK was swapped by mistake!!!**）
  * VDD_CLK = 1.2 V, IDD_CLK_Max < **6.5** mA
  * VDD_Dig = 1.2 V, IDD_Dig_Max < **49.6** mA (PS: actually IDD_Dig will be greater than 49.6 sometimes)
  * VDD_IO = 1.2 V, IDD_IO_Max < **32.9** mA
  * VDD_QInj = 1.2 V, IDD_QInj < **1.6** mA
  * VDD_PA = 1.2 V, IDD_PA < **11.2** mA 
  * VDD_3V3 = 3.3 V, IDD_3V3 < **10** mA

#### **2. High Voltage Power Supply**
  * The LGAD Sensor need a negative high voltage that is provided by external High voltage power supply when it is work. The negative high voltage is not less than **-200 V** in actually testing process.
  * When you power on or power off high voltage power supply, you should make sure that the high power voltage should be set to 0 to avoid damaging LGAD sensor.
  * The high power supply voltage should be set with the proper steps (-10 V) from 0V to -200 V or form -200 V to 0 V.
#### **3. Clock Generator**
  * The Clock Generator is used to provide 1.28 GHz differential clock to ETROC1 Chip via 1.28 GHz clock input pins. The input 1.28 GHz clock will be divided into 320 MHz and 40 MHz clock for each pixel. The clock distribution system block diagram of ETROC1 Array chip is shown in below figure.
![ETROC1 Array Clock distribution block diagram](https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/ETROC1_Array_Clock_Distribution.png)
  * A phase shifter that can be used to adjust the 320 MHz and 40 MHz clock phase step by step was integrated into the ETROC1 chip.
#### **4. I2C Interface**
  * A I2C master was implemented into the FPGA to communicate with the ETROC1 chip's internal I2C slave. The Interface of I2C on FPGA EVB is shown in below figure.
![I2C Interface on FPGA EVB](https://github.com/weizhangccnu/ETROC1_Test/blob/master/ETROC1_TDC_Test/Img/I2C_Interface_Mapping.png)
  * The SDA and SCL signal are mapped to the PIN 18 and PIN 20 of connector **J46** on KC705 FPGA evaluation board. The VDD1V8 and GND are provide the power to I2C level shifter on ETROC1 Array test board.
#### **5. GTX Interface**
  * The GTX stands for gigabit transceiver that is used to receive 1.28 Gbps serial data from ETROC1 chip. The below figure shows the GTX interface that we used on KC705 evaluation board.

![GTX_Interface_Schematic](https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/GTX_Interface_Schematic.png)
  * The SMA_MGT_REFCLK_P/N represents GTX reference clock input that should be provided a pair of 160 MHz different clock via Si5338 EVB and the SMA_MGT_RX_P/N represents the GTX receive data input that should be connected to the 1.28 Gbps serial data output pins on ETROC1 Array test board.  

## 3. FPGA firmware
  * The firmware for FPGA has already been synthesized and implemented on Vivado 2018.2 IDE. You can configure the FPGA with .bit file or .mcs file according to your habit. I recommand that you can use .mcs to configure your FPGA when power up each time.
  * Here is link of FPGA configuration file (.mcs and .bit): [FPGA Configuration files](https://github.com/weizhangccnu/ETROC1_Test/tree/master/ETROC1_TDC_Test/ETROC1_TDC_Test_Firmware/kc705_ETROC1_TDC_Test_20191030/kc705_mig.runs/impl_1)
## 4. Python script
#### **1. Python script structure**
  * All the configuration commands are based on python script on PC, it mainly includes three modules that are listed as below.
  * The **command_interpret.py** script is a class for socket communication.
  * The **ETROC1_ArrayReg.py** script is a class for ETROC1 Array chip I2C register data organization.
  * The **ETROC1_ArrayReg_Control.py** script includes all kinds of functions such as I2C write/read, DDR3 data storage, Ethernet communication, generate data file and log file.

[<img src="https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/ETROC1_DAQ_Software_Structure.png" width="400"/>](https://github.com/weizhangccnu/ETROC1_Test/blob/master/Img/ETROC1_DAQ_Software_Structure.png)
#### **2. command_interpret.py**
  * **command_interpret.py** is the python class that was used to communicate with FPGA via ethernet cable. Each private function of this class has already been verified.
#### **3. ETROC1_ArrayReg.py**
  * **ETROC1_ArrayReg.py** is the python class that to set I2C register default values and configure any 1-bit, 2-bit or more-bit of the I2C register values.
  * For example, if you want to enable the charge injection of pixel 0, you can invoke the function of `set_EN_QInj7_0(0x01)` in this class to enable the charge injection of pixel 0. 
  * The definition of each register have been summarized in the ETROC1 Design document and here is the link:[ETROC1 Design Document](https://fermicloud-my.sharepoint.com/:w:/g/personal/qsun_services_fnal_gov/EX3G65eLKOBAuJ5rUCkCv18Bh1C8oHU6fGGjjgIfksJLPw?rtime=6xKBQ19X2Eg)
#### **4. ETROC1_ArrayReg_Control.py**
  * The **ETROC1_ArrayReg_Control.py** is the top level python script to configure I2C register, read back 1.28 Gbps serial data, and generate data/log file. 
  * Generating data and log file directories, the code is listed as below
```python
userdefinedir = "Jitter_Performance_P%d_QInj=1M25"                    # user defined data storing directory
userdefinedir_log = "Jitter_Performance_P%d_QInj=1M25_log"            # user defined log storing directory
##  Creat a directory named path with date of today
today = datetime.date.today()
todaystr = today.isoformat() + "_Array_Test_Results"
try:
    os.mkdir(todaystr)
    print("Directory %s was created!"%todaystr)
except FileExistsError:
print("Directory %s already exists!"%todaystr)
userdefine_dir = todaystr + "./%s"%userdefinedir
userdefine_dir_log = todaystr + "./%s"%userdefinedir_log
try:
    os.mkdir(userdefine_dir)
    os.mkdir(userdefine_dir_log)
except FileExistsError:
    print("User define directories already created!!!")
```
  * **I2C write and read**
    * We should write and read I2C register of ETROC1 Array chip once in each test. The log file to record I2C register configuration data was also generated simultaneously. The I2C register write and read function explained as below.
```python
## I2C write slave device
# @param mode[1:0] : '0'is 1 bytes read or wirte, '1' is 2 bytes read or write, '2' is 3 bytes read or write
# @param slave[7:0] : slave device address
# @param wr: 1-bit '0' is write, '1' is read
# @param reg_addr[7:0] : register address
# @param data[7:0] : 8-bit write data
def iic_write(mode, slave_addr, wr, reg_addr, data)
```
```python
## I2C read slave device
# @param mode[1:0] : '0'is 1 bytes read or wirte, '1' is 2 bytes read or write, '2' is 3 bytes read or write
# @param slave[6:0]: slave device address
# @param wr: 1-bit '0' is write, '1' is read
# @param reg_addr[7:0] : register address
def iic_read(mode, slave_addr, wr, reg_addr)
```

```python
# write I2C slave A and B, ETROC1 Array chip includes two I2C slaves called slave A and salve B.
for i in range(len(reg_val)):
    time.sleep(0.01)
    if i < 32:                                                      # I2C slave A write
        iic_write(1, slaveA_addr, 0, i, reg_val[i])
    else:                                                           # I2C slave B write
        iic_write(1, slaveB_addr, 0, i-32, reg_val[I])
```
```python
for j in range(len(reg_val)):
    time.sleep(0.01)
    if j < 32:
        iic_read_val += [iic_read(0, slaveA_addr, 1, j)]            # I2C slave A read
    else:
        iic_read_val += [iic_read(0, slaveB_addr, 1, j-32)]         # I2C slave B read
```
  * **Receiving 1.28 Gbps serial data and Fetching DDR3 data**
    * The 1.28 Gbps serial data will be received by GTX, stored into on board DDR3, and then fetched to PC from FPGA via ethernet. The code for receiving data is shown in below.
    * The input parameter data_num is the user define number that defines how many data you want to fetch from DDR3. The total data fetched from DDR3 is data_num * 50000 that will be returned finally. 

```python
def test_ddr3(data_num):
    cmd_interpret.write_config_reg(0, 0x0000)       # written disable

    cmd_interpret.write_pulse_reg(0x0040)           # reset fifo32to256pypypy
    time.sleep(0.1)

    print("sent pulse!")

    write_data_into_ddr3(1, 0x0000000, 0x6000000)   # set write begin address and post trigger address and wrap around
    cmd_interpret.write_pulse_reg(0x0008)           # writing start
    time.sleep(0.1)
    ## writing DDR3 first, then enable fifo32to256 write enable
    cmd_interpret.write_config_reg(0, 0x0001)       # written enable fifo32to256
    time.sleep(0.001)
    cmd_interpret.write_pulse_reg(0x0010)           # writing stop

    time.sleep(2)
    cmd_interpret.write_config_reg(0, 0x0000)       # write disable fifo32to256
    time.sleep(4)
    read_data_from_ddr3(0x6000000)                  # set read begin address

    data_out = []
    ## memoryview usage
    for i in range(data_num):
        data_out += cmd_interpret.read_data_fifo(50000)           # reading start
        time.sleep(0.01)
    return data_out
``` 
  * **Fetched data is written into dat file**
    * The fetched data from DDR3 will be stored into a dat file according to TOA_Code[9:0], TOT_Code[8:0], Cal_Code[9:0], and hitFlag orderly.
```python
data_out = test_ddr3(Total_point)                           ## num: The total fetch data num * 50000
with open("./%s/%s/%s.dat"%(todaystr, userdefinedir, filename),'w') as infile:
    for i in range(len(data_out)):
        if Test_Pattern_Mode_Output == 1:
            infile.write("%d\n"%(data_out[i]))
        else:
            TDC_data = []
            for j in range(30):
            TDC_data += [((data_out[i] >> j) & 0x1)]
            hitFlag = TDC_data[0]
            TOT_Code1 = TDC_data[29] << 8 | TDC_data[28] << 7 | TDC_data[27] << 6 | TDC_data[26] << 5 | TDC_data[25] << 4 | TDC_data[24] << 3 | TDC_data[23] << 2 | TDC_data[22] << 1 | TDC_data[21]
            TOA_Code1 = TDC_data[20] << 9 | TDC_data[19] << 8 | TDC_data[18] << 7 | TDC_data[17] << 6 | TDC_data[16] << 5 | TDC_data[15] << 4 | TDC_data[14] << 3 | TDC_data[13] << 2 | TDC_data[12] << 1 | TDC_data[11]
            Cal_Code1 = TDC_data[10] << 9 | TDC_data[9] << 8 | TDC_data[8] << 7 | TDC_data[7] << 6 | TDC_data[6] << 5 | TDC_data[5] << 4 | TDC_data[4] << 3 | TDC_data[3] << 2 | TDC_data[2] << 1 | TDC_data[1]
            # print(TOA_Code1, TOT_Code1, Cal_Code1, hitFlag)
            infile.write("%3d %3d %3d %d\n"%(TOA_Code1, TOT_Code1, Cal_Code1, hitFlag))
```
  * **User frequently set parameters**
```python
Pixel_Num = 15                              # which pixel was chose by software
# QInjection Setting
QSel = 6                                    # set charges of charge injection, from 0 to 31
# PreAmp setting
CLSel = 0                                   # load capacitor of PreAmp 
RfSel = 2                                   # feedback resistor of PreAmp
IBSel = 7                                   # Current Bias of PreAmp, from 0 to 7

Board_num = 1                               # Board ID show in tag
EnScr = 1                                   # Enable or disable FPGA internal Scrambler
DMRO_revclk = 0                             # Sample clock polarity
Test_Pattern_Mode_Output = 0                # 0: TDC output data, 1: Counter output data
TDC_testMode = 0                            # 0: TDC work on normal mode, 1: TDC work on test mode
TDC_Enable = 1                              # TDC enable for all pixels
PhaseAdj = 90                               # Phase of phase shifter
Total_point = 4                             # Total fetch data = Total_point * 50000
External_RST = 0                            # External reset visual switch, the external reset signal was generated by power supply
Fetch_Data = 1                              # Turn On fetch data

DAC_P0 = 0x000                              # Set each pixel DAC value
DAC_P1 = 0x000
DAC_P2 = 0x000
DAC_P3 = 0x000
DAC_P4 = 0x000
DAC_P5 = 0x000
DAC_P6 = 0x000
DAC_P7 = 0x000
DAC_P8 = 0x000
DAC_P9 = 0x000
DAC_P10 = 0x000
DAC_P11 = 0x000
DAC_P12 = 0x000
DAC_P13 = 0x000
DAC_P14 = 0x000
DAC_P15 = 0x000

DAC_Value = [DAC_P0, DAC_P1, DAC_P2, DAC_P3, DAC_P4, DAC_P5, DAC_P6, DAC_P7, DAC_P8,\
             DAC_P9, DAC_P10, DAC_P11, DAC_P12, DAC_P13, DAC_P14, DAC_P15]
DAC_Value[Pixel_Num] = DAC_Pixel
print(DAC_Value)
DAC_Config(DAC_Value)


# charge injection setting
ETROC1_ArrayReg1.set_QSel(QSel)

# Enable Charge Injection according to Pixel_Num
QInj_Enable = [[0x01, 0x00], [0x02, 0x00], [0x04, 0x00], [0x08, 0x00], [0x10, 0x00], [0x20, 0x00], [0x40, 0x00], [0x80, 0x00],\
               [0x00, 0x01], [0x00, 0x02], [0x00, 0x04], [0x00, 0x08], [0x00, 0x10], [0x00, 0x20], [0x00, 0x40], [0x00, 0x80]]
ETROC1_ArrayReg1.set_EN_QInj7_0(QInj_Enable[Pixel_Num][0])       # Enable QInj7~0
ETROC1_ArrayReg1.set_EN_QInj15_8(QInj_Enable[Pixel_Num][1])      # Enable QInj15~8
```
## 5. Known issues on ETROC1 Array Board
  * Until now, we found two issues on ETROC1 Array board. The two known issues are listed as below:
    1. The label between **VDD_Discri** and **VDD_Dig** was swapped by mistake on the ETROC1 Array board silkscreen layer.
    2. The label between **SCL** and **SDA** was also swapped by mistake on the ETROC1 Array board silkscreen layer. The SDA and SCL are connected to the level shifter. The SDA_DRT and SCL_DRT are directly connected to the pins of ETROC1 chip.
