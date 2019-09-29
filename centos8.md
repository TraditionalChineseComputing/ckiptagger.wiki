* Machine specification

```
[me@centos8t01 ~]$ free -m
              total        used        free      shared  buff/cache   available
Mem:           7790         582        4813           2        2395        6950
Swap:          2047          10        2037
[me@centos8t01 ~]$

```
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

* sudo /usr/local/bin/pip install tensorflow tensorflow-gpu
```
Installing collected packages: google-pasta, protobuf, tensorflow-estimator, grpcio, absl-py, astor, wrapt, numpy, h5py, keras-applications, termcolor, keras-preprocessing, wheel, markdown, werkzeug, tensorboard, gast, tensorflow, tensorflow-gpu
  Running setup.py install for absl-py ... done
  Running setup.py install for wrapt ... done
  Found existing installation: numpy 1.14.3
    Uninstalling numpy-1.14.3:
      Successfully uninstalled numpy-1.14.3
  WARNING: The scripts f2py, f2py3 and f2py3.6 are installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  Running setup.py install for termcolor ... done
  WARNING: The script wheel is installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  WARNING: The script markdown_py is installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  WARNING: The script tensorboard is installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  Running setup.py install for gast ... done
  WARNING: The scripts freeze_graph, saved_model_cli, tensorboard, tf_upgrade_v2, tflite_convert, toco and toco_from_protos are installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  WARNING: The scripts freeze_graph, saved_model_cli, tensorboard, tf_upgrade_v2, tflite_convert, toco and toco_from_protos are installed in '/usr/local/bin' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed absl-py-0.8.0 astor-0.8.0 gast-0.3.2 google-pasta-0.1.7 grpcio-1.24.0 h5py-2.10.0 keras-applications-1.0.8 keras-preprocessing-1.1.0 markdown-3.1.1 numpy-1.17.2 protobuf-3.9.2 tensorboard-1.14.0 tensorflow-1.14.0 tensorflow-estimator-1.14.0 tensorflow-gpu-1.14.0 termcolor-1.1.0 werkzeug-0.16.0 wheel-0.33.6 wrapt-1.11.2
[me@centos8t01 ckiptagger]$

```
* virtualenv
```
 sudo yum install -y python3-virtualenv.noarch
```
* Examples
```
[me@os03 ckiptagger]$ python3  demo.py
Illegal instruction
[me@os03 ckiptagger]$

```
* Test
```
[me@centos8t01 ckiptagger]$  TF_XLA_FLAGS=--tf_xla_cpu_global_jit python3 demo.py
<snipped>
'… 你確定嗎… 不要再騙了……'
…(ETCCATEGORY)　 (WHITESPACE)　你(Nh)　確定(VK)　嗎(T)　…(ETCCATEGORY)　 (WHITESPACE)　不要(D)　再(D)　騙(VC)　了(Di)　…(ETCCATEGORY)　…(ETCCATEGORY)　

'最多容納59,000個人,或5.9萬人,再多就不行了.這是環評的結論.'
最多(VH)　容納(VJ)　59,000(Neu)　個(Nf)　人(Na)　,(COMMACATEGORY)　或(Caa)　5.9萬(Neu)　人(Na)　,(COMMACATEGORY)　再(D)　多(D)　就(D)　不行(VH)　了(T)　.(PERIODCATEGORY)　這(Nep)　是(SHI)　環評(Na)　的(DE)　結論(Na)　.(PERIODCATEGORY)　
(4, 10, 'CARDINAL', '59,000')
(14, 18, 'CARDINAL', '5.9萬')

'科長說:1,坪數對人數為1:3。2,可以再增加。'
科長(Na)　說(VE)　:1,(Neu)　坪數(Na)　對(P)　人數(Na)　為(VG)　1:3(Neu)　。(PERIODCATEGORY)　2(Neu)　,(COMMACATEGORY)　可以(D)　再(D)　增加(VHC)　。(PERIODCATEGORY)　
(4, 6, 'CARDINAL', '1,')
(12, 13, 'CARDINAL', '1')
(14, 15, 'CARDINAL', '3')
(16, 17, 'CARDINAL', '2')
[me@centos8t01 ckiptagger]$

```
* References
   * https://www.tensorflow.org/install/pip
   * https://linuxize.com/post/how-to-install-tensorflow-on-centos-7/
* Errors

```
2019-09-29 07:07:09.587134: I tensorflow/compiler/xla/service/service.cc:175]   StreamExecutor device (0): <undefined>, <undefined>
2019-09-29 07:07:09.758287: W tensorflow/core/framework/allocator.cc:107] Allocation of 12000000 exceeds 10% of system memory.
2019-09-29 07:07:09.762370: W tensorflow/core/framework/allocator.cc:107] Allocation of 12000000 exceeds 10% of system memory.
2019-09-29 07:07:09.766949: W tensorflow/core/framework/allocator.cc:107] Allocation of 12000000 exceeds 10% of system memory.
2019-09-29 07:07:09.770144: W tensorflow/core/framework/allocator.cc:107] Allocation of 12000000 exceeds 10% of system memory.
2019-09-29 07:07:09.775825: W tensorflow/core/framework/allocator.cc:107] Allocation of 12000000 exceeds 10% of system memory.
2019-09-29 07:07:10.048862: W tensorflow/compiler/jit/mark_for_compilation_pass.cc:1412] (One-time warning): Not using XLA:CPU for cluster beca                            use envvar TF_XLA_FLAGS=--tf_xla_cpu_global_jit was not set.  If you want XLA:CPU, either set that envvar, or use experimental_jit_scope to ena                            ble XLA:CPU.  To confirm that XLA is active, pass --vmodule=xla_compilation_cache=1 (as a proper command-line flag, not via TF_XLA_FLAGS) or se                            t the envvar XLA_FLAGS=--xla_hlo_profile.
Killed
[me@centos8t01 ckiptagger]$


```