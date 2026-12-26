pkgname=workstation-converge
pkgver=0.1.0
pkgrel=1
_commit='7693a98d1b0487cdf7c44bf4adcfb5985dc6edf8'
pkgdesc='Modular, parameterized, layered workstation convergence engine (layers 01-07)'
arch=('any')
url='https://github.com/haku-os/aur-workstation-converge'
license=('MIT')
options=('!debug')
depends=('bash' 'git' 'acl' 'jq' 'rsync' 'systemd')
optdepends=(
  'chezmoi: orquestación de dotfiles desde repositorios propios'
  'forkhub: gestión y sincronización de flota de forks (dúo aur-forkhub)'
  'google-dev: configuración de Java 21, adbusers y Android SDK (dúo aur-google-dev)'
  'shared_dir: estructura compartida /z* y watchers ACL (dúo aur-shared_dir)'
  'synchub: sincronización declarativa rclone/Btrfs (dúo aur-synchub)'
  'yay: instalación de paquetes AUR'
  'curl: descarga de fondos globales configurables'
  'pciutils: detección de GPU Intel para fix i915'
)
source=(
  "${pkgname}-${_commit}.tar.gz::${url}/archive/${_commit}.tar.gz"
)
sha256sums=('4c73f196d450f24e622e9498d2a853f52b2b89083821d756fa83d10d8fcde43a')

package() {
  local source_dir="${srcdir}/aur-${pkgname}-${_commit}"
  make -C "${source_dir}" DESTDIR="${pkgdir}" PREFIX=/usr install
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
