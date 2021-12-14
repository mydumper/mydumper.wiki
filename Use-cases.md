# From <schema_A> to <schema_B>

Based on the question https://github.com/maxbube/mydumper/issues/443 --source-db usage


# From production server to a non-prod server

You might need to refresh some schemas on non-prod servers. You can load data, using nc like this:
On prod server:
```
mydumper --stream -B <schema_A> | nc <non_prod_server_ip> <port>
mydumper --stream -B <schema_B> | nc <non_prod_server_ip> <port>
mydumper --stream -B <schema_C> | nc <non_prod_server_ip> <port>
mydumper --stream -B <schema_D> | nc <non_prod_server_ip> <port>
```
On non-prod server:
```
nc -l <non_prod_server_ip> <port> | myloader --stream -o
```


