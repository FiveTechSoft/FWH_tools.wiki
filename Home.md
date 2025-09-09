```mermaid
flowchart TB

%% Clusters
subgraph subGraph4["Array Data Source"]
  direction TB
  TArrayData["TArrayData"]
  ArrayMethods["SetData()<br>Sort()<br>Filter()<br>Append()"]
end

subgraph subGraph3["ADO Data Source"]
  direction TB
  TRecSet["TRecSet"]
  ADOMethods["Open()<br>Find()<br>Filter()<br>Sort()"]
end

subgraph subGraph2["MySQL Data Source"]
  direction TB
  FWMariaConnection["FWMariaConnection"]
  FRecSet["FRecSet"]
  MySQLMethods["Execute()<br>RowSet()<br>CreateTable()"]
end

subgraph subGraph1["DBF Data Source"]
  direction TB
  TDatabase["TDatabase"]
  DBFMethods["Use()<br>SetFilter()<br>SetOrder()<br>Lock()/UnLock()"]
end

subgraph subGraph0["Common Interface Methods"]
  direction TB
  Common["RecCount()<br>RecNo()<br>FieldGet()<br>FieldPut()<br>GoTo()<br>Skip()<br>Bof()/Eof()"]
end

%% Edges reflecting the SVG connections
TArrayData --> ArrayMethods
TArrayData --> Common
TRecSet --> ADOMethods
TRecSet --> Common
FRecSet --> Common
FWMariaConnection --> FRecSet
FWMariaConnection --> MySQLMethods
FWMariaConnection --> Common
TDatabase --> DBFMethods
TDatabase --> Common
```
