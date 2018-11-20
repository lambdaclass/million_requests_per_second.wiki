## 20-11-2018  
* Getting the following error when testing with Tsung 

```
=ERROR REPORT==== 20-Nov-2018::18:44:44 ===
Ranch listener mrps had connection process started with mrps_protocol:start_link/4 at <0.3113.0> exit with reason: {{badmatch,{error,timeout}},[{mrps_protocol,handle_cast,2,[{file,"/root/million_requests_per_second/src/mrps_protocol.erl"},{line,29}]},{gen_server,try_dispatch,4,[{file,"gen_server.erl"},{line,616}]},{gen_server,handle_msg,6,[{file,"gen_server.erl"},{line,686}]},{proc_lib,init_p_do_apply,3,[{file,"proc_lib.erl"},{line,247}]}]}
```

Decided to change [line 29](https://github.com/lambdaclass/million_requests_per_second/blob/c516d0bbaba4986b25785b0b5978ed678506315b/src/mrps_protocol.erl#L29) in `mrps_protocol.erl` to:  
```
Transport.send(Socket, Message)
```

Some messages will not be sent due to timeout errors

* Error starting Tsung in Debian fixed in [this issue](https://github.com/processone/tsung/issues/276)

