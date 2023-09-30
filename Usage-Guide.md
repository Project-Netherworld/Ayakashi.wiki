# Overview 
There is not much to go over the backend, as the user all you are concerned with is setting it up, whether it be locally or on a virtual machine. **If you are hosting non locally, be sure that you have port forwarded a specific port to ping. Otherwise, this project will not work.**

# Running the Program
1. **To run the program, you will need to run the following command:**
`python backend_server.py`. Some installations of Python 3 utilize `python3` as a prefix to run python commands instead, so if this is the case, run the command as such instead:
`python3 backend_server.py”`
**By default, this will make the backend server run on port 8000.**
2.  Optionally, you can set the port to a custom value simply by passing a number to the run command shown above. For example, you can run the following command to set the backend server to run on port 8080: 
`python backend_server.py 8080.`
3. **You will be aware that the server works if you see the following (or similar) text outputted in your CLI or console:**
![An image showing the Uvicorn/Backend server setup. The most important message here is: "Uvicorn running on http://0.0.0.0:8000 where 8000 can be whatever port number you set it to.](https://raw.githubusercontent.com/Project-Netherworld/.github/main/images/image29.png)