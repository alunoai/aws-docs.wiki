# Working with Python Virtual Environments.

Create Virtual Environment:
	1. `python3 -m venv v-env`
	1. `source v-env/bin/activate`
	1. Install dependencies: `pip install Pillow`
	1. `deactivate`

Optional: If you wish to deploy it to Lambda:

	1. `cd v-env/lib/python3.7/site-packages`
	1. `zip -r9 ${OLDPWD}/function.zip .`
	1. `cd $OLDPWD`
	1. `zip -g function.zip lambda_function.py`
`aws lambda update-function-code --function-name a205159-cp-dev-cp-docrecs-personalize-interactions --zip-file fileb://function.zip`