#GRAPHITE
##Important Notes

Graphite is a highly scalable real-time graphing system. It runs on port 8085.
Goto /opt/graphite/.  
Use the following command to start the Graphite Server:
'PYTHONPATH=/opt/graphite/storage/whisper ./bin/run-graphite-devel-server.py --port=8085 --libs=/opt/graphite/webapp /opt/graphite 1>/opt/graphite/storage/log/webapp/process.log 2>&1 &'

You can now access the graphite dashboard using :  
https://ec2-52-36-31-37.us-west-2.compute.amazonaws.com:8085

Pass the response time to writeToGraphite() in com.asu.seatr.utils.Utilities to log it on the graph. 

In the Graphite Console, there is an option to create a dashboard to closely monitor a specific metric.
Just create a new dashboard, and then add the following code :  
[  
  {  
    "target": [  
      "aliasByNode(carbon.agents.*.ResponseTime,2)"  
    ],  
    "title": "Carbon Caches - Metrics Received"  
  }  
]  

This generates a graph for all data with metric ending with .ResponseTime