https://www.tensorflow.org/versions/r0.7/get_started/os_setup.html#virtualenv-installation

こちらの"Virtualenv installation"を元にPythonをMacにインストールします。

virtualenvとは、OSに元々入っているPythonの環境を汚さずに、仮想的なPython環境(TensorFlow用に用意する環境)を
を用いる為のもの.

    $ sudo easy_install pip
    $ sudo pip install --upgrade virtualenv
    $ virtualenv --system-site-packages ~/tensorflow
    
    $ source ~/tensorflow/bin/activate
    (tensorflow)$  # プロンプトが変わる (virtualenv環境に入る)
    (tensorflow)$ pip install --upgrade https://storage.googleapis.com/tensorflow/mac/tensorflow-0.7.1-cp27-none-any.whl

    (tensorflow)$ pip3 install --upgrade https://storage.googleapis.com/tensorflow/mac/tensorflow-0.7.1-cp35-none-any.whl

    (tensorflow)$ deactivate  # virtualenv環境を抜ける.


次回以降は、

    $ source ~/tensorflow/bin/activate

で、virtualenv環境に入り、以後説明するスクリプトを実行し、最後に

    (tensorflow)$ deactivate

でvirtualenv環境を抜けます.










