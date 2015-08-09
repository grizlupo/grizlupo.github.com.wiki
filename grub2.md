grub에 관심을 가지는 것은 usb에 grub을 담아서 시스템 설치나 복구에 사용하려는 것이다. 그 중에서도 iso를 따로 가공하지 않고, 그대로 부팅시키는 것이 필요하다.

주로 사용하는 환경이 윈도우즈다 보니, grub도 윈도우즈에서 사용할 수 있는 것을 찾게 된다. [grub4dos](http://sourceforge.net/projects/grub4dos/)가 대표적인데 옛 grub 기반이라 이제는 별로다. 그에 비해 [grub2win](http://sourceforge.net/projects/grub2win/)은 grub2 기반이다. 근데 이게 윈도우즈의 부트매니저 아래에 두는 방식이다. 어차피 윈도우즈 환경이니까 방식 자체는 나쁘지 않은데, 포함된 설치 프로그램이 C:에 설치하려고 고집한다. 하지만 그렇게 하고 싶지는 않다.

grub2win의 여기저기 기웃거린 결과. 설치 프로그램이 [autoit](https://www.autoitscript.com/site/)으로 만들어졌다는 것을 알게 된다. 그래서 이걸 좀 수정해서 어떻게 해 볼까 했지만 간단하게 고치기에는 내용이 너무 많다. 포함된 설명서도 훑어 봤는데 여기서 오히려 의외의 수확을 얻었다. 윈도우즈의 부트매니저 밑에 놓을 grub2 이미지를 [우분투](http://www.ubuntu.com/desktop) 환경에서 만든다는 것이다. 그러니까 grub2 자체는 윈도우즈에서 다시 컴파일된 것이 아닌 거다. grub2는 우분투에서 준비하고, 윈도우즈에서는 autoit를 이용해 설치만 하는 것이다. 요즘은 vm이 흔해서 우분투 환경을 얻는 것이 그리 어려운 것도 아니니까 도전해볼 만하다.

# core.img 만들기

grub2win이 윈도우즈용의 grub2 이미지를 만드는 스크립트(grub2.bios.make.sh)다.

```shell
allmods=" "
allmods=$allmods" biosdisk"
allmods=$allmods" fat"
allmods=$allmods" ntfs"
allmods=$allmods" part_gpt"
allmods=$allmods" part_msdos"
allmods=$allmods" search"
grub-mkimage --config=./grub2.bios.boot.sh --output=/tmp/g2kernel.img --format=i386-pc --verbose $allmods
cat /usr/lib/grub/i386-pc/lnxboot.img /tmp/g2kernel.img > /tmp/grub2win.boot.bios
rm  /tmp/g2kernel.img
echo
echo
ls -lad  /tmp/grub2win.boot.bios
echo
echo
```

--config에 설정된 파일의 내용이다.

```shell
search -f /grub2/g2bootmgr/grub2win.boot.bios  --set=winaddress
set winpart=($winaddress)
set prefix=$winpart/grub2
set pager=1
```
우선 하려고 하는 것은 이걸 고쳐서 usb의 mbr과 그 이후 섹터에 넣을 grub2의 커널을 만드는 것이다. mbr과 첫 파티션 사이에 보통 1M라는 공간이 비어 있는데 그걸 적극 활용하고 싶은 것이다.

우선은 grub-mkimage다. 커널과 모듈들을 합쳐서 소위 코어 이미지를 만들어 내는 도구다. 나름대로 설명서와 소스 사이를 오가면서 파악해 보면, 커널과 포함할 모듈들을 우선 합친다. 모듈들의 선두에는 모듈 정보라는 것이 포함되고, 모듈과 모듈 사이에는 헤드가 추가된다. 헤드에는 종류와 크기가 기록된다. 이건 압축되도록 할 수 있는데 그걸 처리할 모듈이 다시 앞에 추가된다. 그리고 마지막으로 diskboot.img가 맨 앞에 붙는다.

전체적으로 보면 boot.img가 diskboot.img를 올리고, diskboot.img가 core.img를 올리게 된다. 이렇게 나뉘는 것은 아직 부트매니저가 파일시스템을 이해하지 못하기 때문이다. boot.img에는 diskboot.img가 몇 번째 섹터에 있는지에 대한 정보가 있어야 한다. 기본값은 1이고, 그걸 0x8000번지로 읽고, 그곳으로 분기한다. diskboot.img도 역시 아직 파일시스템을 이해하지 못한다. 그래서 core.img가 어느 섹터에서 시작하고, 몇 섹터에 걸쳐 있는지 미리 알아야 한다. diskboot.img에 기록된 core.img가 시작하는 섹터의 기본값은 2다. 크기는 1이다. grub-mkimage는 이 중에서 크기 정보를 고친다.

core.img를 mbr 바로 뒤쪽에 쭉 놓을 것이기 때문에 기본값을 그대로 사용해도 된다. 대신 boot.img를 mbr에 쓸 때는 파티션표가 상하지 않도록 446바이트만 옮겨야 한다. 이런 일을 하도록 Makefile을 만들었다.

```Makefile
# /dev/sdb 는 1G 짜리 연습용 디스크다.
# grub의 boot.img를 partition table 전까지 복사한다.
# boot.img는 그대로 사용하면
# 바로 다음 섹터(1) 하나를 0x8000에 읽고 그곳으로 점프한다.
# 그 뒤에는 g2core를 붙일 것이다.

GRUB = /usr/lib/grub/i386-pc
DISK = /dev/sdb

all: core

mbr:
	dd if=$(GRUB)/boot.img ibs=1 of=$(DISK) count=446

core: g2core.img

MODS = biosdisk fat ntfs part_gpt part_msdos search
CONFIG = start.sh
CONFIG_NOCOMMENT = $(CONFIG:%.sh=%_nocomment.sh)

$(CONFIG_NOCOMMENT): $(CONFIG)
	# 시작 스크립트는 주석을 인식하지 못하는지
	# #를 알 수 없는 명령으로 에러 처리한다. 그래서
	# 첫문자가 #인 줄을 제거한 파일을 새로 만든다.
	sed -e /^#/d $< > $@

g2core.img: $(CONFIG_NOCOMMENT)
	grub-mkimage --config=$(CONFIG_NOCOMMENT) --output=g2core.img --format=i386-pc --verbose $(MODS)
	#cat $(GRUB)/lnxboot.img g2core.img > g2core.win.img

write: g2core.img
	# 만들어 놓은 core.img를 두번째 섹터부터 차례로 붙인다.
	dd if=g2core.img of=$(DISK) seek=1

clean:
	rm $(CONFIG_NOCOMMENT)
```

그냥은 g2core.img라는 이름의 이미지만 만들어 준다. mbr이나 이미지를 실제 장치에 기록하려면 mbr이나 write를 목표로 적어줘야 한다. 원래의 스크립트에는 lnxboot.img를 다시 앞에 붙여 주는데, 이건 윈도우즈의 부트매니저가 이미지를 메모리에 올려주기 때문에 그것에 대응하기 위한 것으로 보이는데, mbr 이후로 연속적으로 배치하는 방식에서는 필요 없어서 뺐다.

원래의 grub2.bios.boot.sh를 start.sh로 이름을 바꾸고, 약간 고쳤다. 이 부분은 아직 grub의 명령들에 익숙하지 않아서 몇 줄 되지도 않는 것의 의미를 파악하는데 제법 많은 시간이 들었다.
```shell
# 혹시 다른 디바이스에도 GRUB가 있을 수 있으므로
# 다른 것과 구별하도록 .gadget라는 파일을 포함시켰다.
# 찾아진 디바이스는 --set이 있으므로 root에 값이 저장된다.
# 플로피는 제외시킨다.
search --file --set --no-floppy /grub/.gadget
# 추가로 gadget이라는 이름으로도 저장해 둔다. 
set gadget=$root
# 이후 GRUB가 필요한 파일들을 제대로 찾을 수 있도록 prefix를 설정한다.
# 반드시 해야 한다.
set prefix=($root)/grub
# 이후의 모든 출력은 화면단위로 끊어서 출력이 되게 한다.
set pager=1
```

prefix를 반드시 설정해야 한다는 것을 몰랐던 탓에 많은 시행착오가 있었다. 처음에는 아예 이 스크립트를 빼버리고, 알아서 하겠지 했는데 그렇지 않았다. 그리고 search는 찾은 장치이름을 괄호로 감싸지 않는다는 것을 반드시 염두에 두어야 한다. ($root)를 $(root) 정도로 파악하면서 괄호를 빼도 된다고 생각하는 통에 역시 한참을 헤매야 했다.

이런 작업들은 [VirtualBox](https://www.virtualbox.org/)에 [우분투](http://www.ubuntu.com/desktop)를 설치해서 했는데, 1G짜리 하드디스크(/dev/sdb)를 추가로 붙여서 부팅할 때 F12를 눌러 부팅 장치를 선택하는 식으로 테스트했다.

# iso로 부팅하기

검색을 통해 많이 보게 되는 것은 map을 이용하는 방법인데 이건 옛 grub에서 사용하는 것이라 먹히지 않는다. grub2에는 아예 map이 없다. 에러다. 다음으로 linux16에 memdisk를 사용하는 방법인데 freedos iso를 이 방법을 통해 부팅시키기 위해 이렇게 작성했다. 제대로 부팅을 한다.

```grub2
menuentry "freedos 1.1" {
	set root=$gadget
	set isodir=($gadget)/grub/iso
	linux16 $isodir/memdisk iso
	initrd16 $isodir/fd11src.iso
}
```

처음에 memdisk를 memdisk.mod와 같은 것으로 보았는데 아니었다. memdisk는 syslinux 프로젝트 일부다. 하지만 고민할 필요는 없다. 이것도 우분투에 있는 것을 그대로 쓰면 된다. 부트매니저라는 것이 OS 전 단계라 뭐 하나 하려면 엄청나게 힘이 드는데 이럴 때는 좋다. 어디서 만들었든 상관없이 굳이 컴파일을 다시 할 필요도 없이 그냥 쓰면 된다.

# 한국어 출력

일단 보자!

```shell
set font=$prefix/fonts/unicode.pf2
if loadfont $font ; then
	set gfxmode=auto
	insmod all_video
	set locale_dir=$prefix/locale
	set lang=ko_KR
	#set lang=en_US
	insmod gettext
fi
terminal_output gfxterm
```

이 내용은 우분투의 /boot/grub/grub.cfg 내용을 참조한 것이다. 한글을 출력할 수 있으려면 화면이 그래픽모드여야 한다. 그리고 한글 글꼴도 필요하다. 일단 그렇게 글꼴이 올려지면 gfxmode를 설정한다. 그래픽으로 어떻게 바꿀 것인지에 대한 것으로 보인다. 그냥 자동으로 설정하고, 관련 모듈을 전부 올려버리는 것으로 처리하고 있다. 설명서에는 vga, vbe, fb, ... 뭐 그런 언급들이 보인다.

locale과 gettext 부분은 출력 문구들을 한국어로 하기 위한 것이다. 영어로 설정하더라도 한글의 표시에는 문제가 없다. 설치한 우분투에는 locale이 영어 밖에 없어 grub2win의 것을 사용했다.

마지막으로 출력이 그래픽모드의 터미널로 가도록 terminal_output을 gfxterm으로 설정한다.

좀 못 생기기는 했지만, 한글이 보인다. 각종 문구도 한국어로 제대로 출력된다. 이 때 표시할 한글은 유니코드를 사용해야 한다. utf-8로 인코딩하면 된다.
