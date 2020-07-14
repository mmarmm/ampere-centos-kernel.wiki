<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=unicode">
<meta name=Generator content="Microsoft Word 15 (filtered)">
</head>

<body lang=EN-US link="#0563C1" vlink="#954F72">

<div class=WordSection1>

<div>

<p class=MsoNormal align=center style='text-align:center'><b><span
style='font-size:24.0pt;color:black'>Ampere Altra<sup>TM</sup> Linux Kernel
Porting Guide</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_Toc517697715"></a><a name="_Toc511918938"></a><b><span
style='font-size:24.0pt;color:black'>Introduction</span></b></p>

<p class=MsoNormal><span style='color:black'>This guide provides information
regarding Linux kernel features and patches that apply to the Ampere Altra<sup>TM</sup>
SoC. It provides a guideline regarding accepted, posted, and pending but
unposted kernel patches that may assist developers in porting their kernels to
support Ampere Altra features.</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>This document assumes a stock
Linux kernel version 4.18 base, which can be found here:&nbsp;</span><a
href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/"><span
style='color:blue'>https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/</span></a><span
style='color:black'> .</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>For any question, please contact
the Ampere support team: </span><a href="mailto:support@amperecomputing.com"><span
style='color:blue'>support@amperecomputing.com</span></a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>Note: the eMag kernel wiki has
been moved here: </span><a
href="https://github.com/AmpereComputing/ampere-centos-kernel/wiki/Ampere-CentOS-7.5-Kernel-wiki"><span
style='color:blue'>https://github.com/AmpereComputing/ampere-centos-kernel/wiki/Ampere-CentOS-7.5-Kernel-wiki</span></a></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_Toc517697716"></a><a name="_Toc511918939"></a><b><span
style='font-size:24.0pt;color:black'>Linux Kernel Features</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>The majority of Ampere Altra SoC
features are already part of the 4.18 kernel. There is no additional high-level
feature missing as of this writing. Note that there are supporting platform
functionality (i.e USB, etc.) that require backporting to 4.18 (see below).</span></p>

<p class=MsoNormal style='line-height:106%'><a name="_Toc517697717"></a><a
name="_Toc511918940"></a><b><span style='font-size:24.0pt;line-height:106%;
color:black'>&nbsp;</span></b></p>

<p class=MsoNormal style='line-height:106%'><b><span style='font-size:24.0pt;
line-height:106%;color:black'>SoC Kernel Repositories</span></b></p>

<p class=MsoNormal style='line-height:106%'>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>The table below shows the
repositories for the Ampere Altra kernel, which are based on the stock CentOS
Linux kernel.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=0 cellspacing=0 cellpadding=0 width=637
 style='width:477.75pt;margin-left:5.4pt;border-collapse:collapse'>
 <tr>
  <td width=349 valign=top style='width:261.75pt;border-top:#F79646;border-left:
  #F79646;border-bottom:#000001;border-right:#000001;border-style:solid;
  border-width:1.0pt;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><b>Repositories</b></p>
  </td>
  <td width=288 valign=top style='width:215.95pt;border-top:solid #F79646 1.0pt;
  border-left:none;border-bottom:solid #000001 1.0pt;border-right:solid #F79646 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><b><span style='color:black'>Comment</span></b></p>
  </td>
 </tr>
 <tr style='height:27.85pt'>
  <td width=349 valign=top style='width:261.75pt;border-top:none;border-left:
  solid #F79646 1.0pt;border-bottom:solid #000001 1.0pt;border-right:solid #000001 1.0pt;
  padding:0in 5.4pt 0in 4.9pt;height:27.85pt'>
  <p class=MsoNormal><a
  href="https://github.com/AmpereComputing/ampere-centos-kernel"><span
  class=internetlink><span style='color:blue'>https://github.com/AmpereComputing/ampere</span></span></a><span
  class=internetlink><span style='color:blue'>-al-altra-kernel</span></span></p>
  </td>
  <td width=288 valign=top style='width:215.95pt;border-top:none;border-left:
  none;border-bottom:solid #000001 1.0pt;border-right:solid #F79646 1.0pt;
  padding:0in 5.4pt 0in 4.9pt;height:27.85pt'>
  <p class=MsoNormal><span style='color:black'>Ampere Altra kernel GIT
  repository- Branch amp-altra-8.0-kernel:</span></p>
  <p class=MsoNormal><span style='color:black'>kernel 4.18 for Ampere Altra</span></p>
  </td>
 </tr>
 <tr>
  <td width=349 valign=top style='width:261.75pt;border-top:none;border-left:
  solid #F79646 1.0pt;border-bottom:solid #F79646 1.0pt;border-right:solid #000001 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><a
  href="https://github.com/AmpereComputing/ampere-centos-build"><span
  class=internetlink><span style='color:blue'>https://github.com/AmpereComputing/ampere-</span></span></a><span
  class=internetlink><span style='color:blue'>altra-build</span></span></p>
  </td>
  <td width=288 valign=top style='width:215.95pt;border-top:none;border-left:
  none;border-bottom:solid #F79646 1.0pt;border-right:solid #F79646 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>Ampere
  Altra kernel RPM compiling GIT repository- Branch ampere-altra-8.0-build:
  kernel 4.18 RPM’s for Ampere Altra</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><b><span style='font-size:24.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><a name="_Toc517697718"></a><a name="_Toc511918941"></a><b><span
