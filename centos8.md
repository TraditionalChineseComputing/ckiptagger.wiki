* Quick note

```
git clone git@github.com:ChineseComputing/ckiptagger.git
cd ckiptagger/
python3  setup.py  install
sudo yum install -y python3-pip.noarch
sudo pip3 install --upgrade pip

 sudo dnf install -y python36-devel.x86_64
[me@centos8t01 ckiptagger]$ pip3 install --user --upgrade pip
Requirement already up-to-date: pip in /usr/local/lib/python3.6/site-packages (19.2.3)
[me@centos8t01 ckiptagger]$
sudo /usr/local/bin/pip  uninstall setuptools
 sudo /usr/local/bin/pip install --ignore-installed setuptools==41.0.0
sudo /usr/local/bin/pip install gdow
sudo yum install -y  python3-numpy 
# install tensorflow
sudo /usr/local/bin/pip install tensorflow tensorflow-gpu
python36 demo.py
```
* virtualenv
```
 sudo yum install -y python36-virtualenv.noarch
```
* Examples
```
[me@os03 ckiptagger]$ python36  demo.py
Illegal instruction
[me@os03 ckiptagger]$

```
* References
   * https://www.tensorflow.org/install/pip
   * https://linuxize.com/post/how-to-install-tensorflow-on-centos-7/