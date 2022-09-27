```
[Unit]
Description=Julia News

[Service]
User=some_user
ExecStart=/home/harm/julialang_news/julialang_news /home/harm/julialang_news/julialang_news.so
Restart=on-failure
RestartSec=1h

[Install]
WantedBy=multi-user.target
```