Welcome to the Chiplet_Heterogeneous_newVersion wiki!

# Installation

**1. Clone the repository from github and enter downloaded repository.**

    ```
    git clone https://github.com/FCAS-SCUT/Chiplet_Heterogeneous_newVersion.git
    cd Chiplet_Heterogeneous_newVersion
    ```

    Following commands are executed under the root folder of the repository. Crossing this wiki, the root of the repository is referenced as `$SIMULATOR_ROOT`.

**2. Initialize and update submodules.** 3rd-parity repositories as SniperSim and GPGPUSim will be download and updated.

    ```
    git submodule init
    git submodule update
    ```


**3. Setup environment.** If operation successes, `setup_environment succeeded` is printed to terminal.

    ```
    source setup_env.sh
    ```

**4. Apply modifications to SniperSim and GPGPUSim.** Skipping Step4, the simulator can still execute benchmarks, but no interactions between chiplets are performed.

    ```
    ./apply_path.sh
    ```

**5. Compile SniperSim.**

    ```
    cd snipersim
    make -j4
    ```

**6. Compile GPGPUSim.** Installation of GPGPUSim requires below conditions:

- CUDA environment is correctly installed and configured. Imported GPGPUSim supports CUDA version from 4.0 to 11.0. See README within GPGPUSim for details.
- GPGPUSim has limitation on compiler version. According to our experiment, GCC7 is recommended.

    ```
    cd gpgpu-sim
    make -j4
    ```

**7. Compile Popnet.**

    ```
    cd popnet
    make -j4
    ```

**8. Compile Chiplet simulator.** Chiplet simulator is managed by CMake.

    ```
    cd interchiplet
    mkdir build
    cd build
    cmake ..
    make
    ```

    If operation successes, **interchiplet** can be found under interchiplet/bin, while libinterchiplet_c.a and libinterchiplet_cu.a can be found under interchiplet/lib.

# Execution

# Demo Benchmark

