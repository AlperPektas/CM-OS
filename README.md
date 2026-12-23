
CM-OS, matematik ve mantık tabanlı CM programlama diliyle işletilen; 
bellek aralıklandırma ve bölgeler arası paslaşma (>-< birleştirme, L/J merkez aktarımları, 3-2-3 kılavuz akışı), 
1024x768 VESA döşemeli pencere arayüzü, "kullanici"@cm> kabuğu ve cme metin düzenleyicisine 
sahip bare-metal projedir **bitmiş bir şey yok ve olmayacak. Sadece deneme ve anlama.**


gcc -O2 cm_boot.c -o cm_boot && ./cm_boot cm_os.bin
qemu-system-i386 -drive format=raw,file=cm_os.bin
