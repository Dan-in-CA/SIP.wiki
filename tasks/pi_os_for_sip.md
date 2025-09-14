# Installing Raspberry Pi OS for SIP

You will need to have a resent version of Raspberry Pi imager app installed on your computer. A link for imager installation is included at the end of this topic..

Installing SIP requires entering a few commands using a command-line interface. A headless configuration is a simple solution and is recommended. These instructions demonstrate a recommended Raspberry Pi OS installation for use with SIP. It includes some important configuration settings that will help make SIP setup quick and easy.

1.  Insert the SD card into a card reader connected to your computer.

2.  Open the Raspberry Pi Imager app answering **Yes** in the User Account Control window that may appear on a Windows computer.

    ![](./images/imager_196/imager-196-01.png)

3.  Click the **Choose Device** button.

    ![](./images/imager_196/imager-196-01-device.png)

4.  Click the device that matches your Raspberry Pi.

    ![](./images/imager_196/imager-196-02.png)

5.  Click the **Choose OS** button.

    ![](./images/imager_196/imager-196-01-OS.png)

6.  Select **Raspberry Pi OS \(other\)**.

    ![](./images/imager_196/imager-196-01-OS-other.png)

7.  Select **Raspberry Pi OS Lite \(32 Bit\)**.

    The Lite version will use less space on the SD card and is quicker to install and upgrade. You can optionally select the 64 bit version if your Pi supports it although SIP will run just fine with 32 bits.

    ![](./images/imager_196/imager-196-04.png)

8.  Click the **CHOOSE STORAGE** button.

    ![](./images/imager_196/imager-196-01-storage.png)

9.  Select the device representing your SD card.

    ![](./images/imager_196/imager-196-05.png)

10. Click the **Next** button at the lower right corner.

    ![](./images/imager_196/imager-196-01-next.png)

11. Select the **Set hostname** check box.s

    For improved security replace the default hostname with something that describes your set up.

    ![](./images/imager_196/imager-196-customize-1.png)

12. Select **Set username and password** and enter a **Username** replacing the default name with something unique you will remember and add a **passphrase**.

    Replacing the default username will help improve the security of your SIP installation. For some good advice on creating a secure passphrase see the **Electronic Frontier Foundation** web site linked at the end of this topic.

13. Optional: Select **Configure wireless LAN** and fill in the required fields if you plan to access SIP over WiFi.

14. Enable **Set Locale settings** and verify or change the default information.

    This setting is important for proper operation of SIP.

15. Click **Services** at the top of the dialog and select **Enable SSH**..

    ![](./images/imager_196/imager-196-services-1.png)

16. Click the **SAVE**button when your settings are complete.

17. Click **Yes** to apply your settings.

    ![](./images/imager_196/imager-196-apply-settings.png)

18. Click the **YES** button to begin installing the OS onto your SD card.

    After the write and verify operations are complete, you can remove the SD card from your computer and move it to the Raspberry Pi.

    ![](./images/imager_196/imager-196-write.png)


**Related information**  


[Raspberry Pi Imager](https://www.raspberrypi.com/software/)  
[Electronic Frontier Foundation Secure passphrases](https://www.eff.org/dice)  
[SSH Access](ssh_access)    
[Step-by-step installation](install_steps)  
[Home](Home)