style='font-size:24.0pt;color:black'>Kernel Configuration</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>There is no Ampere Altra kernel
specific configuration file, it relies on the default configuration. In
general, the default will include all that is needed. You can confirm that all
required drivers are included by cross checking with the table below.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=638
 style='width:478.5pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><b><span style='color:black'>Kernel Configuration</span></b></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><b><span style='color:black'>Comment</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_SENSORS_XGENE</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>SoC temperature/power sensors
  driver</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_I2C_XGENE_SLIMPRO</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>I2C interface driver to boot
  processor</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_I2C_DESIGNWARE_PLATFORM</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>I2C driver for bus directly
  expose to the OS</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_I2C_DESIGNWARE_CORE</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>I2C driver for bus directly
  expose to the OS</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_SERIAL_AMBA_PL011</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>Serial console driver</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_SERIAL_AMBA_PL011_CONSOLE</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>Serial console driver</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_ACPI_BUTTON</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>Require for power off support</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_ACPI_XXXX</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>General ACPI support
  configuration</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_ARM64</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>General ARM64 support</span></p>
  </td>
 </tr>
 <tr>
  <td width=326 valign=top style='width:244.35pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>CONFIG_PCI</span></p>
  </td>
  <td width=312 valign=top style='width:234.15pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>General PCIe support</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><a name="_Toc517697719"></a><a name="_Toc511918942"></a><b><span
style='font-size:24.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:24.0pt;color:black'>Ampere Altra
Patches</span></b></p>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><span style='color:black'>This section describes all patches
related to Ampere Altra. In general, all patches are targeted for upstream. The
only exception is patch marked with “NOUPSTREAM”.</span><a name="_msoanchor_1"></a><a
href="#_msocom_1">[MM1]</a>&nbsp;<span style='color:black'> These patches -
with no intention to upstream - may have one or more of the following reasons:</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'><span
style='color:black'>●</span><span style='font-size:7.0pt;color:black'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span
style='color:black'>Back ported patch and not applicable for upstream</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'>&nbsp;</p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'><span
style='color:black'>●</span><span style='font-size:7.0pt;color:black'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span
style='color:black'>Patch will never be accepted upstream as there is another
solution in-flight</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'>&nbsp;</p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'><span
style='color:black'>●</span><span style='font-size:7.0pt;color:black'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span><span
style='color:black'>Patch applicable to a specific individual and have no
overall benefit to all or to the maintainer</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'><span
style='color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'><span
style='color:black'>●     Patch will never be accepted upstream but may be
beneficial to a specific version of the kernel</span></p>

<p class=MsoNormal style='margin-left:.5in;text-indent:-.25in'>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>Patches are separate into three
categories – required, optional, and obsolete. Required patches are minimum
patch required to have a bootable, working, and reasonable system performance.
Optional patches are patches that provide extra features but not required to
have a basic working system. Obsolete patches are patches that are no longer
relevant.</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_Toc511918943"><b><span style='font-size:24.0pt;
color:black'>Linux Kernel 4.1</span></b></a><b><span style='font-size:24.0pt;
color:black'>8 Required Patches</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_emjfk4bgkgo2"></a><a name="_Toc511918945"></a><a
name="_Toc517697722"></a><a name="_Toc517697721"></a><b><span style='font-size:
18.0pt;color:black'>USB</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>These patches are required to
properly support USB on Ampere Altra. Without this patch set, pre-5.3 will
crash on boot.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=635
 style='width:476.25pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>5.3</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>2daaefd</span><a
  name="_msoanchor_2"></a><a href="#_msocom_2">[MM2]</a>&nbsp;</p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: lib/genalloc: add
  gen_pool_dma_zalloc() for zeroed DMA allocations</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>5.3</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>56ae2a91</span></p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: USB: use genalloc for
  USB HCs with local memory</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>5.3</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>920eeec8</span></p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: USB: drop
  HCD_LOCAL_MEM flag</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>5.3</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>391bde5</span></p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: usb: don't create dma
  pools for HCDs with a localmem_pool</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.85pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>5.3</span></p>
  </td>
  <td width=82 valign=top style='width:61.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>cea1f46</span></p>
  </td>
  <td width=481 valign=top style='width:360.85pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: usb: add a
  hcd_uses_dma helper</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_Toc511918952"></a><a name="_Toc517697725"></a><a
