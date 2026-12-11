## Fault 1: `parse_line()` invalid literal for `int()`
Symptom: `ValueError` raised: `invalid literal for int() with base 10: 12.5`
Cause: attempt to cast float `parts[3]` as int
Fix: cast `parts[3]` as float: `float(parts[3])`
Prevent: ensure data is cast to the correct type

## Fault 2: `uptime_percent()` division by zero
Symptom: `ZeroDivisionError` raised
Cause: guarding if statement does not match for zero
Fix: include zero in the if statement: `if total <= 0: ...`
Prevent: use correct conditional operators to match correct values

## Fault 3: Incorrect value returned from `status_code()`
Symptom: test `AssertionError`s (`assert 500 == 503`)
Cause: incorrect value `500` returned
Fix: return `503`
Prevent: ensure the correct value is returned

## Fault 4: missing `server.py` script in `Dockerfile`
Symptom: can't open file `/app/server.py`
Cause: `server.py` never copied to docker image
Fix: add `COPY` instruction for `server.py`
Prevent: make sure all required resources make it on the docker image

## Fault 5: incorrect hosts value in `ansible/site.yml`
Symptom: could not match supplied host pattern `webservers`
Cause: hosts value incorrect
Fix: set hosts value to `web`
Prevent: ensure the hosts value is correct so it can be matched to the inventory

## Fault 6: incorrect docker tag in `.github/workflows/ci.yml`
Symptom: no such image `bytown-linkwatch:latest`
Cause: incorrect tag `latest`
Fix: use tag `seed-$SEED`
Prevent: ensure the correct image name and tag is used

## Fault 7: incorrect context in `compose.yaml`
Symptom: no such directory `./app`
Cause: build context set to `./app`
Fix: set build context to `.`
Prevent: ensure the correct working directory is used

## Fault 8: testing occurs after build in `jenkinsfile`
Symptom: conflict between Github Actions and Jenkins for testing/building order
Cause: Jenkins testing occurs after building
Fix: swap order, test first then build
Prevent: ensure testing is done before packaging
