This setup uses `CI_JOB_TOKEN` and poetry to install requirements inside of tox.

In the `commands_pre` poetry first sets the auth configuration.

This works locally and tox succeeds with installing all the requirements.

In the CI log we can see the taken redacted from the output (which implies that it is correctly set):

```bash
commands_pre[0]> poetry config http-basic.odgitlab __token__ [MASKED]
```

Homever poetry is unable to find the dependency and install it -> CI fails