name="_Toc517697724"></a><a name="_Toc517697723"></a><a name="_3301o4ortual"></a><a
name="_Toc517697729"></a><b><span style='font-size:18.0pt;color:black'>PMU</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><a name="_Hlk516660059"><span style='color:black'>These
driver patches </span></a><span style='color:black'>are required to support
DMC-620, CMN-600, ARM DSU, SPE PMU hardware on Ampere Altra.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=683
 style='width:512.5pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><b><span style='color:black'>CMN-600</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>55bce93</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf: Add Arm CMN-600
  DT binding</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>e5d5535</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: WIP: perf: Add Arm
  CMN-600 PMU driver</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>e524280</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: WIP: perf/arm-cmn: Add
  ACPI support</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>d872d48</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM</span><a
  name="_msoanchor_3"></a><a href="#_msocom_3">[MM3]</a>&nbsp;<span
  style='color:black'>: centos: defconfig: Add CMN-600 PMU support</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>19a1b38</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>Perf: arm-cmn: Allow irq to be
  shared.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>c6f079f</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf: arm_cmn: improve and make
  it work on 2P.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><b><span style='color:black'>ARM SPE</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>2f798e1</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: crypto: authenc - fix
  parsing key with misaligned rta_len</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>88946a</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI/PPTT: Modify node
  flag detection to find last IDENTICAL</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>4a82e16</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI/PPTT: Add
  function to return ACPI 6.3 Identical tokens</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>109e804</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm_pmu: acpi: spe:
  Add initial MADT/SPE probing</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>83ceadd</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf: arm_spe: Enable
  ACPI/Platform automatic module loading</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>9649e43</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPICA: ACPI 6.3: PPTT
  add additional fields in Processor S…</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>5.2</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>20a3235</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPICA: ACPI 6.3:
  MADT: add support for statistical profili…</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>f0bfb65</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM:</span><a
  name="_msoanchor_4"></a><a href="#_msocom_4">[MM4]</a>&nbsp;<span
  style='color:black'> centos: defconfig: Add ARM SPE PMU support</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><b><span style='color:black'>ARM DSU</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>c015bb2</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf: arm_dsu: Allow IRQ to be
  shared among devices.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>d5b4ea2</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf: arm_dsu: Support ACPI
  mode.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>63fbb8b</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: centos: defconfig:
  Enable ARM_DSU_PMU support</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><b><span style='color:black'>ARM DMC-620</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>e287be8</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf: Add ARM DMC-620 PMU
  driver.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>2f21c8a</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: centos: defconfig:
  Add DMC-620 PMU support</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>871759d</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf: arm_dmc620: Update ACPI
  ID.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>&nbsp;</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><b><span style='color:black'>ARM SMMUv3 PMU (PMCG)</span></b></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>0a24ea6</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>perf/core: Add function to test
  for event exclusion flags.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>23353f8</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/core: Add PERF_PMU_CAP_NO_EXCLUDE
  for exclusion incapable PMUs.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>90314cd</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI/IORT: Add support
  for PMCG.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>1fa69b2</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/smmuv3: Add arm64
  smmuv3 pmu driver.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>6f3efbe</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/smmuv3: Add MSI
  irq support.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>236a28b</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/smmuv3: Validate
  group size.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>9482e6e</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/smmuv3: Validate
  groups for global filtering.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>5.6</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>43046fc</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: perf/smmuv3: Remove
  the leftover put_cpu() in error path In…</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>Accepted</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>1164351</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>Allow sharing MMIO registers
  with the SMMU driver.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>Accepted</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>4964038</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>ACPI/IORT: Fix PMCG node always look
  for a single ID mapping.</span></p>
  </td>
 </tr>
 <tr>
  <td width=75 valign=top style='width:55.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal style='line-height:106%'><span style='color:black'>TBD</span></p>
  </td>
  <td width=76 valign=top style='width:57.3pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>283833f</span></p>
  </td>
  <td width=532 valign=top style='width:399.25pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: perf: arm_cmn: add
  new code drop off from ARM.</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><a name="_Toc517697732"></a><a name="_Toc511918954"></a><b><span
