```
FROM ubuntu:18.04
RUN sudo apt-get install python3 
RUN sudo apt-get install python-pip3
RUN pip install git+git://github.com/tenable/pytenable.git#egg=pytenable
RUN pip install -U Flask


WORKDIR /scripts
VOLUME /scripts





```