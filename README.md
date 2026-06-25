# Understanding-the-Metasploit-Framework-and-setting-up-Metasploitable-2
## Getting to know the basics of Metasploit-Framework and setting up Metasploitable 2. Metasploitable 2 will act as a vulnerable system that I will try to exploit and take advantage of.

# Metasploitable2
## Metasploitable2 is a deliberate vunerable system, used by penetration testers to test out their skills, perform exploits on a virtual target machine using the Metasploit Framework.

1. ### Download Metasploitable2 from Rapid7
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot_2026-06-25_18_55_58.png)

2. ### Unzip the folder
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20180518.png)

3. ### Go to virtualbox and click new to add the new virtual machine (Metasploitable2)
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20180916.png)
   
   ### Name it Metasploitable2
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20182606.png)

   ### Select the installer image
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20181039.png)

4. ### Name it Metasploitable2, allocate memory RAM 1024 MB, 1 CPU
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20182835.png)

5. ### Click finish

   ### The Metasploitable2 machine is now running
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20185433.png)

   ### Power off the machine
   ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot%202026-06-25%20182932.png)
   
   

# Metasploit-Framework
## Metasploit is a powerful framework that allows pentesters and hackers to look for loopholes in systems, ways to try to enter the system, and once entered allow them to perform remote code execution (RCE), where they can take screenshots, delete files, download files, create folders, upload files without being noticed using the meterpreter. It consists of well known payloads and exploits for services and operating systems' versions that may be outdated.

1. ### Always run nmap to see the services running, ports and their versions. This is the first step to do, it helps us gather enough information about a system.
  ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot_2026-06-26_01_16_03.png)

2. ### Open the Metasploit console "sudo msfconsole" or "msfconsole" if already in the root.
  ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot_2026-06-26_01_12_47.png)

3. ### After nmap, search one of the service versions in metasploit. Example "search vsftpd"
  ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot_2026-06-26_01_16_27.png)

4. ### Metasploit will then show you the available payloads you can use. You just have to select one.
  ![alt](https://github.com/HLAKO2015/Images/blob/main/Screenshot_2026-06-25_18_56_53.png)

   ### Once an payloads is successful, meaning that now you have access to the Shell and you can now perform the Remote Code Execution (RCE), you will now be in the meterpreter. Meterpreter is powerful tool that we can use to exploit the system. We can take screenshots, capture keystrokes, record, download, uploads, delete files.

   ### The interesting thing about this is that, it can go unnoticed because whatever action we do, it doesn't write to the disk.
