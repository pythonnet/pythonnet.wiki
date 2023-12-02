**Environment **
Python 3.10.10
pythonnet 3.0.3
operation system windows 11 64bit
.net SDK 5.0.407
.net SDK6.0.417
.net Framework 4.7.2 , 4.5.2
![image](https://github.com/pythonnet/pythonnet/assets/32754702/991b1826-750b-47ae-971d-da9d32099904)


Details:
I am new to Python, and recently I want to reverse engineering one of the pyinstaller exe into bunch of py and pyc.
The UI is use C# WPF and main function is to use python.
I have two issue / question :
1. Why it show **cannot find reference 'addreference' in 'clr.py'**
![image](https://github.com/pythonnet/pythonnet/assets/32754702/2a323249-dc24-484a-8ac3-0ab0a668234e)

2. is reference "System, wpf\\PresentationFramework, System.Windows.Forms, System.Data, System.Collections.Specialized, System.Collections" those refer to *.dll in the path "C:\Program Files (x86)\dotnet\shared\Microsoft.NETCore.App\",  I can't find system.dll, but rest of them all can be find(eg. System.Collections.dll).

I am really new to coding, please help me!
Really appreciate your help!

Code as below
`
import clr

clr.AddReference('System')
clr.AddReference('wpf\\PresentationFramework')
clr.AddReference('System.Windows.Forms')
clr.AddReference('System.Data')
clr.AddReference('System.Collections.Specialized')
clr.AddReference('System.Collections')
from System.IO import *
from System.Windows.Markup import XamlReader
from System.Windows import *
from System.Threading import Thread, ThreadStart, ApartmentState
from System.Windows.Controls import *
from System.Windows.Data import Binding
from System.Data import Data as WPFData
from System.Collections.Specialized import NotifyCollectionChangedEventHandler
import System.Windows.Forms as System
import logTools as lt
import shelve
import time
import re
import datetime
import os
import copy
from System.Windows.Input import Key
from System.Xml import *
import datetime
from dateutil.parser import parse
from multiprocessing import Process
from System import DateTime as SysDateTime
import sys
from pathlib import Path
import zmq

class LogParser_Option:
    IncludeStandardTestLog = bool()
    IncludeRFCalibrationLog = bool()
    IncludeUnknownLog = bool()
    
    def __init__(self):
        self.IncludeStandardTestLog = True
        self.IncludeRFCalibrationLog = False
        self.IncludeUnknownLog = False

class LogParserWindow_Option(System.Windows.Forms.Form):
    button_OK = System.Windows.Forms.Button()
    groupBox_DataSource = System.Windows.Forms.GroupBox()
    checkBox_RFCalibrationLog = System.Windows.Forms.CheckBox()
    toolTip1 = System.Windows.Forms.ToolTip()
    checkBox_StandardTestLog = System.Windows.Forms.CheckBox()
    checkBox_Unknown = System.Windows.Forms.CheckBox()
    parseLogOptionsFile = str()
    LogParser_Option = LogParser_Option()
    
    def __init__(self):
        self.parseLogOptionsFile = 'parseLogSetup.db'
        self.InitializeComponent()

    
    def InitializeComponent(self):
        self.LogParser_Option.IncludeStandardTestLog = True
        self.LogParser_Option.IncludeRFCalibrationLog = False
        self.LogParser_Option.IncludeUnknownLog = False
        isOptionDBExist = os.path.exists(self.parseLogOptionsFile + '.dat')
    # WARNING: Decompyle incomplete

    
    def Form_Load(self, sender, e):
        self.checkBox_StandardTestLog.Checked = self.LogParser_Option.IncludeStandardTestLog
        self.checkBox_RFCalibrationLog.Checked = self.LogParser_Option.IncludeRFCalibrationLog
        self.checkBox_Unknown.Checked = self.LogParser_Option.IncludeUnknownLog
        print('loaded')

    
    def button_OK_Click(self, sender, e):
        self.LogParser_Option.IncludeStandardTestLog = self.checkBox_StandardTestLog.Checked
        self.LogParser_Option.IncludeRFCalibrationLog = self.checkBox_RFCalibrationLog.Checked
        self.LogParser_Option.IncludeUnknownLog = self.checkBox_Unknown.Checked
        with shelve.open(self.parseLogOptionsFile) as parseLogOptionsFileDB:
            parseLogOptionsFileDB['option'] = self.LogParser_Option
            # None(None, None, None)
    # WARNING: Decompyle incomplete

class LogParserWindow(Window):
    SavedSettingsFile = str()
    regexpHistoryFile = str()
    regexpExportFile = str()
    regexpImportFile = str()
    
    def __init__(self):
        self.logTool1 = lt.logTool()
        self.logTool1.marker_multipath = True
        self.MSAtoolPath = 'MSAtool\\MSAtool.exe'
        self.SavedSettingsFile = 'savedSettings.db'
        self.regexpHistoryFile = 'regexpHistory.db'
        self.regexpExportFile = 'temp.db'


...
`
