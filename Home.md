Welcome to the aic wiki!

	#Building from source (Ubuntu 18.04)
	#Based on https://01.org/projectceladon/documentation/getting_started/on-container

	#Install Docker
	sudo apt-get install apt-transport-https ca-certificates curl
	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
	sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
	sudo apt-get update
	sudo apt-get install -y docker-ce docker-ce-cli containerd.io
	sudo usermod -aG docker $USER

	#Install repo command
	mkdir -p ~/bin
	curl https://storage.googleapis.com/git-repo-downloads/repo >  ~/bin/repo
	chmod a+x ~/bin/repo
	export PATH=~/bin:$PATH

	#Install command requisites
	sudo apt-get update
	sudo apt-get install openjdk-8-jdk git ccache automake \
		   lzop bison gperf build-essential zip curl \
		   zlib1g-dev g++-multilib python-networkx \
		   libxml2-utils bzip2 libbz2-dev libbz2-1.0 \
		   libghc-bzlib-dev squashfs-tools pngcrush \
		   schedtool dpkg-dev liblz4-tool make optipng maven \
		   libssl-dev bc bsdmainutils gettext python-mako \
		   libelf-dev sbsigntool dosfstools mtools efitools \
		   python-pystache git-lfs python3

	#Installing source
	mkdir celadon
	cd celadon
	repo init --depth=1 -u https://github.com/projectceladon/manifest -b celadon/p/mr0/master -m cic
	repo sync -c --no-tags -j $(nproc)

	#Building code
	source build/envsetup.sh
	lunch cic_dev-userdebug
	make cic -j $(nproc)

	#Check for success
	#Output will be at: ~/android/out/target/product/cic_dev/