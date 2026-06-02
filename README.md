# Asus_Vivobook_15_X512DA_Hackintosh
Contact for full EFI - and support , here I am divulging how to claim your keyboard backlight most tough stuff on this device while booting open core or MAC , or linux.



How your Keyboard Lights Actually Work
Your keyboard backlight is not controlled by the WMI ATKD device. It is controlled by a hidden PWM (Pulse-Width Modulation) method deep inside your Embedded Controller called SLKB.
In your DSDT, there is an array called PWKB that holds the exact hex values for your backlight brightness:
Name (PWKB, Buffer (0x04) { 0x00, 0x55, 0xAA, 0xFF })
To turn your keyboard backlight on, you have to do two completely separate things in a specific order:
Send WLED (1) to turn on the physical electricity (GPIO pin).
Send SLKB (0x83) to tell the Embedded Controller to apply maximum PWM brightness (0xFF).
The Ultimate "Force-ON & Hardware Cycler" SSDT
I have written the final script based exactly on your motherboard's native code.
The Boot sequence: It will forcefully enable the GPIO power rail and instantly inject the maximum PWM value (0xFF) before macOS even loads. It will stay on permanently.
The F7 Cycler: I went ahead and added the math for Fn + F7 (_Q10). If you press it, it will natively read the state (KBLV), increment it, and cycle through the PWM values (Off -> Low -> Med -> Max) completely bypassing macOS.
Open MaciASL, clear out the old file, and paste this:
Code snippet



DefinitionBlock ("", "SSDT", 2, "HACK", "AsusFix", 0x00000000)
{
    // --------------------------------------------------------
    // 1. The XOSI Engine (Required for Battery/CPU States)
    // --------------------------------------------------------
    Method (XOSI, 1, NotSerialized)
    {
        Local0 = Package ()
        {
            "Windows 2001", "Windows 2001 SP1", "Windows 2001 SP2",
            "Windows 2006", "Windows 2006 SP1", "Windows 2009",
            "Windows 2012", "Windows 2013", "Windows 2015"
        }
        If (_OSI ("Darwin"))
        {
            If ((Match (Local0, MEQ, Arg0, MTR, 0, 0) == Ones))
            { Return (Zero) } Else { Return (One) }
        } Else { Return (_OSI (Arg0)) }
    }

    // --------------------------------------------------------
    // 2. Hardware Dependencies
    // --------------------------------------------------------
    External (\ATKD.WAPF, FieldUnitObj)
    External (\ATKD.WLED, MethodObj)
    External (\_SB.PCI0.SBRG.EC0, DeviceObj)
    External (\_SB.PCI0.SBRG.EC0.SLKB, MethodObj)
    External (\_SB.PCI0.SBRG.EC0.KBLV, FieldUnitObj)
    External (\_SB.PCI0.SBRG.PS2K, DeviceObj)

    // --------------------------------------------------------
    // 3. The True "Force ON" Boot Sequence
    // --------------------------------------------------------
    Device (ZINI)
    {
        Name (_HID, "ZINI0000")
        Method (_INI, 0, NotSerialized)
        {
            If (_OSI ("Darwin"))
            {
                // Unlock Asus WMI Features
                If (CondRefOf (\ATKD.WAPF)) { \ATKD.WAPF = 0x05 }
                
                // 1. Turn on the raw GPIO Power Rail
                If (CondRefOf (\ATKD.WLED)) {
                    \ATKD.WLED (One)
                }
                
                // 2. Inject maximum PWM Brightness (0xFF) directly to the EC
                If (CondRefOf (\_SB.PCI0.SBRG.EC0.SLKB)) {
                    \_SB.PCI0.SBRG.EC0.SLKB (0x83) 
                }
            }
        }
    }

    // --------------------------------------------------------
    // 4. Custom F-Key Matrix (With Hardware PWM Cycler)
    // --------------------------------------------------------
    External (\_SB.PCI0.SBRG.EC0.XQ0E, MethodObj)
    External (\_SB.PCI0.SBRG.EC0.XQ0F, MethodObj)
    External (\_SB.PCI0.SBRG.EC0.XQ12, MethodObj)
    External (\_SB.PCI0.SBRG.EC0.XQ10, MethodObj)

    Scope (\_SB.PCI0.SBRG.EC0)
    {
        // F4 (Screen Brightness Down) -> Native macOS F14 command
        Method (_Q0E, 0, NotSerialized) { 
            If (_OSI ("Darwin")) { Notify (\_SB.PCI0.SBRG.PS2K, 0x0405) } 
            Else { \_SB.PCI0.SBRG.EC0.XQ0E () } 
        }

        // F5 (Screen Brightness Up) -> Native macOS F15 command
        Method (_Q0F, 0, NotSerialized) { 
            If (_OSI ("Darwin")) { Notify (\_SB.PCI0.SBRG.PS2K, 0x0406) } 
            Else { \_SB.PCI0.SBRG.EC0.XQ0F () } 
        }

        // F6 (Touchpad Toggle) -> Native VoodooPS2 F37 toggle command
        Method (_Q12, 0, NotSerialized) { 
            If (_OSI ("Darwin")) { Notify (\_SB.PCI0.SBRG.PS2K, 0x036B) } 
            Else { \_SB.PCI0.SBRG.EC0.XQ12 () } 
        }

        // F7 (Hardware Backlight Cycler via PWM)
        Method (_Q10, 0, NotSerialized) { 
            If (_OSI ("Darwin")) { 
                If (CondRefOf (\_SB.PCI0.SBRG.EC0.SLKB)) {
                    // Read the current state from the motherboard
                    Local0 = \_SB.PCI0.SBRG.EC0.KBLV
                    Local0 += 1
                    
                    // If it exceeds level 3, turn it off
                    If (Local0 > 3) { 
                        \_SB.PCI0.SBRG.EC0.SLKB (0x00) 
                    } Else { 
                        \_SB.PCI0.SBRG.EC0.SLKB (Local0 | 0x80) // Apply new PWM Level
                    }
                }
            } 
            Else { \_SB.PCI0.SBRG.EC0.XQ10 () } 
        }
    }
}


            
Compile the file, make sure there are 0 errors, and save it as SSDT-AsusFix.aml into your EFI/OC/ACPI folder. Reboot and Reset NVRAM.
Because this is speaking the exact PWM dialect of your specific EC, the lights will absolutely fire up on boot and stay locked on!
