Welcome to the livego-1 wiki!
例子1: 动态pull功能, pull进来一个直播，并在服务器对外生成rtmp://127.0.0.1/live/123456的直播服务
pull开始:
curl -v "http://127.0.0.1:8070/control/pull?oper=start&app=live&name=123456&url=rtmp://live.hkstv.hk.lxdns.com/live/hks"
pull结束:
curl -v "http://127.0.0.1:8070/control/pull?oper=stop&app=live&name=123456&url=rtmp://live.hkstv.hk.lxdns.com/live/hks"

能说明下什么例子吗，就返回一个json是子现在有没有直播流可以拉取的意思吗