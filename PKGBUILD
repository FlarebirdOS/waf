pkgname=waf
pkgver=2.1.6
pkgrel=1
pkgdesc="General-purpose build system modelled after Scons"
arch=('x86_64')
url="http://waf.io/"
license=('BSD-3-Clause')
depends=('python')
makedepends=('unzip')
source=(https://waf.io/${pkgname}-${pkgver}.tar.bz2
    building-waf.md)
sha256sums=(f9f1a8495ab7470844a05dd2e838017bcff969d92a9aeede7811d6ad74e04707
    55859b3cfd0cea9bc037e0a93c8318b29f944c9a27e0f438879d46318b493392)

prepare() {
    cd ${pkgname}-${pkgver}

    local pyver=$(python3 -c "import sys; print(f'{sys.version_info[0]}.{sys.version_info[1]}')")

    # Force waf-light to use lib64/pythonX.Y/site-packages/waf
    sed -i "s|w = test(i + '/lib/' + dirname)|w = test(i + '/lib64/python${pyver}/site-packages/waf')|" waf-light
}

build() {
    cd ${pkgname}-${pkgver}

    python3 ./waf-light configure --prefix=/usr --libdir=/usr/lib64 build --make-waf

    # removing compiled in vendored library from executable
    sed -i '/^#==>$/,/^#<==$/d' waf
}

package() {
    cd ${pkgname}-${pkgver}

    local python3_sitelib=$(python3 -c "import sysconfig; print(sysconfig.get_paths()['purelib'])")

    install -vDm 755 waf -t ${pkgdir}/usr/bin

    install -vDm 644 wscript -t ${pkgdir}/usr/share/${pkgname}/

    # installing, byte-compiling waflib and stripping pkgdir from it
    install -vDm 644 waflib/*.py -t ${pkgdir}/${python3_sitelib}/waf/waflib/
    install -vDm 644 waflib/Tools/*.py -t ${pkgdir}/${python3_sitelib}/waf/waflib/Tools/
    install -vDm 644 waflib/extras/*.py -t ${pkgdir}/${python3_sitelib}/waf/waflib/extras/

    python3 -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64
    python3 -O -m compileall -d /usr/lib64 ${pkgdir}/usr/lib64

    install -vDm 644 {README,../building-waf}.md -t ${pkgdir}/usr/share/doc/${pkgname}/
}
