**Odycloud NWP & AQM with added preprocessing apps and support (Arm Neoverse V3)** 
  
<p>This a community AMI available at the AWS us-east-1 region. It is intended as a pre-configured stack to run several HPC codes out of the box using EC2 instances powered by aarch64-NeoverseV3 cores. For support, further configuration or to run in another region, you will need to upgrade to the AMI available from the Marketplace (Odycloud NWP & AQM ARM64 AMI with added preprocessing apps and support).</p> 
<p>The AMI is built on Ubuntu 26.04, where each pre-installed package has its own license terms. and adds the following packages & apps: EFA v1.51 (distributed under open-source licenses - see its own documentation for component licenses); HDF5 v2.1.1 (permissive BSD-style open-source license); hwloc v2.15.0 (BSD 3-Clause License); OpenMPI v 5.0.11 (BSD 3-Clause License OpenMPI variant); NetCDF-C v4.10.1 and NetCDF-Fortran v4.6.5 (permissive BSD 3-Clause License).<p/> 
:white_medium_square: v1.0.0
+ The O/S is Ubuntu 26.04
+ The AMI includes the latest version of WRF optimized for ARM64-NeoverseV3 with the following executables:  
    - WRF-4.8.1 ARW (/home/ubuntu/WRF-4.8)     
+ The AMI includes the recently released CMAQv6 to perform air quality modeling with CRACMM3 as the chemical mechanism
  -  CMAQv6 (/home/ubuntu/CMAQ/CCTM/scripts/BLD_CCTM_v6_gcc_cracmm3)     
+ The AMI includes CMAQv5.5 to perform air quality modeling with 4 different combinations of chemical mechanism and deposition module: 
    - /home/ubuntu/CMAQv5/CCTM/scripts/BLD_CCTM_v55_gcc_cb6r5_ae7_aq_m3dry (chemical mechanism: cb6r5_ae7_aq, deposition scheme: m3dry)
    - /home/ubuntu/CMAQv5/CCTM/scripts/BLD_CCTM_v55_gcc_cb6r5_ae7_aq_stage (chemical mechanism: cb6r5_ae7_aq, deposition scheme: stage)
    - /home/ubuntu/CMAQv5/CCTM/scripts/BLD_CCTM_v55_gcc_cracmm2_m3dry (chemical mechanism: cracmm2, deposition scheme: m3dry)
    - /home/ubuntu/CMAQv5/CCTM/scripts/BLD_CCTM_v55_gcc_cracmm2_stage (chemical mechanism: cracmm2, deposition scheme: stage)     
+ The AMI includes WRF-CMAQ to perform coupled numerical weather predictions - air quality modeling: 
    - /home/ubuntu/WRF-CMAQ (chemical mechanism: cracmm3 with deposition scheme chose via script)     
<p>THE AMI AND SOFTWARE INCLUDED ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE AMI/SOFTWARE OR THE USE OR OTHER DEALINGS IN THE AMI/SOFTWARE.</p>
___________________________________________________________________________________________________________________________________________

  
