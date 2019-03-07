# 1. What BaseTools has changed in order to be compatible with Python2 and Python3?
**a). If Python2 has a built-in module or its methods that doesn't exist in Python3,replace it with 
another appropriate methods. For example, 'itertools', 'IterableUserDict', 'long', 'reduce',
'argparse.ArgumentParser', 'get_bytes_le', 'iteritems', 'xrange'.

**b). If Python2 and Python3 have the same built-in modules and methods, but the use of the module 
or method or the output data is inconsistent, other means or constraints are needed to make it 
consistent. For example, 'map', 'super', 'division', Sort dict and set, Dict attribute such as 
'dict.items', 'dict.values', 'dict.keys'.

**c). Some of the changes are due to problems with Python2 and Python3 coding.
For example, File IO operations, data output from the uuid module, Bytes string, 'Struck.pack', 'Struck.unpack'.

**d). Update windows and linux run scripts file.
The main solution is to choose the Python version independently.

# 2. How is each problem solved?
**a). If Python2 has a built-in module or its methods that doesn't exist in Python3,replace it with 
another appropriate methods.
**1). 'long':              'long' change to 'int'.
**2). 'get_bytes_le':      'get_bytes_le' change to 'bytes_le'.
**3). 'iteritems':         'iteritems' change to 'items'.
**4). 'xrange':            'xrange' change to 'range'.
**5). 'itertools':         'itertools.ifilter' change to 'filter','itertools.imap' change to 'map'.You can also use loop statements.
**6). 'IterableUserDict':  'from UserDict import IterableUserDict' change to 'from collections import OrderedDict'.
**7). 'reduce':             Reduce is a built-in module in Python2 but it needs to be imported in Python3. 'from functools import reduce'.
**8). 'ArgumentParser':     Python3 is missing the 'version' parameter from Python2.Define this argument yourself using 'add argument',
Parser.add_argument("--version", action='version', version=__version__).

**b). If Python2 and Python3 have the same built-in modules and methods, but the use of the module 
or method or the output data is inconsistent, other means or constraints are needed to make it consistent.
**1). 'map':               'map(argument)' change to 'list(map(argument))'
**2). 'super':              You can delete it directly or override the methods of the parent class
**3). 'division':          '//' change to '/'
**4). 'Dict attribute':    'dict.values' change to 'list(dict.values)', 'dict.items' change to 'list(dict.items)', etc.

**c). Some of the changes are due to problems with Python2 and Python3 coding.

**1). File IO operations:   Note the use of "w" and "wb","r" and "rb"."codecs.open","io.open" can specify the 
encoding of the open file.  SaveFileOnChange(): The third parameter determines the write mode for "w" or "wb".
**2). uuid module:         'uuid.UUID(Value).bytes_le',It's a byte in Python3 but it's a string in Python2.
When Python3 uses the str() method, the result begins with "b'".
**3). Bytes string:         BytesIO('') change to BytesIO(). You can also use lists instead of BytesIO or StringIO.
Some of the strings that you write in your program need to be preceded by "b" or use the bytearray() function. 
**4). Struck:              'unpack' and 'pack' can specify the encoding of the data.

**d). Update windows and linux run scripts file.
**1). PYTHON_COMMAND is used within the program as the python application and can be specified directly.
For example, PYTHON_COMMAND=C:\python2\python.exe 
**2). Use Python3 based on PYTHON3_ENABLE environment. if PYTHON3_ENABLE is equal to the TRUE, PYTHON_COMMAND is 
automatically set to Python3 applications. If PYTHON3_ENABLE is set to a different value, the Python2 
setup process will be validated. Python3 is used by default if PYTHON3_ENABLE is not defined.
**3). If tool is applied to Windows system, using Python2 applications must set PYTHON3_ENABLE not equal to TRUE 
and then set PYTHON_HOME in the same way as before.
**4). If tool is applied to Linux system, using Python2 applications must set PYTHON3_ENABLE not equal to TRUE.


