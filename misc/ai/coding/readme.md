# Coding with LLM

## VSCode (feat `ollama`)

- ollama + `qwen3:4b`
- https://marketplace.visualstudio.com/items?itemName=Continue.continue + https://docs.continue.dev/ide-extensions/install

```shell
ollama pull qwen3:4b
```
```yaml
models:
- name: Qwen3 4B
  provider: ollama
  model: qwen3:4b
```


TODO(butuzov): орзібратись як запускати агентів бо не може контіню нічого зробить

also 

 > ollama list
NAME                                          ID              SIZE      MODIFIED
qwen3:4b                                      359d7dd4bcda    2.5 GB    24 minutes ago
gemma4:latest                                 c6eb396dbd59    9.6 GB    7 days ago
gemma4:31b                                    6316f0629137    19 GB     7 days ago
ollama.com/library/qwen3-coder-next:q4_K_M    ca06e9e4087c    51 GB     3 weeks ago