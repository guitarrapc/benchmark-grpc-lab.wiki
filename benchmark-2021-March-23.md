==> Running benchmark for dotnet_api_bench / api...
    Requests/sec:       7207.07
==> Running benchmark for dotnet_grpc_bench / grpc...
    Requests/sec:       7807.11
==> Running benchmark for dotnet_grpc_bench / mo...
    Requests/sec:       7334.46
==> Running benchmark for dotnet_grpc_https_bench / grpc...
    Requests/sec:       6755.30
==> Running benchmark for dotnet_grpc_https_bench / mo...
    Requests/sec:       6391.29
-----
Benchmark finished. Detailed results are located in: results/212203T155242
Unable to find image 'ruby:2.7-buster' locally
2.7-buster: Pulling from library/ruby
e22122b926a1: Pull complete
f29e09ae8373: Pull complete
e319e3daef68: Pull complete
e499244fe254: Pull complete
5a6ebed20e89: Pull complete
71ad0566c818: Pull complete
dcce2c7fc6a5: Pull complete
740f872d1cac: Pull complete
Digest: sha256:15f548052bb07448cfedcb82388c3499e388c5d69f6e0f827dd207df223ee95e
Status: Downloaded newer image for ruby:2.7-buster
--------------------------------------------------------------------------------------------------------------------------------
| name               |   req/s |   avg. latency |        90 % in |        95 % in |        99 % in | avg. cpu |   avg. memory |
--------------------------------------------------------------------------------------------------------------------------------
| grpc-dotnet_grpc   |    7785 |        6.29 ms |        5.97 ms |       60.06 ms |       72.72 ms |   66.45% |     51.85 MiB |
| mo-dotnet_grpc     |    7312 |        6.68 ms |        6.26 ms |       53.70 ms |       70.65 ms |   72.07% |     55.01 MiB |
| api-dotnet_api     |    7196 |        6.83 ms |        6.85 ms |       30.24 ms |       69.91 ms |   96.35% |     56.48 MiB |
| grpc-dotnet_grpc_https |    6745 |        7.28 ms |        7.13 ms |       42.27 ms |       63.04 ms |   83.06% |     58.43 MiB |
| mo-dotnet_grpc_https |    6367 |        7.68 ms |        7.91 ms |       38.85 ms |       62.95 ms |   84.33% |     60.56 MiB |
--------------------------------------------------------------------------------------------------------------------------------
All done.