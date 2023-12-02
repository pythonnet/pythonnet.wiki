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

2. is reference System, wpf\\PresentationFramework, System.Windows.Forms, System.Data, System.Collections.Specialized, System.Collections. those refer to *.dll in the path "C:\Program Files (x86)\dotnet\shared\Microsoft.NETCore.App\",  I can't find system.dll, but rest of them all can be find(eg. System.Collections.dll).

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
        self.regexpImportFile = 'temp.db'
        self.parseLogOptionsFile = 'parseLogSetup.db'
        stream = StreamReader(str(Path(sys.argv[0]).parent.absolute()) + '\\LogParserWindow.xaml')
        self.window = XamlReader.Load(stream.BaseStream)
        self.Closing += RoutedEventHandler(self.WindowClosing)
        self.window.SizeChanged += RoutedEventHandler(self.Window_SizeChanged)
        self.MenuItemSave = LogicalTreeHelper.FindLogicalNode(self.window, 'MenuItem_Save')
        self.MenuItemSave.Click += RoutedEventHandler(self.MenuItemSaveClick)
        self.MenuItemImport = LogicalTreeHelper.FindLogicalNode(self.window, 'MenuItem_Import')
        self.MenuItemImport.Click += RoutedEventHandler(self.MenuItemImportClick)
        self.MenuItemOptions = LogicalTreeHelper.FindLogicalNode(self.window, 'MenuItem_Options')
        self.MenuItemOptions.Click += RoutedEventHandler(self.MenuItemOptionsClick)
        self.MenuItemAbout = LogicalTreeHelper.FindLogicalNode(self.window, 'MenuItem_about')
        self.MenuItemAbout.Click += RoutedEventHandler(self.MenuItemAboutClick)
        self.ButtonSaveSetting = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_SaveSetting')
        self.ButtonSaveSetting.Click += RoutedEventHandler(self.ButtonSaveSettingClick)
        self.ButtonImportSetting = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_ImportSetting')
        self.ButtonImportSetting.Click += RoutedEventHandler(self.ButtonImportSettingClick)
        self.ButtonRemoveSetting = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_RemoveSetting')
        self.ButtonRemoveSetting.Click += RoutedEventHandler(self.ButtonRemoveSettingClick)
        self.ButtonClearSetting = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_ClearSetting')
        self.ButtonClearSetting.Click += RoutedEventHandler(self.ButtonClearSettingClick)
        self.ButtonAddResultFilePath = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_AddResultFilePath')
        self.ButtonAddResultFilePath.Click += RoutedEventHandler(self.ButtonAddResultFilePathClick)
        self.ButtonAddRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_AddRegExp')
        self.ButtonAddRegExp.Click += RoutedEventHandler(self.ButtonAddRegExpClick)
        self.ButtonRemoveRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_RemoveRegExp')
        self.ButtonRemoveRegExp.Click += RoutedEventHandler(self.ButtonRemoveRegExpClick)
        self.ButtonExportRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_ExportRegExp')
        self.ButtonExportRegExp.Click += RoutedEventHandler(self.ButtonExportRegExpClick)
        self.ButtonImportRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_ImportRegExp')
        self.ButtonImportRegExp.Click += RoutedEventHandler(self.ButtonImportRegExpClick)
        self.ButtonMoveUpRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_MoveUpRegExp')
        self.ButtonMoveUpRegExp.Click += RoutedEventHandler(self.ButtonMoveUpRegExpClick)
        self.ButtonMoveDownRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_MoveDownRegExp')
        self.ButtonMoveDownRegExp.Click += RoutedEventHandler(self.ButtonMoveDownRegExpClick)
        self.ButtonCopyHistoryReg = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_CopyHistoryReg')
        self.ButtonCopyHistoryReg.Click += RoutedEventHandler(self.ButtonCopyHistoryRegClick)
        self.ButtonRemoveHistoryRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_RemoveHistoryReg')
        self.ButtonRemoveHistoryRegExp.Click += RoutedEventHandler(self.ButtonRemoveHistoryRegExpClick)
        self.ButtonAddLogPath = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_AddLogPath')
        self.ButtonAddLogPath.Click += RoutedEventHandler(self.ButtonAddLogPathClick)
        self.ButtonRemoveLogPath = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_RemoveLogPath')
        self.ButtonRemoveLogPath.Click += RoutedEventHandler(self.ButtonRemoveLogPathClick)
        self.ButtonCopyLogPath = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_CopyLogPath')
        self.ButtonCopyLogPath.Click += RoutedEventHandler(self.ButtonCopyLogPathClick)
        self.ButtonParseLog = LogicalTreeHelper.FindLogicalNode(self.window, 'Button_ParseLog')
        self.ButtonParseLog.Click += RoutedEventHandler(self.ButtonParseLogClick)
        self.ComboBoxSavedSettings = LogicalTreeHelper.FindLogicalNode(self.window, 'ComboBox_SavedSettings')
        self.ListBoxLogPath = LogicalTreeHelper.FindLogicalNode(self.window, 'ListBox_LogPath')
        self.ListBoxLogPath.AllowDrop = True
        self.ListBoxLogPath.DragEnter += DragEventHandler(self.ListBoxLogPath_DragEnter)
        self.ListBoxLogPath.Drop += DragEventHandler(self.ListBoxLogPath_Drop)
        self.CheckBoxlog = LogicalTreeHelper.FindLogicalNode(self.window, 'CheckBox_log')
        self.CheckBoxlog.Checked += RoutedEventHandler(self.CheckBoxlog_Checked)
        self.CheckBoxlog.Unchecked += RoutedEventHandler(self.CheckBoxlog_Unchecked)
        self.CheckBoxtxt = LogicalTreeHelper.FindLogicalNode(self.window, 'CheckBox_txt')
        self.CheckBoxtxt.Checked += RoutedEventHandler(self.CheckBoxtxt_Checked)
        self.CheckBoxtxt.Unchecked += RoutedEventHandler(self.CheckBoxtxt_Unchecked)
        self.CheckBoxjson = LogicalTreeHelper.FindLogicalNode(self.window, 'CheckBox_json')
        self.CheckBoxjson.Checked += RoutedEventHandler(self.CheckBoxjson_Checked)
        self.CheckBoxjson.Unchecked += RoutedEventHandler(self.CheckBoxjson_Unchecked)
        self.RadioButtontcs = LogicalTreeHelper.FindLogicalNode(self.window, 'RadioButton_tcs')
        self.RadioButtontcs.Checked += RoutedEventHandler(self.RadioButtontcs_Checked)
        self.RadioButtontcs.Unchecked += RoutedEventHandler(self.RadioButtontcs_Unchecked)
        self.RadioButtonothers = LogicalTreeHelper.FindLogicalNode(self.window, 'RadioButton_others')
        self.RadioButtonothers.Checked += RoutedEventHandler(self.RadioButtonothers_Checked)
        self.RadioButtonothers.Unchecked += RoutedEventHandler(self.RadioButtonothers_Unchecked)
        self.RadioButtonmtp = LogicalTreeHelper.FindLogicalNode(self.window, 'RadioButton_mtp')
        self.RadioButtonmtp.Checked += RoutedEventHandler(self.RadioButtonmtp_Checked)
        self.RadioButtonmtp.Unchecked += RoutedEventHandler(self.RadioButtonmtp_Unchecked)
        self.ToggleButtonExcludeFolders = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_ExcludeFolders')
        self.ToggleButtonExcludeFolders.Checked += RoutedEventHandler(self.ToggleButtonExcludeFolders_Checked)
        self.ToggleButtonExcludeFolders.Unchecked += RoutedEventHandler(self.ToggleButtonExcludeFolders_Unchecked)
        self.ToggleButtonExcludeFiles = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_ExcludeFiles')
        self.ToggleButtonExcludeFiles.Checked += RoutedEventHandler(self.ToggleButtonExcludeFiles_Checked)
        self.ToggleButtonExcludeFiles.Unchecked += RoutedEventHandler(self.ToggleButtonExcludeFiles_Unchecked)
        self.ToggleButtonIncludeFiles = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_IncludeFiles')
        self.ToggleButtonIncludeFiles.Checked += RoutedEventHandler(self.ToggleButtonIncludeFiles_Checked)
        self.ToggleButtonIncludeFiles.Unchecked += RoutedEventHandler(self.ToggleButtonIncludeFiles_Unchecked)
        self.ToggleButtonbyTSR = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byTSR')
        self.ToggleButtonbyTSR.Checked += RoutedEventHandler(self.ToggleButtonbyTSR_Checked)
        self.ToggleButtonbyTSR.Unchecked += RoutedEventHandler(self.ToggleButtonbyTSR_Unchecked)
        self.ToggleButtonbySN = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_bySN')
        self.ToggleButtonbySN.Checked += RoutedEventHandler(self.ToggleButtonbySN_Checked)
        self.ToggleButtonbySN.Unchecked += RoutedEventHandler(self.ToggleButtonbySN_Unchecked)
        self.ToggleButtonbyTestName = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byTestName')
        self.ToggleButtonbyTestName.Checked += RoutedEventHandler(self.ToggleButtonbyTestName_Checked)
        self.ToggleButtonbyTestName.Unchecked += RoutedEventHandler(self.ToggleButtonbyTestName_Unchecked)
        self.ToggleButtonbyVariationName = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byVariationName')
        self.ToggleButtonbyVariationName.Checked += RoutedEventHandler(self.ToggleButtonbyVariationName_Checked)
        self.ToggleButtonbyVariationName.Unchecked += RoutedEventHandler(self.ToggleButtonbyVariationName_Unchecked)
        self.ToggleButtonbyResponseName = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byResponseName')
        self.ToggleButtonbyResponseName.Checked += RoutedEventHandler(self.ToggleButtonbyResponseName_Checked)
        self.ToggleButtonbyResponseName.Unchecked += RoutedEventHandler(self.ToggleButtonbyResponseName_Unchecked)
        self.ToggleButtonbyDatetime = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byDateTime')
        self.ToggleButtonbyDatetime.Checked += RoutedEventHandler(self.ToggleButtonbyDatetime_Checked)
        self.ToggleButtonbyDatetime.Unchecked += RoutedEventHandler(self.ToggleButtonbyDatetime_Unchecked)
        self.ToggleButtonbyRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'ToggleButton_byRegExp')
        self.ToggleButtonbyRegExp.Checked += RoutedEventHandler(self.ToggleButtonbyRegExp_Checked)
        self.ToggleButtonbyRegExp.Unchecked += RoutedEventHandler(self.ToggleButtonbyRegExp_Unchecked)
        self.TextBoxSettingName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_SettingName')
        self.TextBoxExcludeFolders = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_ExcludeFolders')
        self.TextBoxExcludeFolders.TextChanged += RoutedEventHandler(self.TextBoxExcludeFolders_TextChanged)
        self.TextBoxExcludeFiles = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_ExcludeFiles')
        self.TextBoxExcludeFiles.TextChanged += RoutedEventHandler(self.TextBoxExcludeFiles_TextChanged)
        self.TextBoxIncludeFiles = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_IncludeFiles')
        self.TextBoxIncludeFiles.TextChanged += RoutedEventHandler(self.TextBoxIncludeFiles_TextChanged)
        self.TextBoxResultFilePath = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_ResultFilePath')
        self.TextBoxResultFilePath.TextChanged += RoutedEventHandler(self.TextBoxbyResultFilePath_TextChanged)
        self.TextBoxResultFileName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_ResultFileName')
        self.TextBoxResultFileName.TextChanged += RoutedEventHandler(self.TextBoxbyResultFileName_TextChanged)
        self.TextBoxResultFileName.Text = 'result_' + datetime.datetime.now().strftime('%Y%m%d%H%M%S')
        self.TextBoxbyTSR = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byTSR')
        self.TextBoxbyTSR.TextChanged += RoutedEventHandler(self.TextBoxbyTSR_TextChanged)
        self.TextBoxbyTestName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byTestName')
        self.TextBoxbyTestName.TextChanged += RoutedEventHandler(self.TextBoxbyTestName_TextChanged)
        self.TextBoxbyVariationName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byVariationName')
        self.TextBoxbyVariationName.TextChanged += RoutedEventHandler(self.TextBoxbyVariationName_TextChanged)
        self.TextBoxbyResponseName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byResponseName')
        self.TextBoxbyResponseName.TextChanged += RoutedEventHandler(self.TextBoxbyResponseName_TextChanged)
        self.TextBoxbySN = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_bySN')
        self.TextBoxbySN.TextChanged += RoutedEventHandler(self.TextBoxbySN_TextChanged)
        self.DatePickerDatetimeBegin = LogicalTreeHelper.FindLogicalNode(self.window, 'DatePicker_DatetimeBegin')
        self.DatePickerDatetimeBegin.SelectedDateChanged += RoutedEventHandler(self.DatePickerDatetimeBegin_SelectedDateChanged)
        self.DatePickerDatetimeEnd = LogicalTreeHelper.FindLogicalNode(self.window, 'DatePicker_DatetimeEnd')
        self.DatePickerDatetimeEnd.SelectedDateChanged += RoutedEventHandler(self.DatePickerDatetimeEnd_SelectedDateChanged)
        self.TextBoxRegExpTitle = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_RegExpTitle')
        self.TextBoxbyRegExpName = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byRegExpName')
        self.TextBoxbyRegExpContent = LogicalTreeHelper.FindLogicalNode(self.window, 'TextBox_byRegExpContent')
        self.ListViewRegExp = LogicalTreeHelper.FindLogicalNode(self.window, 'ListView_RegExp')
        self.ListViewRegExp.Items.CollectionChanged += NotifyCollectionChangedEventHandler(self.ListViewRegExp_CollectionChanged)
        self.ListViewRegExp.KeyDown += RoutedEventHandler(self.ListViewRegExp_OnKeyDownHandler)
        self.ListViewRegExp.MouseDoubleClick += RoutedEventHandler(self.ListViewRegExp_MouseDoubleClick)
        self.ListViewRegExpHistory = LogicalTreeHelper.FindLogicalNode(self.window, 'ListView_RegExpHistory')
        self.ListViewRegExpHistory.KeyDown += RoutedEventHandler(self.ListViewRegExpHistory_OnKeyDownHandler)
        self.ListViewRegExpHistory.MouseDoubleClick += RoutedEventHandler(self.ListViewRegExpHistory_MouseDoubleClick)
        self.ExpanderRegExpHistory = LogicalTreeHelper.FindLogicalNode(self.window, 'Expander_RegExpHistory')
        self.ExpanderRegExpHistory.Expanded += RoutedEventHandler(self.ExpanderRegExpHistory_Expanded)
        self.ExpanderRegExpHistory.Collapsed += RoutedEventHandler(self.ExpanderRegExpHistory_Collapsed)
        self.LogParserWindow_Option = LogParserWindow_Option()
        isOptionDBExist = os.path.exists(self.parseLogOptionsFile + '.dat')
    # WARNING: Decompyle incomplete

    
    def Window_SizeChanged(self, sender, e):
        thickness1 = Thickness()

    
    def WindowClosing(self, sender, e):
        print('closed')

    
    def CheckBoxlog_Checked(self, sender, e):
        if '.log' not in self.logTool1.fileType:
            self.logTool1.fileType.add('.log')
        print(self.logTool1.fileType)

    
    def CheckBoxlog_Unchecked(self, sender, e):
        if '.log' in self.logTool1.fileType:
            self.logTool1.fileType.remove('.log')
        print(self.logTool1.fileType)

    
    def CheckBoxtxt_Checked(self, sender, e):
        if '.txt' not in self.logTool1.fileType:
            self.logTool1.fileType.add('.txt')
        print(self.logTool1.fileType)

    
    def CheckBoxtxt_Unchecked(self, sender, e):
        if '.txt' in self.logTool1.fileType:
            self.logTool1.fileType.remove('.txt')
        print(self.logTool1.fileType)

    
    def CheckBoxjson_Checked(self, sender, e):
        if '.json' not in self.logTool1.fileType:
            self.logTool1.fileType.add('.json')
        print(self.logTool1.fileType)

    
    def CheckBoxjson_Unchecked(self, sender, e):
        if '.json' in self.logTool1.fileType:
            self.logTool1.fileType.remove('.json')
        print(self.logTool1.fileType)

    
    def RadioButtontcs_Checked(self, sender, e):
        self.logTool1.marker_tcs = True
        print(self.logTool1.marker_tcs)

    
    def RadioButtontcs_Unchecked(self, sender, e):
        self.logTool1.marker_tcs = False
        print(self.logTool1.marker_tcs)

    
    def RadioButtonmtp_Checked(self, sender, e):
        self.logTool1.marker_mtp = True
        print(self.logTool1.marker_mtp)

    
    def RadioButtonmtp_Unchecked(self, sender, e):
        self.logTool1.marker_mtp = False
        print(self.logTool1.marker_mtp)

    
    def RadioButtonothers_Checked(self, sender, e):
        self.logTool1.marker_others = True
        print(self.logTool1.marker_others)

    
    def RadioButtonothers_Unchecked(self, sender, e):
        self.logTool1.marker_others = False
        print(self.logTool1.marker_others)

    
    def ToggleButtonbyTSR_Checked(self, sender, e):
        self.logTool1.marker_by_TRI = True
        self.ToggleButtonbyTSR.Content = 'ON'
        print(self.logTool1.TRIList)

    
    def ToggleButtonbyTSR_Unchecked(self, sender, e):
        self.logTool1.marker_by_TRI = False
        self.ToggleButtonbyTSR.Content = 'OFF'
        print(self.logTool1.TRIList)

    
    def ToggleButtonbyVariationName_Checked(self, sender, e):
        self.logTool1.marker_by_VariationName = True
        self.ToggleButtonbyVariationName.Content = 'ON'
        print(self.logTool1.VariationNameList)

    
    def ToggleButtonbyVariationName_Unchecked(self, sender, e):
        self.logTool1.marker_by_VariationName = False
        self.ToggleButtonbyVariationName.Content = 'OFF'
        print(self.logTool1.VariationNameList)

    
    def ToggleButtonbyTestName_Checked(self, sender, e):
        self.logTool1.marker_by_TestName = True
        self.ToggleButtonbyTestName.Content = 'ON'
        print(self.logTool1.TestNameList)

    
    def ToggleButtonbyTestName_Unchecked(self, sender, e):
        self.logTool1.marker_by_TestName = False
        self.ToggleButtonbyTestName.Content = 'OFF'
        print(self.logTool1.TestNameList)

    
    def ToggleButtonbyResponseName_Checked(self, sender, e):
        self.logTool1.marker_by_ResponseName = True
        self.ToggleButtonbyResponseName.Content = 'ON'
        print(self.logTool1.ResponseNameList)

    
    def ToggleButtonbyResponseName_Unchecked(self, sender, e):
        self.logTool1.marker_by_ResponseName = False
        self.ToggleButtonbyResponseName.Content = 'OFF'
        print(self.logTool1.ResponseNameList)

    
    def ToggleButtonbySN_Checked(self, sender, e):
        self.logTool1.marker_by_SN = True
        self.ToggleButtonbySN.Content = 'ON'
        print(self.logTool1.SNList)

    
    def ToggleButtonbySN_Unchecked(self, sender, e):
        self.logTool1.marker_by_SN = False
        self.ToggleButtonbySN.Content = 'OFF'
        print(self.logTool1.SNList)

    
    def ToggleButtonbyDatetime_Checked(self, sender, e):
        self.logTool1.marker_by_Datetime = True
        self.ToggleButtonbyDatetime.Content = 'ON'
        print(self.logTool1.marker_by_Datetime)

    
    def ToggleButtonbyDatetime_Unchecked(self, sender, e):
        self.logTool1.marker_by_Datetime = False
        self.ToggleButtonbyDatetime.Content = 'OFF'
        print(self.logTool1.marker_by_Datetime)

    
    def ToggleButtonbyRegExp_Checked(self, sender, e):
        self.logTool1.marker_by_regexp = True
        self.ToggleButtonbyRegExp.Content = 'ON'
        print(self.logTool1.marker_by_regexp)

    
    def ToggleButtonbyRegExp_Unchecked(self, sender, e):
        self.logTool1.marker_by_regexp = False
        self.ToggleButtonbyRegExp.Content = 'OFF'
        print(self.logTool1.marker_by_regexp)

    
    def ToggleButtonExcludeFolders_Checked(self, sender, e):
        self.logTool1.marker_excludeFolders = True
        self.ToggleButtonExcludeFolders.Content = 'ON'
        print(self.logTool1.marker_excludeFolders)

    
    def ToggleButtonExcludeFolders_Unchecked(self, sender, e):
        self.logTool1.marker_excludeFolders = False
        self.ToggleButtonExcludeFolders.Content = 'OFF'
        print(self.logTool1.marker_excludeFolders)

    
    def ToggleButtonExcludeFiles_Checked(self, sender, e):
        if self.ToggleButtonIncludeFiles.IsChecked:
            self.ToggleButtonIncludeFiles.IsChecked = False
            self.logTool1.marker_includeFiles = False
        self.logTool1.marker_excludeFiles = True
        self.ToggleButtonExcludeFiles.Content = 'ON'
        print(self.logTool1.marker_excludeFiles)

    
    def ToggleButtonExcludeFiles_Unchecked(self, sender, e):
        self.logTool1.marker_excludeFiles = False
        self.ToggleButtonExcludeFiles.Content = 'OFF'
        print(self.logTool1.marker_excludeFiles)

    
    def ToggleButtonIncludeFiles_Checked(self, sender, e):
        if self.ToggleButtonExcludeFiles.IsChecked:
            self.ToggleButtonExcludeFiles.IsChecked = False
            self.logTool1.marker_excludeFiles = False
        self.logTool1.marker_includeFiles = True
        self.ToggleButtonIncludeFiles.Content = 'ON'
        print(self.logTool1.marker_includeFiles)

    
    def ToggleButtonIncludeFiles_Unchecked(self, sender, e):
        self.logTool1.marker_includeFiles = False
        self.ToggleButtonIncludeFiles.Content = 'OFF'
        print(self.logTool1.marker_includeFiles)

    
    def ListBoxLogPath_DragEnter(self, sender, e):
        e.Effect = System.Windows.Forms.DragDropEffects.Copy

    
    def ListBoxLogPath_Drop(self, sender, e):
        if e.Data:
            pathes = e.Data.GetData(DataFormats.FileDrop)
            if pathes:
                for path in pathes:
                    if Directory.Exists(path) and path not in self.ListBoxLogPath.Items:
                        self.logPath.append(path)
                        self.ListBoxLogPath.Items.Add(path)
        print(self.logPath)

    
    def TextBoxbyResultFilePath_TextChanged(self, sender, e):
        text1 = self.TextBoxResultFilePath.Text
        self.logTool1.resultfolder = text1.strip()

    
    def TextBoxbyResultFileName_TextChanged(self, sender, e):
        text1 = self.TextBoxResultFileName.Text
        self.logTool1.resultName = text1.strip()

    
    def TextBoxExcludeFolders_TextChanged(self, sender, e):
        text1 = self.TextBoxExcludeFolders.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.ExcludeFolders = list(filter(None, list1))

    
    def TextBoxExcludeFiles_TextChanged(self, sender, e):
        text1 = self.TextBoxExcludeFiles.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.ExcludeFiles = list(filter(None, list1))

    
    def TextBoxIncludeFiles_TextChanged(self, sender, e):
        text1 = self.TextBoxIncludeFiles.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.IncludeFiles = list(filter(None, list1))

    
    def TextBoxbyTSR_TextChanged(self, sender, e):
        text1 = self.TextBoxbyTSR.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.TRIList = list(filter(None, list1))

    
    def TextBoxbyTestName_TextChanged(self, sender, e):
        text1 = self.TextBoxbyTestName.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.TestNameList = list(filter(None, list1))

    
    def TextBoxbyVariationName_TextChanged(self, sender, e):
        text1 = self.TextBoxbyVariationName.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.VariationNameList = list(filter(None, list1))

    
    def TextBoxbyResponseName_TextChanged(self, sender, e):
        text1 = self.TextBoxbyResponseName.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.ResponseNameList = list(filter(None, list1))

    
    def TextBoxbySN_TextChanged(self, sender, e):
        text1 = self.TextBoxbySN.Text
        list1 = (lambda : [ x.strip() for x in .0 ])(re.split(';|,|\r\n', text1))
        self.logTool1.SNList = list(filter(None, list1))

    
    def __del__(self):
        print('close window')

    
    def ButtonSaveSettingClick(self, sender, e):
        self.ComboBoxSavedSettings.Items.Add(self.TextBoxSettingName.Text)
        self.logTool1.sourcefolder_list = self.logPath
        with shelve.open(self.SavedSettingsFile) as savedSettingsFileDB:
            savedSettingsFileDB[self.TextBoxSettingName.Text] = copy.deepcopy(self.logTool1)
            print('saved filetype:', savedSettingsFileDB[self.TextBoxSettingName.Text].fileType)
            # None(None, None, None)
    # WARNING: Decompyle incomplete

    
    def ButtonImportSettingClick(self, sender, e):
        pass
    # WARNING: Decompyle incomplete

    
    def ButtonRemoveSettingClick(self, sender, e):
        pass
    # WARNING: Decompyle incomplete

    
    def ButtonClearSettingClick(self, sender, e):
        self.ComboBoxSavedSettings.Items.Clear()
    # WARNING: Decompyle incomplete

    
    def ButtonAddResultFilePathClick(self, sender, e):
        GetResultFolder = System.Windows.Forms.FolderBrowserDialog()
        if GetResultFolder.ShowDialog() == True:
            selectedPath = GetResultFolder.SelectedPath
            self.logTool1.resultfolder = selectedPath
            self.TextBoxResultFilePath.Text = selectedPath
            print(self.logTool1.resultfolder)
            return None
        # None('nothing selected')

    
    def ButtonAddLogPathClick(self, sender, e):
        GetLogFolder = System.Windows.Forms.FolderBrowserDialog()
        if GetLogFolder.ShowDialog() == True:
            selectedPath = GetLogFolder.SelectedPath
            if selectedPath not in self.ListBoxLogPath.Items:
                self.logPath.append(selectedPath)
                self.ListBoxLogPath.Items.Add(selectedPath)
            print(self.logPath)
            return None
        # None('nothing selected')

    
    def ButtonRemoveLogPathClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListBoxLogPath.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListBoxLogPath.SelectedItems)
        selectedItemsIndex.sort(True, **('reverse',))
        print(selectedItemsIndex)
        for selectedItemIndex in selectedItemsIndex:
            self.logPath.remove(self.ListBoxLogPath.Items[selectedItemIndex])
            self.ListBoxLogPath.Items.RemoveAt(selectedItemIndex)
        print(self.logPath)

    
    def ButtonCopyLogPathClick(self, sender, e):
        print('copy log path')
        selectedItemsIndex = (lambda x = None: [ self.ListBoxLogPath.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListBoxLogPath.SelectedItems)
        selectedItemsIndex.sort(False, **('reverse',))
        print(selectedItemsIndex)
        print(self.logPath)
        if len(selectedItemsIndex) > 0:
            self.TextBoxResultFilePath.Text = self.ListBoxLogPath.Items[selectedItemsIndex[0]].strip()
            self.logTool1.resultfolder = self.ListBoxLogPath.Items[selectedItemsIndex[0]].strip()
            return None

    
    def ButtonAddRegExpClick(self, sender, e):
        regexpTitle = self.TextBoxRegExpTitle.Text.strip()
        regexpNameList = self.TextBoxbyRegExpName.Text.strip(';').split(';')
        regexpContentList = self.TextBoxbyRegExpContent.Text.strip(';').split(';')
    # WARNING: Decompyle incomplete

    
    def ButtonRemoveRegExpClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExp.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExp.SelectedItems)
        if len(selectedItemsIndex) >= 1:
            selectedItemsIndex.sort(True, **('reverse',))
            print('delete regexp items: ', selectedItemsIndex)
            for selectedItemIndex in selectedItemsIndex:
                del self.logTool1.regexpItem_List[selectedItemIndex]
                self.ListViewRegExp.Items.RemoveAt(selectedItemIndex)
            for regexpItem2 in self.logTool1.regexpItem_List:
                print('name:', regexpItem2.regexpNameList, ' content:', regexpItem2.regexpContentList)
            return None
        # None('Nothing selected')

    
    def ButtonExportRegExpClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExp.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExp.SelectedItems)
    # WARNING: Decompyle incomplete

    
    def ButtonImportRegExpClick(self, sender, e):
        openFileDialog = System.Windows.Forms.OpenFileDialog()
        openFileDialog.Filter = '.dat files (*.dat)|*.dat'
        openFileDialog.InitialDirectory = os.getcwd() + '\\regexp'
        openFileDialog.RestoreDirectory = True
        pdfdigRT = openFileDialog.ShowDialog()
    # WARNING: Decompyle incomplete

    
    def ButtonMoveUpRegExpClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExp.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExp.SelectedItems)
        print('move up')
        if len(selectedItemsIndex) >= 1:
            selectedItemsIndex.sort(False, **('reverse',))
            if selectedItemsIndex[0] > 0:
                for selectedItemIndex in selectedItemsIndex:
                    self.ListViewRegExp.Items.Insert(selectedItemIndex - 1, self.ListViewRegExp.Items[selectedItemIndex])
                    self.ListViewRegExp.Items.RemoveAt(selectedItemIndex + 1)
                    temp = self.logTool1.regexpItem_List.pop(selectedItemIndex)
                    self.logTool1.regexpItem_List.insert(selectedItemIndex - 1, temp)
                for x in selectedItemsIndex:
                    self.ListViewRegExp.SelectedItems.Add(self.ListViewRegExp.Items[x - 1])
                return None
            return None

    
    def ButtonMoveDownRegExpClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExp.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExp.SelectedItems)
        print('move down')
        if len(selectedItemsIndex) >= 1:
            selectedItemsIndex.sort(True, **('reverse',))
            if selectedItemsIndex[0] < self.ListViewRegExp.Items.Count - 1:
                for selectedItemIndex in selectedItemsIndex:
                    self.ListViewRegExp.Items.Insert(selectedItemIndex + 2, self.ListViewRegExp.Items[selectedItemIndex])
                    self.ListViewRegExp.Items.RemoveAt(selectedItemIndex)
                    temp = self.logTool1.regexpItem_List.pop(selectedItemIndex)
                    self.logTool1.regexpItem_List.insert(selectedItemIndex + 1, temp)
                for x in selectedItemsIndex:
                    self.ListViewRegExp.SelectedItems.Add(self.ListViewRegExp.Items[x + 1])
                return None
            return None

    
    def ListViewRegExp_CollectionChanged(self, sender, e):
        if e.NewItems:
            for newitem in e.NewItems:
                print('updated listview regexp: ', newitem.Rows[0]['regexpTitle'], newitem.Rows[0]['regexpNameList'], newitem.Rows[0]['regexpContentList'])
        return None

    
    def ListViewRegExp_OnKeyDownHandler(self, sender, e):
        if e.Key == Key.Delete:
            self.ButtonRemoveRegExpClick(sender, e)
            return None

    
    def ListViewRegExp_MouseDoubleClick(self, sender, e):
        selectedItemIndex = self.ListViewRegExp.Items.IndexOf(self.ListViewRegExp.SelectedItem)
        print('ListViewRegExp double clicked;', selectedItemIndex)
        self.TextBoxRegExpTitle.Text = self.logTool1.regexpItem_List[selectedItemIndex].regexpTitle
        self.TextBoxbyRegExpName.Text = ';'.join(self.logTool1.regexpItem_List[selectedItemIndex].regexpNameList)
        self.TextBoxbyRegExpContent.Text = ';'.join((lambda y: [ str(x) for x in y ])(self.logTool1.regexpItem_List[selectedItemIndex].regexpContentList))

    
    def ListViewRegExpHistory_OnKeyDownHandler(self, sender, e):
        if e.Key == Key.Delete:
            self.ButtonRemoveHistoryRegExpClick(sender, e)
            return None

    
    def ListViewRegExpHistory_MouseDoubleClick(self, sender, e):
        self.ButtonCopyHistoryRegClick(sender, e)

    
    def ButtonCopyHistoryRegClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExpHistory.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExpHistory.SelectedItems)
        with shelve.open(self.regexpHistoryFile) as regexpHistoryDB:
            len1 = len(regexpHistoryDB)
            for index in selectedItemsIndex:
                regexpItem1 = regexpHistoryDB[str(len1 - 1 - index)]
                regexpItemTable = WPFData.DataTable('regexp item table')
                regexpItemTable.Columns.Add('regexpTitle')
                regexpItemTable.Columns.Add('regexpNameList')
                regexpItemTable.Columns.Add('regexpContentList')
                regexpItemTable.Rows.Add(str(regexpItem1.regexpTitle), str(regexpItem1.regexpNameList), str(regexpItem1.regexpContentList))
                if regexpItem1 not in self.logTool1.regexpItem_List:
                    self.ListViewRegExp.Items.Add(regexpItemTable)
                    self.logTool1.regexpItem_List.append(regexpItem1)
            # None(None, None, None)
    # WARNING: Decompyle incomplete

    
    def ButtonRemoveHistoryRegExpClick(self, sender, e):
        selectedItemsIndex = (lambda x = None: [ self.ListViewRegExpHistory.Items.IndexOf(selectedItem) for selectedItem in x ])(self.ListViewRegExpHistory.SelectedItems)
        selectedItemsIndex.sort(True, **('reverse',))
        print('delete history regexp items: ', selectedItemsIndex)
    # WARNING: Decompyle incomplete

    
    def ExpanderRegExpHistory_Expanded(self, sender, e):
        self.window.Height += 180

    
    def ExpanderRegExpHistory_Collapsed(self, sender, e):
        self.window.Height -= 180

    
    def DatePickerDatetimeBegin_SelectedDateChanged(self, sender, e):
        self.logTool1.DatetimeFilterBegin = parse(self.DatePickerDatetimeBegin.SelectedDate.ToString())
        print(self.DatePickerDatetimeBegin.SelectedDate)

    
    def DatePickerDatetimeEnd_SelectedDateChanged(self, sender, e):
        self.logTool1.DatetimeFilterEnd = parse(self.DatePickerDatetimeEnd.SelectedDate.ToString())
        print(self.DatePickerDatetimeEnd.SelectedDate)

    
    def MenuItemSaveClick(self, sender, e):
        saveFileDialog = System.Windows.Forms.SaveFileDialog()
        saveFileDialog.Filter = 'dat files (*.dat)|*.dat|All files (*.*)|*.*'
        saveFileDialog.RestoreDirectory = True
        pdfdigRT = saveFileDialog.ShowDialog()
    # WARNING: Decompyle incomplete

    
    def MenuItemImportClick(self, sender, e):
        openFileDialog = System.Windows.Forms.OpenFileDialog()
        openFileDialog.Filter = '.dat files (*.dat)|*.dat'
        openFileDialog.InitialDirectory = os.getcwd() + '\\regexp'
        openFileDialog.RestoreDirectory = True
        pdfdigRT = openFileDialog.ShowDialog()
    # WARNING: Decompyle incomplete

    
    def MenuItemOptionsClick(self, sender, e):
        self.LogParserWindow_Option.ShowDialog()
        self.logTool1.marker_IncludeStandardTestLog = self.LogParserWindow_Option.LogParser_Option.IncludeStandardTestLog
        self.logTool1.marker_IncludeRFCalibrationLog = self.LogParserWindow_Option.LogParser_Option.IncludeRFCalibrationLog
        self.logTool1.marker_IncludeUnknownLog = self.LogParserWindow_Option.LogParser_Option.IncludeUnknownLog

    
    def MenuItemAboutClick(self, sender, e):
        MessageBox.Show('\n        a tool to parse log files\n\n        Contact: yaochen@microsoft.com\n        ')

    
    def ButtonParseLogClick(self, sender, e):
        self.logTool1.sourcefolder_list = self.logPath
        self.logTool1.resultfolder = self.logTool1.resultfolder.strip('\\')
        self.logTool1.resultName = self.logTool1.resultName.strip('\\')
        isExist = os.path.exists(self.logTool1.resultfolder)
        if not isExist:
            os.mkdir(self.logTool1.resultfolder)
            print(self.logTool1.resultfolder, ' doesnt exist. Created one.')
        print('result file: ', self.logTool1.resultfolder + '\\' + self.logTool1.resultName + '_data.csv')
        self.logTool1.marker_gotResult = False
        self.logTool1.parseLogMain()


# WARNING: Decompyle incomplete
`