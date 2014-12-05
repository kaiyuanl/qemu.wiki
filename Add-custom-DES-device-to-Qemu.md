<center>
<h1>Emulation of DES Encryption Device in Qemu</h1>
<i>
Kaiyuan Liang<br/>
VLSI Lab of Design and Application<br/>
Tianjin University
</i>
</center>

#Overview
This document originates from course SoC Design (S216GE19) instructed by Prof. Wei Guo. As a homework, we need to try to add an encryption device to a board with PowerPC chip so that embedded software program can utilize this device we add to encrypt/decrypt. 

The encryption device will be implemented with DES (**D**ata **E**ncryption **S**tandard) algorithm. In order to make necessary preparation for next research project, the emulator/virtualizer we choose is Qemu. 

This document covers following topics:

- We will have a look at what are PowerPC, Qemu, and DES, and how to utilize them. Then we will run a DES software program within Qemu to have big picture of Qemu and DES.

- Hardware design of DES device and how it works.

- Have a try to add our custom DES device to Qemu, and write a bare-metal program to verify its functions. 


#Introduction to PowerPC, Qemu, and DES
##About PowerPC
>*PowerPC (an acronym for Performance Optimization With Enhanced RISC – Performance Computing, sometimes abbreviated as PPC) is a RISC instruction set architecture created by the 1991 Apple–IBM–Motorola alliance, known as AIM.*

>*---Wikipedia*

The reason we choose PowerPC architecture is to make necessary preparation for next research project.

##About Qemu
>*QEMU is a generic and open source machine emulator and virtualizer.*

>*When used as a machine emulator, QEMU can run OSes and programs made for one machine (e.g. an ARM board) on a different machine (e.g. your own PC). By using dynamic translation, it achieves very good performance.*
>
>*---Qemu official site*

Qemu provides user mode virtualization and system virtualization. If you have installed Qemu for PowerPC on your machine, to list items under Qemu's installed directory, you can see

    bash$ ls /usr/local/bin
    qemu-ga  qemu-img  qemu-io  qemu-nbd  qemu-ppc qemu-system-ppc

**qemu-ppc** provides process virtualization and can only emulate single CPU without memory, bus, and other peripherals. It can be used to execute local executable binary compiled for other target architecture, in our case, PowerPC.

**qemu-system-ppc** provides system virtualization. You can use it to emulate full system like PC, Mac, and various embedded system containing CPU, memory, bus, and any other devices you want to add.

##About DES
>*The Data Encryption Standard was once a predominant symmetric-key algorithm for the encryption of electronic data.*

>*---Wikipedia*

