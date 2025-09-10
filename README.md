This setup uses `POETRY_HTTP_BASIC_` and poetry to install requirements inside of tox.

It shouldn't be necessary, but `passenv` in the tox.ini forcefully passes them into the virtualenv.

This works locally and tox succeeds with installing all the requirements.

Homever poetry is unable to find the dependency and install it -> CI fails
