<div class="vt" id="wikimaincol">

# <a name="Introduction"></a>Introduction[](#Introduction)

Normally, a webapp can define its own debugging environment. That's what I do for SRW. In the SRW/WEB-INF/classes directory is a log4.properties file that defines the logging characteristics for the service. Unfortunately, when I create a DSpace Context object to communicate with the DSpace framework, it re-initializes the log4j environment using the DSpace log4j.properties file and turns off all my traces.

# <a name="Details"></a>Details[](#Details)

Add the following lines to your dspace/config/log4j.properties file:

<pre class="prettyprint"><span class="pln">log4j</span><span class="pun">.</span><span class="pln">appender</span><span class="pun">.</span><span class="pln">SRW</span><span class="pun">=</span><span class="pln">org</span><span class="pun">.</span><span class="pln">apache</span><span class="pun">.</span><span class="pln">log4j</span><span class="pun">.</span><span class="typ">ConsoleAppender</span><span class="pln">  
log4j</span><span class="pun">.</span><span class="pln">appender</span><span class="pun">.</span><span class="pln">SRW</span><span class="pun">.</span><span class="pln">layout</span><span class="pun">=</span><span class="pln">org</span><span class="pun">.</span><span class="pln">apache</span><span class="pun">.</span><span class="pln">log4j</span><span class="pun">.</span><span class="typ">PatternLayout</span><span class="pln">  
log4j</span><span class="pun">.</span><span class="pln">appender</span><span class="pun">.</span><span class="pln">SRW</span><span class="pun">.</span><span class="pln">layout</span><span class="pun">.</span><span class="typ">ConversionPattern</span><span class="pun">=%-</span><span class="lit">4r</span> <span class="pln"></span> <span class="pun">*[%</span><span class="pln">t</span><span class="pun">]*</span> <span class="pln"></span> <span class="pun">%-</span><span class="lit">5p</span> <span class="pln"></span> <span class="pun">%</span><span class="pln">c</span> <span class="pun">%</span><span class="pln">x</span> <span class="pun">-</span> <span class="pln"></span> <span class="pun">%</span><span class="pln">m</span><span class="pun">%</span><span class="pln">n  
</span><span class="com">#log4j.logger.ORG.oclc.os.SRW=DEBUG, SRW</span><span class="pln">  
log4j</span><span class="pun">.</span><span class="pln">logger</span><span class="pun">.</span><span class="pln">ORG</span><span class="pun">.</span><span class="pln">oclc</span><span class="pun">.</span><span class="pln">os</span><span class="pun">.</span><span class="pln">SRW</span><span class="pun">.</span><span class="typ">SRWServlet</span><span class="pun">=</span><span class="pln">INFO</span><span class="pun">,</span> <span class="pln">SRW  
log4j</span><span class="pun">.</span><span class="pln">logger</span><span class="pun">.</span><span class="pln">ORG</span><span class="pun">.</span><span class="pln">oclc</span><span class="pun">.</span><span class="pln">os</span><span class="pun">.</span><span class="pln">SRW</span><span class="pun">.</span><span class="typ">SRWDatabase</span><span class="pun">=</span><span class="pln">INFO</span><span class="pun">,</span> <span class="pln">SRW</span></pre>

The SRW log4j.properties file normally directs its traces to the Tomcat console log. DSpace sends its traces to its own files and does not use the console log. So, I've defined a connection to the console log and routed the SRW traces to it. That results in all the SRW traces being sent to the console log.

</div>