See the [Python Packaging Guide](https://packaging.python.org/distributing/#packaging-your-project).

First, make a source package. (Ensure that the version number under `flask_frozen/__init__.py` is the one you want.

    python setup.py sdist

FrozenFlask has no binary components and works on 2 or 3, so it can be packaged as a universal wheel.

    python setup.py bdist_wheel --universal

You should verify that this package works by installing it in a fresh virtualenv and trying it out.

Create a fresh virtualenv.

    virtualenv ~/venvs/scratch
    source ~/venvs/scratch/bin/activate
    pip install ~/src/Frozen-Flask/dist/Frozen_Flask-*.whl

Try it out.

    python -c 'import flask_frozen
    print(flask_frozen.VERSION)'

Once you see it works, use twine to securely upload to PyPI.

    twine upload dist/*

Verify that it appears on the [Frozen-Flask PyPI package page](https://pypi.python.org/pypi/Frozen-Flask).

Now, the docs.

[Build the docs for hosting on PythonHosted](https://pythonhosted.org/an_example_pypi_project/buildanduploadsphinx.html)

    cd docs
    sphinx-build -b html -E . build/html

Check that the docs looks right.

    cd build/html
    python -m http.server

Verify at http://localhost:8000/.

PyPI expects a zip file with an index.html at the root.

    zip -r ~/Desktop/Frozen-Flask-docs.zip *

[Edit the package](https://pypi.python.org/pypi?%3Aaction=pkg_edit&name=Frozen-Flask) and upload the documentation. It will spin a while. Don't rush it.

Make a [new release on GitHub](https://github.com/Frozen-Flask/Frozen-Flask/releases).

Increment the version for the development of the next one.