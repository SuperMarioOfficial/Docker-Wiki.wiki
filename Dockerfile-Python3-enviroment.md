```
FROM ubuntu:18.04
RUN sudo apt-get install python3 
RUN sudo apt-get install python-pip3
RUN pip install git+git://github.com/tenable/pytenable.git#egg=pytenable
RUN pip install -U Flask
RUN pip install requests
RUN pip install urllib3

WORKDIR /scripts
VOLUME /scripts





```