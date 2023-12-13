Using this connector you can get logs (for log anomaly) and metrics (for metric anomaly) from Splunk.

## Requirements
* Splunk dashboard URL (i.e. http://10.32.45.12:8000/en-us/mydashboard). This URL points to the port 8000 TCP by default, which is the web service for Splunk.
* Splunk service URL (i.e. https://10.32.45.12:8089). This is the Splunk API URL, and use:
* > HTTPS protocol
* > Self-signed certificate in pem format. You can use this link to convert between certificate formats using OpenSSH: https://cheapsslsecurity.com/p/convert-a-certificate-to-pem-crt-to-pem-cer-to-pem-der-to-pem
* > The default port for deployment Splunk server is 8089 TCP. You can get this port from the Splunk administration console -> Settings -> Server settings -> General settings -> Management port.

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/929c5857-c8a8-4aa5-bdc5-338e2d8a9b8d" width="50%">
</p>

You can test the Splunk management port putting the URL in the browser and seeing something like this.

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/7b11c923-5679-4b31-8b2c-6a4b23497b0a" width="30%">
</p>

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

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/bf024f7a-74d0-461d-b51d-3bdda37d1bc8" width="40%">
</p>

6.  Enable collection of log data and set the mode. If this is the first time enabling log data collection, then choose between **Live data for initial AI training** (recommended) or **Historical data for initial AI training**.
* > Use the default mapping.

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/3d655783-fa77-4670-97f7-2be8f81c6604" width="30%">
</p>

* > Type an optional filter. You can use this link as guide https://docs.splunk.com/Documentation/Splunk/8.1.0/SearchTutorial/Usethesearchlanguage
* > Base paralelism: 1 for PoC, 2 or more for production
* > Sampling rate: 120 secs (recommended)
* > JSON procesing option: None

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/16583e59-ea30-46ed-b792-0af3be751383" width="30%">
</p>

6.  Enable collection of metric data.
* > Select the index that you want to collect.
* > Select the metrics that you want to collect.

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/f1ce4dcc-182a-488f-aeec-3a750a2bee86" width="30%">
</p>

* > Select the host and the aggregation interval

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/b3498dea-3c1c-4cb6-87de-9ea92fd760b7" width="30%">
</p>

* > Select **Only collect live data when the connection is established**
* > Finally, click on **Save** button

After few minutes, you can see comething like this:

<p align="center">
<img src="https://github.com/lballesterosm/waiops_notes/assets/61248571/b8e22b3a-12ae-4f73-b265-3ce9b744e6bc" width="50%">
</p>

To check the progress, connection and if the data is flowing from Splunk to WAIOps, you can search a pod with the name **splunk-conn-"something"**, i.e. splunk-conn-77c43b38-4e1b-4f59-a5db-9fbfb2519ce3-0
Check the logs and you can see the configurations and if the data is flowing.

![image](https://github.com/lballesterosm/waiops_notes/assets/61248571/b3b86781-6af5-4da9-a696-be5c30d7c669)
![image](https://github.com/lballesterosm/waiops_notes/assets/61248571/090f55ef-e9db-4fba-a7b7-56d85c1e8580)