style='font-size:18.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>Configuration</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>These patches are required to
support Ampere Altra SoC. These patches provide optimization for Ampere
processors.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=647
 style='width:485.25pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:53.95pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=74 valign=top style='width:55.75pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=501 valign=top style='width:375.55pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.95pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal style='line-height:106%'>TBD</p>
  </td>
  <td width=74 valign=top style='width:55.75pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>7ff12da</span></p>
  </td>
  <td width=501 valign=top style='width:375.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm64: Kconfig: Enable
  NODES_SPAN_OTHER_NODES config for NUMA</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><span style='color:black'>These patches are required for
compilation with the Ampere Ampere compiler (based on GCC: </span><a
href="https://www.gnu.org/software/gcc/"><span class=internetlink><span
style='color:blue'>https://www.gnu.org/software/gcc/</span></span></a><span
style='color:black'> ): </span><a
href="https://developer.amperecomputing.com/resources/"><span style='color:
blue'>https://developer.amperecomputing.com/resources/</span></a><span
style='color:black'> .</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.15pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=74 valign=top style='width:55.2pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=507 valign=top style='width:380.55pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>N/A</p>
  </td>
  <td width=74 valign=top style='width:55.2pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>686c6da</span></p>
  </td>
  <td width=507 valign=top style='width:380.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: Workaround APM gcc
  issue with loop-optimization when building perf</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>N/A</p>
  </td>
  <td width=74 valign=top style='width:55.2pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>8afb6a8</span></p>
  </td>
  <td width=507 valign=top style='width:380.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: scripts: Fix
  compilation error when using Ampere native toolchain</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>N/A</p>
  </td>
  <td width=74 valign=top style='width:55.2pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>f9311e4</span></p>
  </td>
  <td width=507 valign=top style='width:380.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: scripts: Fix
  compilation error when using Ampere native toolchain</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>N/A</p>
  </td>
  <td width=74 valign=top style='width:55.2pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>c116c82</span></p>
  </td>
  <td width=507 valign=top style='width:380.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: Workaround Ampere
  gcc issue with loop-optimization when building perf</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><a name="_Toc517697733"></a><b><span style='font-size:18.0pt;
color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>ARM64</span></b></p>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><span style='color:black'>&nbsp;This patch is required to
fix kernel crash.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=74 valign=top style='width:55.7pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=507 valign=top style='width:380.05pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal>5.2</p>
  </td>
  <td width=74 valign=top style='width:55.7pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>7baed89</span></p>
  </td>
  <td width=507 valign=top style='width:380.05pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: efi/arm: Revert &quot;Defer
  persistent reservations until after paging_init()&quot;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><span style='color:black'>These patches are required to add
vulnerability features in sysfs.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.15pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=75 valign=top style='width:56.55pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=506 valign=top style='width:379.3pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.3</p>
  </td>
  <td width=75 valign=top style='width:56.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>b6f5d5c</span></p>
  </td>
  <td width=506 valign=top style='width:379.3pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm64: add sysfs
  vulnerability show for meltdown</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.3</p>
  </td>
  <td width=75 valign=top style='width:56.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>be1dbd0</span></p>
  </td>
  <td width=506 valign=top style='width:379.3pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm64: Add sysfs
  vulnerability show for spectre-v1</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>N/A</p>
  </td>
  <td width=75 valign=top style='width:56.55pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>9d345e4</span></p>
  </td>
  <td width=506 valign=top style='width:379.3pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>NOUPSTREAM: VARIANT 2: arm64:
  add vulnerability show for retpoline spectre-v2</span><a name="_msoanchor_5"></a><a
  href="#_msocom_5">[MM5]</a>&nbsp;</p>
  </td>
 </tr>
</table>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><span style='color:black'>This patch is required to fix PCI
ECAM reading for Altra SOC.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=74 valign=top style='width:55.7pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=507 valign=top style='width:380.05pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:.75in;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal>TBD</p>
  </td>
  <td width=74 valign=top style='width:55.7pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>0d8dd94</span></p>
  </td>
  <td width=507 valign=top style='width:380.05pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>drivers/pci: Add ecam quirk for
  Ampere Altra SOC.</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>Crypto</span></b><a
