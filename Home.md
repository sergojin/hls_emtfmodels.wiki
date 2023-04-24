First and foremost, you need to make sure you have hls4ml installed on your machine. 
You can find up to date documentation for how to do it on https://fastmachinelearning.org/hls4ml/

Clone the hls repository: 
> git clone https://github.com/sergojin/hls_emtfmodels.git

Edit the yml configuration file, there are few key things:
- path to the model json and h5 file with weights
- name of the output directory
- Xilinx part - I currently use Virtex-7 690T-2 but feel free to change to any supported chip
- Target clock period, you can also change this later
- for the precision I keep weights at <24,14> (14 integer bits and 10 fractional, this can be modified and optimized), inputs are all 13b integers and outputs are 8b integers

Execute: 
> hls4ml convert -c keras-config-emtf_ucv4.yml

This will create a project directory called my-hls-emtf-ucv4. Few things to examine and possibly change: 
- in build_prj.tcl you can change clock frequency if needed, I set it to 130MHz for the design to pass at the target 120MHz EMTF (give it some margin)
- in emtfptnn.cpp change HLS pragmas
>     #pragma HLS ARRAY_PARTITION variable=input1 complete dim=0 
>     #pragma HLS ARRAY_PARTITION variable=layer12_out complete dim=0
>     #pragma HLS INTERFACE ap_none port=input1
>     #pragma HLS INTERFACE ap_vld port=layer12_out
>     #pragma HLS PIPELINE
>     #pragma HLS latency min=1 max=13
- you can change precision in defines.h if needed

Compile the code and build RTL sources:
> hls4ml build -p my-hls-emtf-ucv4 -a

Once completed you can check out the reports in: emtfptnn_prj/solution1/syn/report/emtfptnn_csynth.rpt and VDHL sources in emtfptnn_prj/solution1/syn/vhdl/
I typically check timing and resource usage... my experinence with these models is that they barely pass/fail timing in HLS, but they are ok in the actual Vivado project
I think if we shrink/prune the model, the timing will be more comfortable.

Then I check out my Vivado project: 
> git clone https://github.com/sergojin/dnn_emtf_NN.git

The I copy all the VHDL files from emtfptnn_prj/solution1/syn/vhdl/ to dnn_emtf_NN/hdl/vhdl/

Note that I do a small trick here. Since the second NN output is 7 bits and not 8, I modify emtfptnn.vhd:
https://github.com/sergojin/dnn_emtf_NN/blob/main/hdl/vhdl/emtfptnn.vhd#L51
https://github.com/sergojin/dnn_emtf_NN/blob/main/hdl/vhdl/emtfptnn.vhd#L1523
Alex then takes the 2 upper bits for passing to uGMT

Open the project in Vivado (I use 2020.1, but should be updated).
There is a simple testbench in https://github.com/sergojin/dnn_emtf_NN/blob/main/hdl/testbench/top_tb.vhd that you can utilize for checking the data 
Run synthesis, place/route etc... it should pass timing constraints and the resources should be lower than HLS estimates.

Let me know if you have any questions.