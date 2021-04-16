* Python Paket fuer spezielle Verison installieren:
python -m pip install PAKETNAME

* Kleines Python Script

```python
import sys
import os
import re
#list_of_files = os.listdir('/home/vowa/code/jna/')

for file_path in list_of_files:
    print("FILENAME",file_path)
    current_file = open(file_path,'r') # read-only
    new_file = ""
    for line in current_file:
        line = velthuis2unicode(line)
        line = line.strip()
        line = line.replace("\n","")
        line = re.sub("^[0-9]+","",line)
        line = line.replace("|","|\n")
        new_file += line
    with open(file + "_iast","w") as output:
        output.write(new_file)
```
* tranliteration script 16.04.2021
```python
# import sys
import os
import re
from indic_transliteration import sanscript
from indic_transliteration.sanscript import SchemeMap, SCHEMES, transliterate

def velthuis2iast(velthuis_string):
    itrans_string = transliterate(velthuis_string, sanscript.VELTHUIS, sanscript.IAST)
    return itrans_string

def ammend_name(old_name, ammendment):
    name, ext = old_name.rsplit(".", 1) # right-split, 1=once
    return name + "_" + ammendment + "." + ext        

directory = '/home/wo/yd/projects/0000_isvaravada/proj/data/'
output_dir = directory + "output"

for filename in os.listdir(directory):
    if filename.endswith(".txt"):
        file_path = os.path.join(directory, filename)
        new_name = ammend_name(filename, "iast") 
        new_path = os.path.join(output_dir, new_name)
        if not os.path.exists(output_dir):
            os.makedirs(output_dir)
        with open(file_path, 'r') as current_file:
            lines = current_file.readlines()
            new_file = ""
            for line in lines:
                line = velthuis2iast(line)
                # line = line.strip()
                # line = re.sub(r'', .........
                new_file += line
            with open(new_path, "w") as output: 
 #            with open(rename_iast(file_path), "w") as output: 
                output.write(new_file)
```
