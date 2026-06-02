# Installing docker desktop

1. install docker desktop
   * Check version needed on powershell `echo $env:PROCESSOR_ARCHITECTURE` AMD64/ARM64
2. Check virtualisation is enabled
   * task manager - performance - CPU
3. Install wsl 
   * Open powershell as administrator
   * `wsl --install`
   * restart computer
   * set WSL 2 as default `wsl --set-default-version 2`