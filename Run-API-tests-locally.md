1. Go to 3drepo.io folder
1. do `git submodule update` if you haven't pull the latest submodule test
1. Make sure you have an empty mongo db instance running at port 27017
1. Make sure you have rabbit mq running locally
1. Make sure you **DON'T** have 3drepo bouncer running and listening to the queue 
1. Go to backend folder
1. run `sudo npm run test-all`