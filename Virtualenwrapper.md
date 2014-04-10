### Setup with Zsh

Create virtualenv with same name as directory for git checkout

    cd <onepercentclub-site>
    mkvirtualenv onepercentclub-site

Edit the bluebottle links in these two files to point to your local git checkout of bluebottle 

    ~/.virtualenvs/onepercentclub-site/lib/python2.7/site-packages/easy-install.pth
    ~/.virtualenvs/onepercentclub-site/lib/python2.7/site-packages/bluebottle.egg-link

Set DJANGO_SETTINGS_MODULE when activating the env => cd'ing into it will trigger this 

    echo "export DJANGO_SETTINGS_MODULE=onepercentclub.settings.local" >> ~/.virtualenvs/onepercentclub-site/bin/postactivate
    

Unset DJANGO_SETTINGS_MODULE when deactivating the env

    echo "unset DJANGO_SETTINGS_MODULE" >> ~/.virtualenvs/onepercentclub-site/bin/postdeactivate

Add 'virtualenvwrapper' plugin to zsh/oh-my-zsh so that the env is automatically loaded when entering the project directory.