To install snowboy python binding:

```
pip download snowboy && tar xvf snowboy*.tar.gz
# git clone --depth 1 https://github.com/Kitt-AI/snowboy.git    # or get snowboy from github
cd snowboy*
sudo apt-get install swig python-dev libatlas-base-dev build-essential make
python setup.py build
python setup.py bdist_wheel
sudo pip install dist/snowboy*.whl
```
