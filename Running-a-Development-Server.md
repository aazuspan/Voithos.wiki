In order to make changes to your local Voithos installation and test that they work, you'll need to run a development server. 

### Launch the Django server
- cd into the Voithos/voithos_django where manage.py is located
- Run `python manage.py runserver`
  - This will start a Django server to run Voithos
- Use `ctrl + c` to close the server when you are done

### Access the Django server
- The default address for a Django server is `127.0.0.1:8000`
  - You can change the address when the server is launched by adding an IP address and port after runserver (e.g. `python manage.py runserver 192.168.0.1:8080`
- Navigate to that address in a browser and you should see a working Voithos development server