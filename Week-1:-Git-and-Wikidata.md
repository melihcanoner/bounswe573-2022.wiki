# Week 1 -  Git and Wikidata

| Date        | Topic              | Duration (h)  |
| :---        |    :----:          |      ---:     |
| 10.10.2022  | Studying Git       |      1.0      |
| 10.10.2022  | Wikidata Examining |      1.0      |

### Git as a Version Management System

Git is a version control tool which provides to compare code versions and work with other developers. 

It is software system that help a development team to track all the changes and older versions of code.

Git provides backup and increases efficiency and agility of a team. 

Main benefits of Git are listed below.

- The file's complete history of changes. 

- Working at the same time. 

- Merging and branching 

- Traceability.

Git can be used via typing some commands on Terminal. To use Git a project which needed version control should be had.

It can be used both for new or existing projects. For a new project a new folder should be created. To reach an existing project terminal can be used to navigate to project folder.

In order to use Git, a repository must be created. A repository which is .git file in the project folder enables to track that changes in the project. 

A remote repository provides collaborating with other developers while local repository is the repository in the computer. 

A repository includes multiple commits. Commits have parent commits which come before them.

Branch is pointer to a commit by first navigating to the.git folder, then to the refs folder, then to the heads folder, and ultimately to the master file. 


### API Test on Wikidata

A simple test is applied on Wikidata's API. The code and output can be shown below.

```

import json
from os import link
from re import search
import requests

link = "https://www.wikidata.org/w/api.php" 

query = "Antalya"

params = {
    "action" : "wbsearchentities",
    "language" : "en",
    "format" : "json",
    "search" : query
}

data = requests.get(link,params=params)

for i in range(len(data.json()["search"])): 
     
    print("description "+str(i+1)+ ": ")
    print(data.json()["search"][i]["description"])
    print("label "+str(i+1)+ ": ")
    print(data.json()["search"][i]["label"])
```

Output:

>description 1: 
popular touristic city in Turkey at Mediterranean Coast
label 1: 
Antalya
description 2: 
province on the Mediterranean coast of south-west Turkey
label 2: 
Antalya Province
description 3: 
electoral district for the Grand National Assembly of Turkey
label 3: 
Antalya
description 4: 
protected area in Turkey (05.02.0023)
label 4: 
ANTALYA
description 5: 
hymn tune
label 5: 
ANTALYA
description 6: 
Turkish football club
label 6: 
Antalyaspor
description 7: 
international airport in Antalya, Turkey
label 7: 
Antalya Airport