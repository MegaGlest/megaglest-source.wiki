cloning:

**git clone https://github.com/MegaGlest/megaglest-source.git .; git submodule init; git submodule update**

_
_
_

update source:

**git rebase**

_
_
_

update submodule:


**git submodule update**  // or  **git submodule update --recursive** // need to try what is the difference

_
_
_

for start, basic steps for simpliest commit:

**git status**

^ check status

|

**git add -u**

^ adding every removed/moved/renamed file

|

**git add .**

^ adding every modified file and also every new one

|

**git clean -ndX**

^ check what was ignored, (probably some junk or nothing)    

|

**git commit -m 'message'**

^ locally commit

|

**push origin master**

^ push to github