---
layout: post
title: How to export a SonarQube quality profile report?
description: We explain how to create a PDF report of quality profiles and their active rules. 

permalink: how-to-create-sonarqube-report-quality-profiles
spanish: como-exportar-informe-sonarqube-perfiles-calidad


cover: /img/posts/2025-11-12-how-to-create-sonarqube-report-quality-profiles_en.png
---

If you want to **export reports of quality profiles** and their active rules, the **Report Plugin for SonarQube** makes it easy. Since version 2.22, this feature has been available, and in this article, we’ll show you step by step how to take full advantage of it.

<h2>Step 1: Download the Report Plugin for SonarQube</h2>

Check supported versions on the [Report Plugin for SonarQube Server listing](https://marketplace.bitegarden.com/product/bitegardenReport) or [download the free 14-day Server trial](/sonarqube-report-trial-form).

We also recommend checking the installation instructions. You’ll see that completing this step is very simple and quick.

<h2>Step 2: Generate Quality Profile Reports</h2>

Once the installation is complete, you can generate your report of quality profiles and active rules by following these steps:

Access your **SonarQube instance**.

Click on the **More > Rules Reporting** tab. To help you locate it, here’s an example image:

<img width="100%" src="/img/sonarqube-report/sonarqube-report-rules-reporting.png" alt="Rules Reporting Report Plugin for SonarQube Server"> 
<br> <br>

When you access **Rules Reporting**, a window will open where you need to select:

- The **language** for which you want to export active rules.

- The **quality profile** for which you want to generate the report.

In the example above, Java was selected as the language and Sonar way as the quality profile.

<h2>Step 3: Download the Report</h2>

That’s it! Once you’ve selected the parameters, click the **Download** button.

A PDF file will be downloaded that you can read, save, and share. Here’s an example of the first two pages:

<img width="100%" src="/img/sonarqube-report/sonarqube-report-pdf-quality-gates.png" alt="SonarQube Quality Profile PDF Report"> 
<br><br> 

<h3>Video Tutorial of the Process</h3>

If you prefer a **visual guide**, here’s a video showing the complete process to download a PDF report of quality profiles and their active rules:

<iframe width="560" height="315" src="https://www.youtube.com/embed/8VAdF0KFPUM?si=22IERLbfht824cMa" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe> <br>

The **Report Plugin for SonarQube Server** is very useful not only for exporting reports of quality profiles and their active rules but also for understanding the quality status of your code. By following the installation steps, selecting the language and quality profile, and downloading the report, you’ll have all the key information quickly and easily.

This feature allows you to improve traceability, documentation, and control of your development projects, facilitating team communication and ensuring that established quality standards are met.

---
**<span style="color: green">bitegarden</span> team**

_Helping companies to develop better software_