name="_msoanchor_6"></a><a href="#_msocom_6">[MM6]</a>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><span style='color:black'>These patches are required to fix
kernel crashes during LTP testing.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.4pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=75 valign=top style='width:56.5pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=506 valign=top style='width:379.35pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal>5.0</p>
  </td>
  <td width=75 valign=top style='width:56.5pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>2f798e1</span></p>
  </td>
  <td width=506 valign=top style='width:379.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: crypto: authenc - fix
  parsing key with misaligned rta_len</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal>5.4</p>
  </td>
  <td width=75 valign=top style='width:56.5pt;border-top:none;border-left:none;
  border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>a9b2432</span></p>
  </td>
  <td width=506 valign=top style='width:379.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 4.9pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: crypto: user - prevent
  operating on larval algorithms</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal><b><span style='font-size:18.0pt;color:black'>APEI</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='color:black'>&nbsp;These patches are required
to support APEI/RAS features for Ampere Altra.</span></p>

<p class=MsoNormal>&nbsp;</p>

<table class=MsoNormalTable border=1 cellspacing=0 cellpadding=0 width=653
 style='width:489.75pt;margin-left:5.15pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Accepted Kernel</span></p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Hash Tag</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border:solid #ED7D31 1.0pt;
  border-left:none;background:#F79646;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='font-size:10.0pt;color:black'>Subject</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>d2e5e81</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Don't
  wait to serialise with oops messages when panic()ing</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>460f959</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Remove
  silent flag from ghes_read_estatus()</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>a33b383</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Switch
  estatus pool to use vmalloc memory</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>9778f65</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Make
  hest.c manage the estatus memory pool</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>2888525</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Make
  estatus pool allocation a static size</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>9ae38f2</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Don't
  store CPER records physical address in struct ghes</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>ab202ee</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Remove
  spurious GHES_TO_CLEAR check</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>f36998d</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Don't
  update struct ghes' flags in read/clear estatus</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>fb2bfdc</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI:
  Generalise the estatus queue's notify code</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>6c070ab</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Don't
  allow ghes_ack_error() to mask earlier errors</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>2dae32f</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Move
  NOTIFY_SEA between the estatus-queue and NOTIFY_NMI</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>7e0c9ae</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Switch
  NOTIFY_SEA to use the estatus queue</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>f78e808</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: KVM: arm/arm64: Add
  kvm_ras.h to collect kvm specific RAS plumbing</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>ab77d4b</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm64: KVM/mm: Move
  SEA handling behind a single 'claim' interface</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>2ff3da1</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Move
  locking to the notification helper</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>71b03af</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Let the
  notification helper specify the fixmap slot</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>15304bd</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Pass ghes
  and estatus separately to avoid a later copy</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>4c66fd1</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Make GHES
  estatus header validation more user friendly</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>a90df19</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Split
  ghes_read_estatus() to allow a peek at the CPER length</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>de8192e</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Only use
  queued estatus entry during in_nmi_queue_one_entry()</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>073712f</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Use
  separate fixmap pages for arm64 NMI-like notifications</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>f845034</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: mm/memory-failure: Add
  memory_failure_queue_kick()</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>ac5d13a</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Kick the
  memory_failure() queue for synchronous err</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>76f72cb</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: arm64: acpi: Make
  apei_claim_sea() synchronise with APEI's irq work</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>535e7eb</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: firmware: arm_sdei:
  Add ACPI GHES registration helper</span></p>
  </td>
 </tr>
 <tr>
  <td width=72 valign=top style='width:53.9pt;border:solid #ED7D31 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal>5.1</p>
  </td>
  <td width=76 valign=top style='width:57.35pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>e2b0f47</span></p>
  </td>
  <td width=505 valign=top style='width:378.5pt;border-top:none;border-left:
  none;border-bottom:solid #ED7D31 1.0pt;border-right:solid #ED7D31 1.0pt;
  padding:0in 5.4pt 0in 5.15pt'>
  <p class=MsoNormal><span style='color:black'>BACKPORT: ACPI / APEI: Add
  support for the SDEI GHES Notification type</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span style='color:black'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:24.0pt;color:black'>&nbsp;</span></b></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

</div>

</div>

</body>

</html>
