Please see ``travis_tests.sh`` for an example of how to setup and run the tests.

Results are sensitive to the CPU and system libraries that may be installed in your Linux distribution.

All tests pass on a Ubuntu 26.04 machine with an Intel I9 processor.

```
sudo apt install -y cmake make
#curl -LsSf https://astral.sh | sh
wget -qO- https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
```

Trial run from a Python 3.15 environment:
```
uv venv venv --python 3.15 --clear
source ./venv/bin/activate
uv pip install --target devsim_linux_2.13.0_abi3 devsim-2.13.0-cp39-abi3-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl
uv pip install numpy mkl mpmath scipy
chmod u+x devsim_linux_2.13.0_abi3/devsim_data/testing/rundifftest.py
bash travis_tests.sh 2.13.0_abi3
uv pip freeze > requirements.txt
```

Trial run from a Python 3.15t environment:
```
uv venv venvt --python 3.15t --clear
source ./venvt/bin/activate
uv pip install --target devsim_linux_2.13.0_abi3t devsim-2.13.0-cp315-abi3t-manylinux_2_27_x86_64.manylinux_2_28_x86_64.whl
uv pip install numpy mkl mpmath scipy
chmod u+x devsim_linux_2.13.0_abi3t/devsim_data/testing/rundifftest.py
bash travis_tests.sh 2.13.0_abi3t
```

Note that numerical results are heavily dependent on the Intel MKL version so check the version saved in `requirements.txt` or `goldenresults/testing/info.out`.
