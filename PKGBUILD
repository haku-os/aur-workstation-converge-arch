pkgname=workstation-converge
pkgver=0.2.0
pkgrel=7
_commit='542e51be540408a0aaa9e81f58e14fba431a71dd'
pkgdesc='Modular, parameterized, layered workstation convergence engine (layers 01-07)'
arch=('any')
url='https://github.com/robert-flo/aur-workstation-converge'
license=('MIT')
options=('!debug')
backup=(
  'etc/workstation-converge/sudoers.json'
)
depends=('bash' 'git' 'acl' 'jq' 'rsync' 'systemd' 'openssl' 'sudo')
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
sha256sums=('13c7941d5f83203a40175b7d85e0c9b194be464b4dca103b9df89ec565ef3e63')

package() {
  local source_dir="${srcdir}/aur-${pkgname}-${_commit}"
  make -C "${source_dir}" DESTDIR="${pkgdir}" PREFIX=/usr install
  install -Dm644 "${source_dir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
