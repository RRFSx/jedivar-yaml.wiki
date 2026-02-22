```
for i in {0..23};    do arr[$i]="3"; done # 3hr fcst
for i in {0..23..3}; do arr[$i]="18"; done # 18hr fcst every 3hrs
for i in {0..23..12}; do arr[$i]="24"; done # 24hr fcst every 12hrs
for i in 0; do arr[$i]="36"; done # 36hr fcst at 0z
export POST_GROUP_SIZE=6
```
```
for i in {0..23};    do arr[$i]="9"; done # 9 hr fcst
for i in {0..23..3}; do arr[$i]="72"; done # 72hr fcst every 3hrs
for i in {0..23..12}; do arr[$i]="120"; done # 120hr fcst every 12hrs
for i in 0; do arr[$i]="168"; done # 168hr fcst at 0z
export HISTORY_INTERVAL=3
export POST_GROUP_SIZE=10
```
```
for i in {0..23};    do arr[$i]="1"; done # 1hr fcst
for i in {0..23..3}; do arr[$i]="3"; done # 3hr fcst every 3hrs
for i in {0..23..12}; do arr[$i]="9"; done # 9hr fcst every 12hrs
for i in 0; do arr[$i]="12"; done # 12hr fcst at 0z
export POST_GROUP_SIZE=2
```



