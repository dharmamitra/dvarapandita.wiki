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
# https://pypi.org/project/indic-transliteration/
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
                output.write(new_file)
```


```python

   # input_lines = list of lines to be processed by sentencepiece.
    encoded_lines = sp.encode(input_lines, out_type=str) 

    ctime = time.time()
    
    translate_output = translator.translate_batch(encoded_lines,max_batch_size=548)


    result_lines = {}
    for line,segment_key in zip(translate_output,segment_keys):
        line = sp.decode(line[0]['tokens'])
        if "$" in segment_key:
            segment_key_real_name = segment_key.split('$')[0]
            if segment_key_real_name in result_lines:
                result_lines[segment_key.split('$')[0]] += line
            else:
                result_lines[segment_key.split('$')[0]] = line
        else:
            result_lines[segment_key] = line 

    result = ""
    for segment_key in org_text_dict.keys():
        if segment_key in result_lines:
            result += segment_key + '\t' + org_text_dict[segment_key] + "\t" + result_lines[segment_key] + "\n"

    with open(filename.replace(".txt",".tsv"),'w') as outfile:
        outfile.write(result)
```

```python
import ctranslate2
import sentencepiece as spm
import time

# the Sentence Processor is defined
sp = spm.SentencePieceProcessor(model_file='s

translator = ctranslate2.Translator("model/",intra_threads=4, device='cuda') 
# use device='cuda' to run on GPU. 
# Once the translator is initialized, we can call it again and again
# -> handy for binding into a REST api or flask app
```

# Code to discuss

```python
import os
import re
from xliterator import internal_to_unicode_transliteration,unicode_to_internal_transliteration
```


```python
def prepare_stripped(string):
    string = string.lower()
    string = re.sub(r"// ?([^ ]+_[^ ]+) ?//","",string)
    string = re.sub(r"\|\| ?([^ ]+_[^ ]+) ?\|\|","",string)
    string = re.sub(r'[^\s]+[0-9][^\s]+',"",string)
    string = string.replace('ñ ','ṃ ')
    string = re.sub(r"[^a-zA-ZāĀīĪūŪṛṚṝḷḶḹṅṄñÑṭṬḍḌṇṆśŚṣṢṃḥēōḻṟṉḵṯ \n]","",string)
    string = string.strip()
    return string
```

The following funtion seems to produce 
- list of segment keys (including also junk lines)
- a dictionary: segment key : original line
- list of lines that are:
    - prepared = bad characters are deleted
    - transliterated 
    - devided into sub-lines under around 120 characters (the first chunks are longer)

The good lines can be zipped with their keys
The keys are necessary to find their originals, because come keys lead to junk lines


```python
def process_filename(filename):
    input_file = open(filename,"r")
    short_filename = '_'.join(filename.split('_')[0:2]) 
    org_text_dict = {}
    segment_keys = []
    input_lines = []
    prefix = ""
    count = 0 
    print(count)
    for unprocessed_line in input_file:
        unprocessed_line = unprocessed_line.strip()
        segment_key = short_filename + ":" + str(count)
        count += 1
        print("line" + str(count))
        org_text_dict[segment_key] = unprocessed_line      # an entry to the dict is made
        line = prepare_stripped(prefix + unprocessed_line) # DOUBLE striping!!!
        line = unicode_to_internal_transliteration(line)
        if not re.search(r"[a-z]",line):                   # if the line does NOT cotain any LOWCASE text...
            prefix += unprocessed_line + " "               # ...send the UNPROCESSED lin to the next loop after adding a space
        else:
            if len(line) <= 120:                           # add short setences and their keys to the 2 lists
                segment_keys.append(segment_key)
                input_lines.append(line)
            else:                                          # devide long sentences into shorter ones 
                current_line = ""
                count = 0                                  # SAME variable name? OK?
                print("subline" + str(count))
                for token in line.split(' '):              # split the sentences into words
                    current_line += token + " "
                    if len(current_line) > 120:            # build them back into sentences upto 120 char
                        input_lines.append(current_line)                     # add sentences to the line list  
                        segment_keys.append(segment_key + "$" + str(count))  # with key extended by $
                        count += 1
                        print("subline" + str(count))
                        current_line = ""
                input_lines.append(current_line)           # same for the rest of the long line
                segment_keys.append(segment_key + "$" + str(count))
    return org_text_dict, segment_keys, input_lines
```


Maybe it is better to use a pandas DataFrame for this?
https://stackoverflow.com/questions/22084338/pandas-dataframe-performance

