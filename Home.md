220 서버에서 학습 시키기 위해 수행한 과정 정리.

requirement.txt 로 설치 안되는 모듈이 있음.

skimage
```
ERROR: Command errored out with exit status 1:
     command: /home/wildfire/anaconda3/envs/yolov4/bin/python3.8 -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-ee1n94e_/skimage/setup.py'"'"'; __file__='"'"'/tmp/pip-install-ee1n94e_/skimage/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' egg_info --egg-base /tmp/pip-pip-egg-info-05vjnos1
         cwd: /tmp/pip-install-ee1n94e_/skimage/
    Complete output (3 lines):
    
    *** Please install the `scikit-image` package (instead of `skimage`) ***
    
    ----------------------------------------
ERROR: Command errored out with exit status 1: python setup.py egg_info Check the logs for full command output.
```

pycocotools
