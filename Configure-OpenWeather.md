Open Weather Map is a great free solution for pulling publicly available weather information. These steps will show how to use their API to pull results into Logstash. I'll be configuring this directly on the host running Logstash, in this case version 6.4.2 and running on FreeBSD.

# Create Open Weather Map account

To use Open Weather Map's API you must first register for an account, after that you'll be able to generate an API key which will be used in the HTTP requests as the APPID. Information can be pulled in a lot of different ways, but using the City ID is a simple way. Search for and find your location on the site, then in the URL you will see the City ID after the '/city/'.

# Configure

Install Python

`pkg install python`

Place the outside.py script in the root folder (/root)

Replace the APPID and CITYID placeholders with the actual values.