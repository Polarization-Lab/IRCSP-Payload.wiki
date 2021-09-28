# Adding Telemetry Data

```python
create_telem_table = """
CREATE TABLE telemetry (
  meas_id INT PRIMARY KEY,
  hous_temp FLOAT NOT NULL,
  cam1_temp FLOAT NOT NULL,
  cam2_temp FLOAT NOT NULL,
  pressure FLOAT NOT NULL,
  altitude FLOAT ,
  epoch_time FLOAT NOT NULL,
  time DATETIME,
  humidity FLOAT NOT NULL,
  accceleration FLOAT NOT NULL
  );
 """
```

and then create the table 
```python
execute_query(connection, create_telem_table) # Execute our defined query
```


Function to convert dataframe to query
```python
def make_telem_str(dataframe,index):
    string = '(' + str(index) + ', '
    string += str(telem_data["t_ircsp"][index])+ ', '
    string += str(telem_data["cam1_t"][index])+ ', '
    string += str(telem_data["cam2_t"][index])+ ', '
    string += str(telem_data["pressure"][index])+ ', '
    string += 'NULL,  '
    string += str(telem_data["time"][index])+ ', '
    string += 'NULL,  '
    string += str(telem_data["humidity"][index])+ ', '
    string += str(telem_data["acceleration"][index])+ '),'
    return(string)
 ```

Make Full Query
```python
def create_telem_query(dataframe):
    string = "INSERT INTO telemetry VALUES";
    for index in range(len(dataframe)):
        string += make_telem_str(dataframe,index)
    string = string[:-1] + ';'
    return(string)
```
Finally execute query
```python
query = create_telem_query(telem_data)
execute_query(connection, query)
```