```
       CYCLE                    TASK                       JOBID               STATE         EXIT STATUS     TRIES      DURATION
================================================================================================================================
202405060000               ioda_bufr                   216230795           SUCCEEDED                   0         1         139.0
202405060000               ungrib_ic                   216230796           SUCCEEDED                   0         1          11.0
202405060000          ungrib_lbc_g01                   216230797           SUCCEEDED                   0         1         138.0
202405060000                      ic                   216230803           SUCCEEDED                   0         1          31.0
202405060000                 lbc_g01                   216230874           SUCCEEDED                   0         1         154.0
202405060000                 prep_ic                   216230805           SUCCEEDED                   0         1           7.0
202405060000                prep_lbc                   216230887           SUCCEEDED                   0         1           6.0
202405060000                 jedivar                   216230875           SUCCEEDED                   0         1          10.0
202405060000                    fcst                   216230900           SUCCEEDED                   0         1         627.0
202405060000           save_for_next                   216230951           SUCCEEDED                   0         1           7.0
202405060000             mpassit_g00                   216231011           SUCCEEDED                   0         1          59.0
202405060000                 upp_g00                   216231014           SUCCEEDED                   0         1          36.0
202405060000             mpassit_g01                   216231017           SUCCEEDED                   0         1          39.0
202405060000                 upp_g01                   216231059           SUCCEEDED                   0         1          27.0
202405060000             mpassit_g02                   216231032           SUCCEEDED                   0         1          40.0
202405060000                 upp_g02                   216231064           SUCCEEDED                   0         1          28.0
202405060000             mpassit_g03                   216231033           SUCCEEDED                   0         1          39.0
202405060000                 upp_g03                   216231065           SUCCEEDED                   0         1          29.0
202405060000             mpassit_g04                   216231034           SUCCEEDED                   0         1          39.0
202405060000                 upp_g04                   216231067           SUCCEEDED                   0         1          28.0
202405060000             mpassit_g05                   216231035           SUCCEEDED                   0         1          39.0
202405060000                 upp_g05                   216231075           SUCCEEDED                   0         1          27.0
202405060000                   clean                   216230798           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060100               ioda_bufr                   216230799           SUCCEEDED                   0         1         109.0
202405060100                 prep_ic                   216231012           SUCCEEDED                   0         1           8.0
202405060100                prep_lbc                   216230888           SUCCEEDED                   0         1           5.0
202405060100                 jedivar                   216231015           SUCCEEDED                   0         1          92.0
202405060100                    fcst                   216231066           SUCCEEDED                   0         1          93.0
202405060100           save_for_next                   216231094           SUCCEEDED                   0         1           6.0
202405060100             mpassit_g00                   216231083           SUCCEEDED                   0         1          44.0
202405060100                 upp_g00                   216231095           SUCCEEDED                   0         1          28.0
202405060100                   clean                   216230800           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060200               ioda_bufr                   216230801           SUCCEEDED                   0         1         102.0
202405060200                 prep_ic                   216231141           SUCCEEDED                   0         1           6.0
202405060200                prep_lbc                   216230889           SUCCEEDED                   0         1           5.0
202405060200                 jedivar                   216231142           SUCCEEDED                   0         1          87.0
202405060200                    fcst                   216231176           SUCCEEDED                   0         1          82.0
202405060200           save_for_next                   216231188           SUCCEEDED                   0         1           7.0
202405060200             mpassit_g00                   216231185           SUCCEEDED                   0         1          40.0
202405060200                 upp_g00                   216231189           SUCCEEDED                   0         1          28.0
202405060200                   clean                   216230802           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060300               ioda_bufr                   216230812           SUCCEEDED                   0         1         102.0
202405060300                 prep_ic                   216231241           SUCCEEDED                   0         1           8.0
202405060300                prep_lbc                   216230890           SUCCEEDED                   0         1           5.0
202405060300                 jedivar                   216231279           SUCCEEDED                   0         1          88.0
202405060300                    fcst                   216231284           SUCCEEDED                   0         1         178.0
202405060300           save_for_next                   216231301           SUCCEEDED                   0         1           8.0
202405060300             mpassit_g00                   216231316           SUCCEEDED                   0         1          56.0
202405060300                 upp_g00                   216231322           SUCCEEDED                   0         1          36.0
202405060300             mpassit_g01                   216231317           SUCCEEDED                   0         1          23.0
202405060300                 upp_g01                   216231321           SUCCEEDED                   0         1          19.0
202405060300                   clean                   216230813           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060400               ioda_bufr                   216230814           SUCCEEDED                   0         1          96.0
202405060400                 prep_ic                   216231363           SUCCEEDED                   0         1           6.0
202405060400                prep_lbc                   216230891           SUCCEEDED                   0         1           5.0
202405060400                 jedivar                   216231376           SUCCEEDED                   0         1          86.0
202405060400                    fcst                   216231381           SUCCEEDED                   0         1          80.0
202405060400           save_for_next                   216231397           SUCCEEDED                   0         1           7.0
202405060400             mpassit_g00                   216231386           SUCCEEDED                   0         1          39.0
202405060400                 upp_g00                   216231398           SUCCEEDED                   0         1          28.0
202405060400                   clean                   216230815           SUCCEEDED                   0         1           6.0
================================================================================================================================
202405060500               ioda_bufr                   216230816           SUCCEEDED                   0         1         102.0
202405060500                 prep_ic                   216231449           SUCCEEDED                   0         1           8.0
202405060500                prep_lbc                   216230892           SUCCEEDED                   0         1           5.0
202405060500                 jedivar                   216231450           SUCCEEDED                   0         1          85.0
202405060500                    fcst                   216231461           SUCCEEDED                   0         1          82.0
202405060500           save_for_next                   216231482           SUCCEEDED                   0         1           7.0
202405060500             mpassit_g00                   216231480           SUCCEEDED                   0         1          39.0
202405060500                 upp_g00                   216231483           SUCCEEDED                   0         1          28.0
202405060500                   clean                   216230817           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060600               ioda_bufr                   216230818           SUCCEEDED                   0         1          95.0
202405060600                 prep_ic                   216231510           SUCCEEDED                   0         1           7.0
202405060600                prep_lbc                   216230893           SUCCEEDED                   0         1           5.0
202405060600                 jedivar                   216231511           SUCCEEDED                   0         1          82.0
202405060600                    fcst                   216231513           SUCCEEDED                   0         1         173.0
202405060600           save_for_next                   216231527           SUCCEEDED                   0         1           7.0
202405060600             mpassit_g00                   216231528           SUCCEEDED                   0         1          56.0
202405060600                 upp_g00                   216231534           SUCCEEDED                   0         1          38.0
202405060600             mpassit_g01                   216231529           SUCCEEDED                   0         1          23.0
202405060600                 upp_g01                   216231532           SUCCEEDED                   0         1          19.0
202405060600                   clean                   216230819           SUCCEEDED                   0         1           5.0
================================================================================================================================
202405060700               ioda_bufr                   216230820           SUCCEEDED                   0         1         101.0
202405060700                 prep_ic                   216231565           SUCCEEDED                   0         1           8.0
202405060700                prep_lbc                   216230894           SUCCEEDED                   0         1           5.0
202405060700                 jedivar                   216231573           SUCCEEDED                   0         1          79.0
202405060700                    fcst                   216231575           SUCCEEDED                   0         1          81.0
202405060700           save_for_next                   216231590           SUCCEEDED                   0         1           7.0
202405060700             mpassit_g00                   216231587           SUCCEEDED                   0         1          39.0
202405060700                 upp_g00                   216231591           SUCCEEDED                   0         1          27.0
202405060700                   clean                   216230821           SUCCEEDED                   0         1           6.0
================================================================================================================================
......
```