## Benchmarked on: AWS m5a.4xlarge (16 cores, 32 GB RAM, Amazon Linux 2)

Benchmark duration per suite: 30s

client concurrency: 50

client connections: 20

1 CPU server (1 CPU client)

```
--------------------------------------------------------------------------------------------------------------------------------
| name               |   req/s |   avg. latency |        90 % in |        95 % in |        99 % in | avg. cpu |   avg. memory |
--------------------------------------------------------------------------------------------------------------------------------
| grpc-dotnet_grpc   |   10416 |        4.70 ms |        2.69 ms |       10.78 ms |       78.26 ms |   48.78% |     42.91 MiB |
| api-dotnet_api     |    9715 |        5.05 ms |        5.58 ms |       25.77 ms |       72.56 ms |   77.23% |     44.68 MiB |
| mo-dotnet_grpc     |    9713 |        5.03 ms |        5.34 ms |       37.84 ms |       75.91 ms |   52.97% |     45.14 MiB |
| apihttp2-dotnet_api |    9630 |        5.10 ms |        5.58 ms |       26.54 ms |       71.88 ms |   78.59% |      44.8 MiB |
| grpc-dotnet_grpc_https |    7986 |        6.13 ms |        5.79 ms |       58.81 ms |       75.51 ms |   56.56% |      47.2 MiB |
| mo-dotnet_grpc_https |    7647 |        6.38 ms |        5.91 ms |       55.51 ms |       75.12 ms |   61.25% |     50.91 MiB |
--------------------------------------------------------------------------------------------------------------------------------
```

client concurrency: 300

client connections: 20

8 CPU server (8 CPU client)

```
--------------------------------------------------------------------------------------------------------------------------------
| name               |   req/s |   avg. latency |        90 % in |        95 % in |        99 % in | avg. cpu |   avg. memory |
--------------------------------------------------------------------------------------------------------------------------------
| grpc-dotnet_grpc   |   58002 |        4.74 ms |       10.54 ms |       16.70 ms |       32.94 ms |  334.63% |     77.32 MiB |
| apihttp2-dotnet_api |   57050 |        4.97 ms |        6.67 ms |        8.62 ms |       16.14 ms |  624.32% |     92.57 MiB |
| api-dotnet_api     |   56839 |        5.00 ms |        6.67 ms |        8.55 ms |       16.49 ms |  595.99% |      90.2 MiB |
| mo-dotnet_grpc     |   55764 |        4.96 ms |       10.87 ms |       16.06 ms |       24.65 ms |  399.02% |     91.22 MiB |
| grpc-dotnet_grpc_https |   45464 |        6.29 ms |       11.17 ms |       16.29 ms |       28.65 ms |  460.28% |     87.83 MiB |
| mo-dotnet_grpc_https |   41865 |        6.81 ms |       11.97 ms |       16.62 ms |       26.21 ms |   477.9% |     97.48 MiB |
```

