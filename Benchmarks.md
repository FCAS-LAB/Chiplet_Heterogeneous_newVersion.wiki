
# YAML配置文件格式

```
# Phase 1 configuration.
phase1:
  # Process 0
  - cmd: "$BENCHMARK_ROOT/bin/matmul_cu"
    args: ["0", "1"]
    log: "gpgpusim.0.1.log"
    is_to_stdout: false
    pre_copy: "$SIMULATOR_ROOT/gpgpu-sim/configs/tested-cfgs/SM2_GTX480/*"
  # Process 1
  - cmd: "$BENCHMARK_ROOT/bin/matmul_cu"
    args: ["1", "0"]
    log: "gpgpusim.1.0.log"
    is_to_stdout: false
    pre_copy: "$SIMULATOR_ROOT/gpgpu-sim/configs/tested-cfgs/SM2_GTX480/*"
  ......

# Phase 2 configuration.
phase2:
  # Process 0
  - cmd: "$SIMULATOR_ROOT/popnet/popnet"
    args: ["-A", "2", "-c", "2", "-V", "3", "-B", "12", "-O", "12", "-F", "4", "-L", "1000", "-T", "10000000", "-r", "1", "-I", "../bench.txt", "-R", "0"]
    log: "popnet.log"
    is_to_stdout: false

```

YAML配置文件的第一层支持的关键字是：

- `phase1`：配置第一阶段的仿真器进程。
- `phase2`：配置第二阶段的仿真器进程。

这两个关键字下面都是数组，每项对应于一个并发的仿真器进程。`phase1`和`phase2`都可以支持多个仿真进程。

仿真器进程的配置支持如下关键字：

- `cmd`：表示仿真器的命令。字符串表示。支持环境变量`$BENCHMARK_ROOT`和`$SIMULATOR_ROOT`。
- `args`：表示仿真器的参数。字符串数组表示。支持环境变量`$BENCHMARK_ROOT`和`$SIMULATOR_ROOT`。
- `log`：表示日志的名称。不能使用相对路径或绝对路径。
- `is_to_stdout`：表示是否将仿真器的标准输出/错误输出重定向到interchiplet的标准输出。
- `pre_copy`：有些仿真器需要一些额外的文件才能启动仿真。这个关键字是字符串。如果需要复制多个文件，则用空格隔开，用引号包围。

在YAML里面使用相对路径时，以当前路径作为基础。推荐使用环境变量构成绝对路径。

- `$BENCHMARK_ROOT`表示测试程序的路径，根据YAML文件的位置决定。
- `$SIMULATOR_ROOT`表示仿真器的路径，通过setup_env.sh决定。
