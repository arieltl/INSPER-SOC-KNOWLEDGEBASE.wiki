# HPS IO
O objetivo deste tutorial e instalar o python com build root e rodar no HPS um webserver led que permita controlar O led e ler o estado do switch conectamos ao HPS.


## 1. Instalar python

Primeiramente entre no menuconfig do buildroot.

Em Target Packages -> Interpreter Languages and Scripting: Selecione python3.

Em Target Packages -> Interpreter Languages and Scripting -> python3 -> External python modules: Selecione python-flask


em seguida foram criado dois programas em C baseados no exemplo hps_blinkled:

```c
#include "hwlib.h"
#include "socal/alt_gpio.h"
#include "socal/hps.h"
#include "socal/socal.h"
#include <fcntl.h>
#include <stdio.h>
#include <sys/mman.h>
#include <unistd.h>

#define HW_REGS_BASE (ALT_STM_OFST)
#define HW_REGS_SPAN (0x04000000)
#define HW_REGS_MASK (HW_REGS_SPAN - 1)

#define USER_IO_DIR (0x01000000)
#define BIT_LED (0x01000000)
#define BUTTON_MASK (0x02000000)

int main(int argc, char** argv)
{

    void* virtual_base;
    int fd;
    uint32_t scan_input;
    int i;

    // check if one arugment is passed and it should ]
    // be either on or off]

    if (argc != 2) {
        printf("Usage: %s <on|off>\n", argv[0]);
        return 1;
    }

    // map the address space for the LED registers into user space so we can interact with them.
    // we'll actually map in the entire CSR span of the HPS since we want to access various registers within that span
    if ((fd = open("/dev/mem", (O_RDWR | O_SYNC))) == -1) {
        printf("ERROR: could not open \"/dev/mem\"...\n");
        return (1);
    }

    virtual_base = mmap(NULL, HW_REGS_SPAN, (PROT_READ | PROT_WRITE), MAP_SHARED, fd, HW_REGS_BASE);

    if (virtual_base == MAP_FAILED) {
        printf("ERROR: mmap() failed...\n");
        close(fd);
        return (1);
    }
    // initialize the pio controller
    // led: set the direction of the HPS GPIO1 bits attached to LEDs to output
    alt_setbits_word((virtual_base + ((uint32_t)(ALT_GPIO1_SWPORTA_DDR_ADDR) & (uint32_t)(HW_REGS_MASK))), USER_IO_DIR);
    for (i = 0; i < 2; i++)

        if (strcmp(argv[1], "on") == 0) {
            alt_setbits_word((virtual_base + ((uint32_t)(ALT_GPIO1_SWPORTA_DR_ADDR) & (uint32_t)(HW_REGS_MASK))), BIT_LED);

            printf("Turning on the LED\n");
        } else if (strcmp(argv[1], "off") == 0) {
            printf("Turning off the LED\n");
            alt_clrbits_word((virtual_base + ((uint32_t)(ALT_GPIO1_SWPORTA_DR_ADDR) & (uint32_t)(HW_REGS_MASK))), BIT_LED);

        } else {
            printf("Usage: %s <on|off>\n", argv[0]);
            return 1;
        }
    //

    // clean up our memory mapping and exit
    if (munmap(virtual_base, HW_REGS_SPAN) != 0) {
        printf("ERROR: munmap() failed...\n");
        close(fd);
        return (1);
    }
    close(fd);
    return (0);
}
```

Este primeiro recebe on ou off com argumento e liga ou desliga o LED.


```c
#include <stdio.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/mman.h>
#include "hwlib.h"
#include "socal/socal.h"
#include "socal/hps.h"
#include "socal/alt_gpio.h"

#define HW_REGS_BASE ( ALT_STM_OFST )
#define HW_REGS_SPAN ( 0x04000000 )
#define HW_REGS_MASK ( HW_REGS_SPAN - 1 )

#define USER_IO_DIR     (0x01000000)
#define BIT_LED         (0x01000000)
#define BUTTON_MASK     (0x02000000)

int main(int argc, char **argv) {

	void *virtual_base;
	int fd;
	uint32_t  scan_input;
	int i;		
	// map the address space for the LED registers into user space so we can interact with them.
	// we'll actually map in the entire CSR span of the HPS since we want to access various registers within that span
	if( ( fd = open( "/dev/mem", ( O_RDWR | O_SYNC ) ) ) == -1 ) {
		return( 1 );
	}

	virtual_base = mmap( NULL, HW_REGS_SPAN, ( PROT_READ | PROT_WRITE ), MAP_SHARED, fd, HW_REGS_BASE );
	
	if( virtual_base == MAP_FAILED ) {
		close( fd );
		return( 1 );
	}
	// initialize the pio controller
	// led: set the direction of the HPS GPIO1 bits attached to LEDs to output
	alt_setbits_word( ( virtual_base + ( ( uint32_t )( ALT_GPIO1_SWPORTA_DDR_ADDR ) & ( uint32_t )( HW_REGS_MASK ) ) ), USER_IO_DIR );

		scan_input = alt_read_word( ( virtual_base + ( ( uint32_t )(  ALT_GPIO1_EXT_PORTA_ADDR ) & ( uint32_t )( HW_REGS_MASK ) ) ) );		
		//usleep(1000*1000);		
		if(~scan_input&BUTTON_MASK)
			printf("1");
		else
			printf("0");
	// clean up our memory mapping and exit
	if( munmap( virtual_base, HW_REGS_SPAN ) != 0 ) {
		printf( "ERROR: munmap() failed...\n" );
		close( fd );
		return( 1 );
	}	
	close( fd );
	return( 0 );
}
```
Este segundo le o estado do switch e escreve no stdout "1" se o botao estiver pressionado e "0" se não estiver. 

Em seguida foi feito um código python com webserver flask que serve uma webpage que executa os binarios do programa c.

Siga o tutorial de scripts build root em seguida altere o script S41static para 
```bash
#!/bin/sh

case "$1" in
  start)
        start
        ifconfig eth0 up
        ifconfig eth0 169.254.0.13 netmask 255.255.0.0 up
        
        # Change to /root and start the Flask server
        cd /root
        python3 main.py &  # Run in the background
        echo "Flask server started with working directory /root"
        ;;
  stop)
        stop
        # Stop the Flask server
        pkill -f "python3 main.py"
        echo "Flask server stopped"
        ;;
  restart|reload)
        $0 stop
        $0 start
        ;;
  *)
        echo "Usage: $0 {start|stop|restart}"
        exit 1
esac
```

Em seguida adiciona o arquivo python e os binarios compilados dos programas c no diretorio overlay/root/


Compile o File System e copie para o SD card. Agora o servidor python deve iniciar automaticamente durante o boot do HPS. Conecta a porta ethernet da FPGA no seu computador, abra seu navegador e acesse: 
http://169.254.0.13:5000/