The detail of DES algorithm is not our key point. I found out an [open source implementation](https://github.com/tarequeh/DES) of DES algorithm to understand how DES works. Further, we will emulate our DES device using this implementation.

Download source code and compile

    bash$ git clone git@github.com:tarequeh/DES.git
    bash$ ls
    des.c  des.h  run_des.c
    bash$ gcc -O3 des.c run_des.c -o run_des.o   

Say we want to encrypt/decrypt a file named /home/user/sample.txt

- Generate a keyfile using

        run_des.o -g /tmp/keyfile.key

- Encrypt sample.txt using

        run_des.o -e /tmp/keyfile.key /home/user/sample.txt /home/user/sample.enc

- Decrypt sample.txt using

        run_des.o -d /tmp/keyfile.key /home/user/sample.enc /home/user/sample_decrypted.txt



##Demonstrating DES program on  Qemu

###Installing cross compiler
Extract eldk tarball to directory `/opt`.  Then to source script `environment-setup-ppc4xx-linux` to set environment variables.

    bash$ sudo source /opt/eldk-5.1/powerpc-4xx/environment-setup-ppc4xx-linux 

You also should copy loader ld.so.1 to /lib

    bash$ sudo cp /opt/eldk-5.1/powerpc-4xx/sysroots/ppc-405-linux/lib/ld.so.1 /lib

###Compiling DES program by cross compiler
In same terminal session, change to directory DES source code located. Compiling code using cross compiler

    bash$ powerpc-linux-gcc -static -Wa, -m405 des.h des.c run_des.c -o run_des.o

Here you will get an executable binary file `run_des.o` that compiled for PowerPC 405 architecture.

###Running program using qemu-ppc

    bash$ qemu-ppc -cpu 7400 run_des.o -g ./keyfile.key

It will generate key file like you do it in preview section **About DES**, except this process is done by emulated PowerPC CPU rather than real x86 CPU in your PC.

**NOTE** If you set option `-cpu` to m405, run_des.o will crash down for reason I don't know why. It needs investigation.

#DES device design

##Registers
- **KEY_ADDR** stores the beginning address of chars memory area that generated key will locate.

- **IN_ADDR** stores the beginning address of chars memory area that input string locates.

- **OUT_ADDR** stores the beginning address of chars memory area that output string will be located.

- **MODE** is used to control process and show status of DES device. There are four modes, 
	- **GENERATEKEY\_MODE** 
	- **ENCRYPTION\_MODE**
	- **DECRYPTION\_MODE**
	- **DONE\_MODE**

##Operations

###Generating key

If `MODE` register is set to **GENERATEKEY\_MODE**, DES device will start to generate key string and put it to the memory area `KEY_ADDR` points to. After all is done, MODE will be set to **DONE\_MODE**.

###Encryption

If `MODE` register is set to **ENCRYPTION_MODE**, DES device will read key string and input string from memory areas `KEY_ADDR` and `IN_ADDR` point to respectively and start encryption. After all is done, MODE will be set to **DONE\_MODE**.

###Decryption

If `MODE` register is set to **DECRYPTION_MODE**, DES device will read key string and input string from memory areas `KEY_ADDR` and `IN_ADDR` point to respectively and start decryption. After all is done, MODE will be set to **DONE\_MODE**. Steps are same as Encryption.

#Adding DES device in Qemu

##Registers address offset

In order to add custom device, firstly, you must to define a struct type that will be used to represent DES device like this:

	typedef struct SoCDESState{
	    SysBusDevice parent_obj;
	    MemoryRegion mmio;
	    QEMUBH *bh;
	    qemu_irq irq;
	    
	    uint32_t reg_key_addr;
	    uint32_t reg_in_addr;
	    uint32_t reg_out_addr;
	    uint32_t reg_mode;
	}SoCDESState;

First four member variables provide basic infrastructures that will be invoked by Qemu qdev framework.

Last four member variables `reg_*` are our key point. They are registers that will be read and written by software programs. All of them have 32 bit.

Next, you need to allocate the orders and size of registers in address space assigned to DES device.

	static const VMStateDescription vmstate_soc_des = {
	    .name = "soc-des",
	    .version_id = 0,
	    .minimum_version_id = 0,
	    .fields = (VMStateField[]) {
	        VMSTATE_UINT32(reg_key_addr, SoCDESState),
	        VMSTATE_UINT32(reg_in_addr, SoCDESState),
	        VMSTATE_UINT32(reg_out_addr, SoCDESState),
	        VMSTATE_UINT32(reg_mode, SoCDESState),        
	        VMSTATE_END_OF_LIST()
	    }
	};

Registers listed in array VMStateField[] will be allocated orderly from 0x0. That means `reg_key_addr` register of SoCDESState will start from 0x0 and occupies 4 bytes, then next register, `reg_in_addr` starts from 0x4 and occupies 4 bytes too.

All registers' address offset look like this:

![img](https://github.com/kaiyuanl/misc/blob/master/offset.png "Address Offset of Registers"	)

So following macros list the offset of registers.

	#define REG_KEY_ADDR_OFFSET 0x0000
	#define REG_IN_ADDR_OFFSET 0x0004
	#define REG_OUT_ADDR_OFFSET 0x0008
	#define REG_MODE_OFFSET 0x000C


##Reading registers

DES device will be controlled by reading and writing registers. Qemu provides a mechanism that if software programs try to read/write access the address space that allocated to a device, corresponding read/write function of device will be automatically called.

For reading operation, we should define function following function signature provided by Qemu.

    uint64_t foo(void* opaque, hwaddr, unsigned size)

- `opaque` void pointer will point to struct of device accessed.

- `offset` indicates the location programs try to read access.

- `size` indicates data length of program try to read from address space.

We define read function of DES device like this. Explanation inline.


	static uint64_t soc_des_read(void *opaque, hwaddr offset, unsigned size)
	{
        //Cast void pointer to DES struct SoCDESState
        //so that we can get the member variables inside.
	    SoCDESState *s = opaque;
	    uint32_t ret = 0;

        //Identity which register program want to access
        //according offset
	    switch(offset)
	    {
	    case REG_KEY_ADDR_OFFSET:
            //Get value of register inside device.
	        ret = s->reg_key_addr;
	        break;
	    case REG_OUT_ADDR_OFFSET:
	        ret = s->reg_out_addr;
	        break;
	    case REG_MODE_OFFSET:
	        ret = s->reg_mode;
	        break;
	    default:
	        printf("bad offset 0x%x\n", (int)offset);
	    }
        //Software will get value returned.
	    return ret;
	}

##Writing registers

Qemu also provides function signature for writing you should conform.


	static void soc_des_write(void *opaque, hwaddr offset, uint64_t value, unsigned size)
	{
	    SoCDESState *s = opaque;
	    switch(offset)
	    {
	    case REG_KEY_ADDR_OFFSET:
            //Writing value to register.
	        s->reg_key_addr = value;
	        break;
	    case REG_IN_ADDR_OFFSET:
	        s->reg_in_addr = value;
	        break;
	    case REG_OUT_ADDR_OFFSET:
	        s->reg_out_addr = value;
	        break;
	    case REG_MODE_OFFSET:
	        s->reg_mode = value;       
	        switch(s->reg_mode)
	        {
	        case GENERATEKEY_MODE:         
                //Do something about generating key.
	            break;
	        case ENCRYPTION_MODE:
	            //Do something about encryption.
                break;
	        case DECRYPTION_MODE:
                //Do something about decryption.
	            break;
	        }
	        break;
	    default:
	        printf("bad offset 0x%x\n", (int)offset);
	    }

        //Set MODE register to DONE_MODE. 
        //Software programs will know operations have finished.
	    s->reg_mode = DONE_MODE;
	}

After defining and stating read and write functions, we should pass our functions to Qemu so that Qemu knows which function should be invoked when any access occurs. Qemu achieve it by a struct:


	static const MemoryRegionOps soc_des_ops = {
	    .read = soc_des_read,
	    .write = soc_des_write,
	    .endianness = DEVICE_NATIVE_ENDIAN,
	    .valid = {
	        .min_access_size = 4,
	        .max_access_size = 4
	    }
	};

This `MemoryRegionOps` type variable `soc_des_ops` will be passed to Qemu later. Member variables `.read` and `.write` point to corresponding read and write functions we define.

You also need to define functions about initialization, realization, and destroy of device, then pass them to relevant structs, common functions, and macro.

The implementation of DES algorithm in C, I used and add them from open source implementation I said in previous section **About DES**.

Full code file, you can check out from  section **Conclusion**

##Configuration

Our soc_des.c file, defining DES device, will be put in `hw/misc`. So We need modify configure file `hw/misc/Makefile.objs` to make our DES device available to Qemu.

Add following item to `Makefile.objs`
<pre>
common-obj-$(CONFIG_XILINX) += soc_des.o
</pre>

##Attaching DES device to board

After adding C file and modifying configure file, DES device is available to Qemu. Next step we should do is picking it up and attaching it to an embedded system board.

We select virtex-ml507 to test DES device. Its source code is `hw/misc/ppc/virtex_ml507.c`. 

From code, we can see that many other devices exist on this board and are attached to system bus. We find an address `0x83c02000` that doesn't cover other devices, and allocate to DES device as base address. 

![img](https://github.com/kaiyuanl/misc/blob/master/addrmap.png "Bus address space")

Then we initialize DES device and attach it to bus at `0x83c02000`.

    #define DES_BASEADDR        0x83c02000
    ...
	static void virtex_init(MachineState *machine)
	{
	    ...
	    dev = qdev_create(NULL, "soc-des");
	    qdev_init_nofail(dev);
	    sysbus_mmio_map(SYS_BUS_DEVICE(dev), 0, DES_BASEADDR);
	    sysbus_connect_irq(SYS_BUS_DEVICE(dev), 0, cpu_irq[0]);
	    ...
	}


Finally, compiling and installing Qemu with our change.

    bash$ sudo make CFLAGS="-Wno-error"
    bash$ sudo make install

Option `-Wno-error` will suppress Warnings. These warnings come from casting unsigned int pointer to char pointer. You can ignore them.

#Verification

Now, we will write a little program to verify the feature of DES device. Something we should know is this program is a bare-metal program without supports from OS or C standard library. No <stdio.h>, no printf. So we have to build program by ourselves.

Verification program is generated from 

    bash$ ls demo/des_demo
    des_demo.c  Makefile  startup.S  test.ld 

About details of .S assembly file, .ld linker script file, please reference this [post](http://www.opensourceforu.com/2011/07/qemu-for-embedded-systems-development-part-2/, "Using QEMU for Embedded Systems Development, Part 2").

We will put our focus on how to utilize DES device to encrypt/decrypt in C programs. Explanation inline.
    
<pre>
#define UART16550_BASEADDR  0x83e01003
#define DES_BASEADDR 0x83c02000
#define ENCRYPTION_MODE 1
#define DECRYPTION_MODE 0
#define GENERATEKEY_MODE 2
#define DONE_MODE 3
#define REG_KEY_ADDR_OFFSET 0x0000
#define REG_IN_ADDR_OFFSET 0x0004
#define REG_OUT_ADDR_OFFSET 0x0008
#define REG_MODE_OFFSET 0x000C
#define OUT_SIZE_MAX 100

volatile unsigned int * const UART0DR = (unsigned int *) UART16550_BASEADDR;

//Since no C standard lib, no printf() function to print info.
//Fortunately, Qemu can redirect output that send to serial port device like UART, to terminal.
//We can simply send info we want to print to address of UART, which we can
//find from hw/ppc/virtex_ml507.c. it is 0x83e01003.
void print_uart0(volatile char *s)
{
    while(*s != '\0') 
    {
        *UART0DR = (unsigned int)(*s);
        s++;
    }
}

void main()
{

    //Pointers that point to address of registers respectively.
    volatile unsigned int* reg_key_addr 
        = (volatile unsigned int*)(DES_BASEADDR + REG_KEY_ADDR_OFFSET);

    volatile unsigned int* reg_in_addr 
        = (volatile unsigned int*)(DES_BASEADDR + REG_IN_ADDR_OFFSET);

    volatile unsigned int* reg_out_addr 
        = (volatile unsigned int*)(DES_BASEADDR + REG_OUT_ADDR_OFFSET);

    volatile unsigned int* reg_mode 
        = (volatile unsigned int*)(DES_BASEADDR + REG_MODE_OFFSET);
    
    unsigned char key[9];
    unsigned char* plain = "hello, world";
    unsigned char cipher[OUT_SIZE_MAX];
    unsigned char decrypted[OUT_SIZE_MAX];
    unsigned char* pstr;

    print_uart0("hello, des\n");
    print_uart0("plain text is ");
    print_uart0(plain);
    print_uart0("\n");


    /*Generate key*/
    print_uart0("start generating key\n");
    
    //Assigning start address of key string to KEY_ADDR register.
    *reg_key_addr = key;
    *reg_mode = GENERATEKEY_MODE;

    //Polling if operation finish by check MODE register's value.
    while(*reg_mode != DONE_MODE ) {}
    pstr = (unsigned char*)(*reg_key_addr);
    print_uart0("key is ");
    print_uart0(pstr);
    print_uart0("\n");

    /*Encryption*/
    print_uart0("start encrypting\n");
    *reg_in_addr = plain;
    *reg_out_addr = cipher;
    *reg_mode = ENCRYPTION_MODE;
    while(*reg_mode != DONE_MODE) {}
    pstr = (unsigned char*)(*reg_out_addr);
    print_uart0("cipher text is ");
    print_uart0(pstr);
    print_uart0("\n");
    
    /*Decryption*/
    print_uart0("start decryption\n");
    *reg_in_addr = cipher;
    *reg_out_addr = decrypted;
    *reg_mode = DECRYPTION_MODE;
    while(*reg_mode != DONE_MODE) {}
    pstr = (unsigned char*)(*reg_out_addr);
    print_uart0("decrypted text is ");
    print_uart0(pstr);
    print_uart0("\n");
}
</pre>

Before compiling program, to remember source `/opt/eldk-5.1/powerpc-4xx/environment-setup-ppc4xx-linux` so that make will use cross compiler for PowerPC `powerpc-linux-gcc` rather than local `gcc` for x86. Then typing `make` to compile verification program, then you will get a file `des_demo.elf`. This is an executable for PowerPC architecture.

Now we run this program on virtex-ml507 board emulating by Qemu.

    bash$ qemu-system-ppc -M virtex-ml507 -nographic -kernel des_demo.elf

Result:

![img](https://github.com/kaiyuanl/misc/blob/master/demo_result.png)

#Conclusion

I forked a new branch from Qemu official branch, and I submitted all code changes to this [branch](https://github.com/kaiyuanl/qemu).

Code changes list:

- hw/misc/soc_des.c
- hw/misc/Makefile.objs
- hw/ppc/virtex_ml507.c
- demo/des_demo/\*.*

The device management mechanism of Qemu is more complicated than we cover in this document. Discovering Qemu deeply need code reviewing and investigation in future.
Hope this document will be helpful to anyone.


#References

- [DES in C](https://github.com/tarequeh/DES)
- [A DES Online Demo](http://dhost.info/pasjagor/des/start.php?id=0)
- [Qemu Official Site](http://wiki.qemu.org/Main_Page)
- [Qemu Manual](http://en.wikibooks.org/wiki/QEMU)
- [Qemu Source Code](http://git.qemu.org/?p=qemu.git;a=tree)
- [How to Create A Custom PCI Device in Qemu](http://ilevex.eu/post/88944209761/how-to-create-a-custom-pci-device-in-qemu)
- Using QEMU for Embedded Systems Development
	- [Part 1](http://www.opensourceforu.com/2011/06/qemu-for-embedded-systems-development-part-1/)
	- [Part 2](http://www.opensourceforu.com/2011/07/qemu-for-embedded-systems-development-part-2/)
- [Our Qemu Branch](https://github.com/kaiyuanl/qemu)