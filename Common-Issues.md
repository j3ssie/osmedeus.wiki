### Flask API error 
```
[-] Fail to set config, Something went from with Flask API !!!
```

#### Solution
Make sure you're installed Flask stuff via python3 by this command
```
pip3 install flask flask_restful flask_jwt flask_cors flask_jwt_extended ansi2html
```

then manually verify that by run the Flask API indepenently.
```
python3 core/app.py
```