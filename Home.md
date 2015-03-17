# this is a "reading float example" with modbus-tk

#!/usr/bin/env python
# -*- coding: utf_8 -*-
"""
 Modbus TestKit: Implementation of Modbus protocol in python
 (C)2009 - Luc Jean - luc.jean@gmail.com
 (C)2009 - Apidev - http://www.apidev.fr
 This is distributed under GNU LGPL license, see license.txt
"""

import sys
import struct

import modbus_tk
import modbus_tk.defines as cst
import modbus_tk.modbus_tcp as modbus_tcp

logger = modbus_tk.utils.create_logger("console")

if __name__ == "__main__":
    try:
        #Connect to the slave
        master = modbus_tcp.TcpMaster()
		master.__init__("10.46.109.2",502,5.0) # slave IP address, modbus port num. , time out        
		dest =  master.execute(250, cst.READ_HOLDING_REGISTERS, 3933, 2)	
                # modbus address , function code , register address, reading word count(we'll convert these to float)
		raw = struct.pack('>HH', dest[0], dest[1])
		power = struct.unpack('>f',raw)[0]
		print power
except modbus_tk.modbus.ModbusError, e:
        logger.error("%s- Code=%d" % (e, e.get_exception_code()))
