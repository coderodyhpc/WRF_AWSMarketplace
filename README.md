# WRF_AWSMarketplace

___________________________________________________________________________________________________________________________________________
**Odycloud NWP & AQM with added preprocessing apps and support (Arm Neoverse V3)** 
  
:white_medium_square: v7.0.1        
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
+ The AMI includes a new compilation of WRFv4.8.1-CMAQv6 to perform coupled numerical weather predictions - air quality modeling: 
    - /home/ubuntu/WRF-CMAQ (chemical mechanism: cracmm3 with deposition scheme chose via script)     
+ The AMI includes 3 scripts to accelerate the download of meteorological data at /home/ubuntu/DATA: GFS_download and NAM_download for interactive download of GFS and NAM files, respectively; download_GFS for downloading of GFS files via a batch call 
+ Preprocessing tools: WPS (/home/ubuntu/PREPRO/WPS)  
+ Postprocessing tools: ARWpost, WRF-python
<p>THE AMI AND SOFTWARE INCLUDED ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE AMI/SOFTWARE OR THE USE OR OTHER DEALINGS IN THE AMI/SOFTWARE.</p>
<p>Contact us (support@odycloud-hpc.com) if you have any questions. More specifically, send us an email if you are not sure how to use WRF-CMAQ or if you need any tailoring to the bash scripts driving this type of simulation.</p> 
___________________________________________________________________________________________________________________________________________
___________________________________________________________________________________________________________________________________________
**Odycloud NWP & AQM with added preprocessing apps and support (Arm Neoverse V3)** 
  
:white_medium_square: v7.0.0        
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
+ The AMI includes a new compilation of WRFv4.8.1-CMAQv6 to perform coupled numerical weather predictions - air quality modeling: 
    - /home/ubuntu/WRF-CMAQ (chemical mechanism: cracmm3 with deposition scheme chose via script)     
+ The AMI includes 3 scripts to accelerate the download of meteorological data at /home/ubuntu/DATA: GFS_download and NAM_download for interactive download of GFS and NAM files, respectively; download_GFS for downloading of GFS files via a batch call 
+ Preprocessing tools: WPS (/home/ubuntu/PREPRO/WPS)  
+ Postprocessing tools: ARWpost, WRF-python
<p>THE AMI AND SOFTWARE INCLUDED ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE AMI/SOFTWARE OR THE USE OR OTHER DEALINGS IN THE AMI/SOFTWARE.</p>
<p>Contact us (support@odycloud-hpc.com) if you have any questions. More specifically, send us an email if you are not sure how to use WRF-CMAQ or if you need any tailoring to the bash scripts driving this type of simulation.</p> 
___________________________________________________________________________________________________________________________________________

  
