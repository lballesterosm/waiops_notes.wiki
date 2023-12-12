Using this connector you can get logs (for log anomaly) and metrics (for metric anomaly) from Splunk.

## Requirements
* Splunk dashboard URL (i.e. http://10.32.45.12:8000/en-us/mydashboard). This URL points to the port 8000 TCP by default, which is the web service for Splunk.
* Splunk service URL (i.e. https://10.32.45.12:8089). This is the Splunk API URL, and use:
* > HTTPS protocol
* > Self-signed certificate
* > The default port for deployment Splunk server is 8089 TCP. You can get this port from the Splunk administration console -> Settings -> Server settings -> General settings -> Management port.

![image](https://github.com/lballesterosm/waiops_notes/assets/61248571/929c5857-c8a8-4aa5-bdc5-338e2d8a9b8d)

You can test the Splunk management port putting the URL in the browser and seeing something like this.

![image](https://github.com/lballesterosm/waiops_notes/assets/61248571/7b11c923-5679-4b31-8b2c-6a4b23497b0a)

Using this session you can download the self-signed certificate and transform it to PEM format, due to this will be used in the configuration.
* Communication from WAIOps worker nodes ip address to the Splunk ip address through 8000 and 8089 TCP port (by default).
* Splunk user and password, or token id.
* Self-signed certificate from the Splunk service URL.

## Steps
1. Go to the Watson AIOps administration console.
2. In the Watson AIOps administration console go to **Data and Tools connection**, and click on the **Add connection** blue button.
3. In the search box type Splunk, and click on the box.
4. Clic on the **Connect** blue button
5. Complete the form with the required data:
* > Name for the conector, i.e: SplunkProd
* > Splunk service URL, i.e: https://10.32.45.12:8089
* > Splunk User ID/password with permissiones to collect data.
* > Splunk dashboard URL, i.e. http://10.32.45.12:8000/en-GB/app/search/mydashboard
* > Self-signed certificate from the Splunk service, in text format, i.e
![image](https://github.com/lballesterosm/waiops_notes/assets/61248571/ba7febde-c361-4a52-867b-cda7b36d8c82)

Click en the Test Connection button. Continue only if the test is successful.



