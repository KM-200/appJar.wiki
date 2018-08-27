so the .py files are run via _click-to-launch_ in dolphin filemanager:

***

    #!/bin/bash

    for FILE in $(find ./appJar/ -maxdepth 5 -type f -name "*.py"); do

      chmod +x $FILE

      echo -e "#!/usr/bin/python3 \n# -*- coding: utf-8 -*- \n$( cat $FILE )" > $FILE

    done

***

now all the example files can be **clicked** and run nicely !