# HTTP
## I: Basic HTTP GET/ Response messages: 

    Empty your browser’s cache. 
    Open the Wireshark tool and start capturing the packets. 
    Open the browser and type: http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html 
    Stop capturing the packets and type http in the Wireshark filter text box. Close your browser but do not close the Wireshark tool.

### Answer the following questions:

>1. (4 pts) What HTTP version is your browser and the gaia.cs.umass.edu server running?
> **???**

>2. (4 pts) What language your browser can accept from the server?
> **???**

>3. (4 pts) What is the status code the server has returned to your browser? What does that status code mean?
> **???**

>4. (4 pts) What is the size of the content in terms of bytes?
> **???**

Give the screenshot of the captured packets in Wireshark similar to the one below.

![Screenshot of the captured packets]("")

 
## II. HTTP conditional GET/ Response messages: 

    Empty your browser’s cache once again. 
    Start capturing the packets using Wireshark tool. 
    Open the browser and type http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html 
    Refresh your browser by clicking the “Refresh” button after a few seconds. 
    Stop capturing the packets and type http in the Wireshark filter text box. 
### Answer the following questions:
>1. (4 pts) Check the first HTTP GET request from the browser to the server. Is there any IF-MODIFIED-SINCE line in the HTTP GET?
> **???**

>2. (4 pts) Now check the second HTTP GET request from the browser to the server. Can you see the IF-MODIFIED-SINCE line in the HTTP GET request now? If yes, then what information follows it?
> **???**

>3. (4 pts) What is the HTTP status code returned from the server? What does that status code mean?
> **???**

Close your browser.
Give the screenshot of the captured packets in Wireshark.

![Screenshot of the captured packets]("")

 
## III. Retrieving HTML document with embedded objects: 

    Open your browser and empty your browser’s cache once again. 
    Start capturing the packets using Wireshark tool. 
    Type the following URL in your browser: http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file4.html 
    Stop capturing the packets and type http in the Wireshark filter text box. 
### Answer the following questions:
        
>1. (4 pts) How many GET request messages have been sent from the browser?
> **???**

>2. (4 pts) To which Internet addresses are these GET requests sent?
> **???**

>3. (4 pts) Are the two images downloaded serially or from the two websites in parallel. How could you say so?
> **???**
    
Give  the  screenshot  of  the  captured  packets  in  Wireshark,  but  do  not  close  the Wireshark because those captured packets will be used for next section.

![Screenshot of the captured packets]("")