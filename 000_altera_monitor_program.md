### Programming HPS using Altera Monitor Program

1. Install Intel FPGA Line tools (16.1)
1. Install University Program tools.
1. Open a project in Altera Monitor Program: 
    1. Launch the Monitor Program: ```<UP Installation Dir>/bin/altera-monitor-program```
    1. ```File -> New Project```
    1. Specify the project directory and name: \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/000.JPG)
    1. Specify the platform: \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/001.JPG)
    1. Specify **Getting Started** \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/002.JPG)
    1. Specify **top file:** \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/003.JPG)
    1. Specify system params: \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/004.JPG)
    1. Specify program memory: \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/005.JPG)
    1. Open the project: \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/006.JPG)
    1. Compile and Load the program (if issues occur, skip this step and perform the step below): \
        ![](https://github.com/alex-aleyan/de1soc/blob/master/minimal/minimal_000/figures/007.jpg)
    1.  If the above step does not work, perform:
        1. Actions->Download System (you can perform this using quartus_pgmw using GOLDEN sof) 
        1. Actions->Configure HPS
        1. Actions->Load