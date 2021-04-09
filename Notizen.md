* Python Paket fuer spezielle Verison installieren:
python -m pip install PAKETNAME

* Kleines Python Script
`import sys`
`import os`
`import re`
`#list_of_files = os.listdir('/home/vowa/code/jna/')`

`for file_path in list_of_files:`
    `print("FILENAME",file_path)`
    `current_file = open(file_path,'r') # read-only`
    `new_file = ""`
    `for line in current_file:`
        `line = velthuis2unicode(line)`
        `line = line.strip()`
        `line = line.replace("\n","")`
        `line = re.sub("^[0-9]+","",line)`
        `line = line.replace("|","|\n")`
        `new_file += line`
    `with open(file + "_iast","w") as output:`
        `output.write(new_file)`
`