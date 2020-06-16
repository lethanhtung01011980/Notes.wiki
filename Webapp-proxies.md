## Goals
* To bypass JavaScript validation 

## Tools
* Firefox addon: HttpRequester, Live HTTP headers, Tamper data (Tamper Data with FF is not useful).
* Burp: Free version is already installed in Kali Linux at **/usr/bin/burpsuite**

## For Burp CE
* To key in scope
![image](https://user-images.githubusercontent.com/55306768/70845870-5c3a5880-1e86-11ea-90cf-12a8df8f010b.png)

* To turn on intercept
![image](https://user-images.githubusercontent.com/55306768/70845884-8a1f9d00-1e86-11ea-8c22-4e5759703bd8.png)

* To change broswer to match Blurp 's proxy at port 8080
![image](https://user-images.githubusercontent.com/55306768/70845909-bd622c00-1e86-11ea-8dcb-2e5d0ec75395.png)

## Intercept HTTPS request
Export Burp Cert
* Turn on Burp and Intercept
* Change proxy of Browser to HTTP Proxy and "Use this proxy server for all protocols"
![image](https://user-images.githubusercontent.com/55306768/84763549-94b61d00-aff6-11ea-9e9f-5799d55e035a.png)
* Go to http://burp/cert and download cacert.cer
* Go to Certificate manager
![image](https://user-images.githubusercontent.com/55306768/84763984-3ccbe600-aff7-11ea-9583-374835d11983.png)
* Import certificate into browser
![image](https://user-images.githubusercontent.com/55306768/84764070-5bca7800-aff7-11ea-8174-a3b4042df862.png)

