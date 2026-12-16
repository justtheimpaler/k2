## Installing Docker Model Runner

To install Docker Model Runner follow the steps:

```bash
sudo apt-get update
sudo apt-get install docker-model-plugin
```

Then download and run a model:

```bash
docker model pull ai/qwen3:0.6B-Q4_0
docker model run ai/qwen3:0.6B-Q4_0
```

docker model run ai/qwen3:0.6B-Q4_0 -d
docker model ps -a

docker stop docker-model-runner
docker model run ai/smollm2

docker model run ai/llama3.2:1B-Q4_K_M
docker model run meta-llama/Llama-3.2-1B
docker model run deepseek-ai/deepseek-coder-1.3b-base

docker model run -p 0.0.0.0:12434:12434 ai/smollm2

docker model start-runner --host 0.0.0.0 --port 12434



docker model pull ai/gemma4:e2b-bf16

docker model pull ai/gemma4:e4b