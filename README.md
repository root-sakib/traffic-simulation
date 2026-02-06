DAY 1:
- Netedit দিয়ে grid network বানানো
- edges, lanes verify করা

DAY 2:
- routes.rou.xml তৈরি
- vehicle GUI দিয়ে add করা
- issue: vehicle visible but wrong route
- solution: edge ID mismatch fix

DAY 3:
- Traffic light add করা (static)
- Python + TraCI connect
- Error faced:
  - Connection closed by SUMO
  - tuple index out of range (no TLS)
- Solution:
  - netedit এ TLS manually add
  - check traci.trafficlight.getIDList()
