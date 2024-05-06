You can learn the following topics from this page:
 
* How to create or modify the source code of a benchmark to execute on Chiplet Simulator
* How to create the configuration file (YAML format) of a novel benchmark

# Create souce codes of benchmark
 
Considering the complexity of the software stack of heterogeneous systems, it should not expect that there is a available and standard software stack for every experimental platform on this simulator. Hence, the task partition and task management should be done manually. Each simulator should have one individual executable file. For example, different executable files should be provided to SniperSim and GPGPUSim. Moreover, simulators can share the same executable file if they perform same task on different datasets, as Same-Task-Multiple-Data.

Take the matmul benchmark as example. In matmul benchmark, CPU takes the responsibility to generate source matrixes and communicate data with GPGPUSim, while the matrix multiplex operation is performed by three GPGPUSim. Each GPGPUSim handles a part of data. The benchmark provides separate executable files for SniperSim and GPGPUSim.

Several APIs should be added into benchmarks to perform communication and synchronization between process. In one complete software stack (like CUDA), similar APIs are injected into software stack.
 
# API lists

## C APIs

```
syscall_return_t sendGpuMessage(int64_t __dst_x, int64_t __dst_y, int64_t __src_x, int64_t __src_y, int64_t* __addr, int64_t __size);
syscall_return_t readGpuMessage(int64_t __dst_x, int64_t __dst_y, int64_t __src_x, int64_t __src_y, int64_t* __addr, int64_t __size);
```

`__dst_x` and `__dst_y` specify the destination address (CPU address). `__src_x` and `__src_y` specify the source address (GPU address). `__addr` specifies the pointer to the data array. `__size` specifies the number of data in the data array. The total amount of transferred bytes equals to `__size * sizeof(int64_t)`.

Functions return the result of the operation. 0 means the transmission operation success while 1 means the transmission operation fail.

The declaration of these APIs is provided in `$SIMULATOR_ROOT/interchiplet/includes/apis_c.h`. The implementation of these APIs is compiled into a static library `$SIMULATOR_ROOT/interchiplet/lib/libinterchiplet_c.a` which should be linked to benchmark.

TODO: APIs fixes the format of transferred data must be int64. It should be changed to void* to support all kind of data.

TODO: More flexibility way to specify the source and the destination address.

## CUDA APIs

```
__global__ void passMessage(int __dst_x, int __dst_y, int __src_x, int __srx_y, int64_t* __addr, int __size, int* __res);
__global__ void readMessage(int __dst_x, int __dst_y, int __src_x, int __srx_y, int64_t* __addr, int __size, int* __res);
```

`__dst_x` and `__dst_y` specify the destination address (CPU address). `__src_x` and `__src_y` specify the source address (GPU address). `__addr` specifies the pointer to the data array. `__size` specifies the number of data in the data array. The total amount of transferred bytes equals to `__size * sizeof(int64_t)`.

The operation result is returned by `__res`. 0 means the transmission operation success while 1 means the transmission operation fail.

The declaration of these APIs is provided in `$SIMULATOR_ROOT/interchiplet/includes/apis_cu.h`. The implementation of these APIs is compiled into a static library `$SIMULATOR_ROOT/interchiplet/lib/libinterchiplet_cu.a` which should be linked to benchmark.

TODO: APIs fixes the format of transferred data must be int64. It should be changed to void* to support all kind of data.

TODO: More flexibility way to specify the source and the destination address.

TODO: support of the following APIs: lock/unlock/barrier.

# YAML Configuration File Format.

The execution process is controlled by a YAML configuration file. One benchmark must have at least one YAML configuration file. More configuration files can be created to describe different configuration of one benchmark.

The example structure of YAML file is as below:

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
 
In above configuration files, the first level tags are
 
* `phase1` provides the configuration to processes in phase1.
* `phase2` provides the configuration to processes in phase2.
 
Both `phase1` and `phase2` accept a list of process configuration structures. Each structure corresponds to one parallel simulator process.

Configuration structures provide following tags:

- `cmd` presents the command of the simulator. A string is accepted. Environment variable `$BENCHMARK_ROOT` and `$SIMULATOR_ROOT` is supported to describe the path of the simulator.
- `args` presents the arguments of the simulator. A list of string is accepted. Environment variable `$BENCHMARK_ROOT` and `$SIMULATOR_ROOT` is also supported to specify the path of related files. `cmd` and `args` combine the SHELL command to execute one simulator.
- `log` presents the name of logger. A string is accepted. Neither absolute path nor related path is supported. The log file is stored in the sub-directory of each simulation process.
- `is_to_stdout` presents whether the standard output and standard error output of this simulator process are redirect to the standard output of interchiplet.
- `pre_copy` provides a list of files that should be copied to the sub-directory of this simulation process before calling the simulator. A string is accepted. If there are multiple files to copy, files are separated by space.

TODO: Change pre_copy to pre_cmd.

Following commands are supported when write one benchmark configuration file.

- `$BENCHMARK_ROOT` presents the root path of the benchmark, specified by the location of YAML configuration file.
- `$SIMULATOR_ROOT` presents the root path of Chiplet Simulator, setup by setup_env.sh.
