<br>
<b>Case Study: Addressing and Analyzing the problems faced by websites affecting their web performance.</b><br><br>
<br><br>
<b>Experimental demonstration:-</b><br><br>
<b>Experiment 1:</b><br>
Technology used:- Cygwin integrated with npm (requires internet)
<br><br>
![](http://geekresearchlab.net/experiments/Picture5.jpg)
<br><br>![](http://geekresearchlab.net/experiments/Picture6.jpg)
<br><br>
<b>Experiment 2: </b><br>
Technology used:- Google Cloud - BigQuery (requires internet)
<br><br>
A test query for websites:-<br>

    SELECT respSize, respCookieLen, respHeadersSize, respHttpVersion, resp_vary, _cdn_provider, resp_cache_control, resp_content_encoding, _gzip_save, resp_transfer_encoding, resp_age, resp_connection, resp_accept_ranges, resp_server, urlShort 
    FROM [httparchive:runs.latest_requests] 
    LIMIT 10
<br><br>
Experiment:<br>
    
    SELECT requestid, urlShort, reqHttpVersion, reqHeadersSize, respSize, mimeType, respCookieLen, resp_cache_control, _gzip_save, resp_server
    FROM [httparchive:runs.2014_11_15_requests_mobile] 
    LIMIT 10
<br><br>![](http://geekresearchlab.net/experiments/Picture7.jpg)