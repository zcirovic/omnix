# OmniKampus Ege


# Screenshot

<h1 align="center">
  <img alt="Volume1" title="#Openedx-Ege-Theme" src="./images/omnikampus-ege.png" />
</h1>

# Description

Ege'in eşsiz güzellikteki yeşil görünümünden ilham alınarak tasarlanan bu tema, doğanın en natural ve sade halini yansıtmaktadır.

# Demo

https://test-lms.artistanbul.io/

# Installation

tutor için:

temayı env/build/openedx/themes/ klasörüne attıktan sonra tutor images build openedx ile build al. Yeni image ile tekrardan başlatın tutor local start -d. Sonra temayı aktif etmek için tutor local do settheme tema-ismi kullan.

devstack için:

temayı devstack/edx-platform/themes klasörüne at,
devstack.py dosyasında
#from .common import _make_mako_template_dirs
#ENABLE_COMPREHENSIVE_THEMING = True
#COMPREHENSIVE_THEME_DIRS = [
#    "/edx/app/edxapp/edx-platform/themes/"
#]
#TEMPLATES[1]["DIRS"] = _make_mako_template_dirs
#derive_settings(__name__)
yorum kısmını normale al
from .common import _make_mako_template_dirs
ENABLE_COMPREHENSIVE_THEMING = True
COMPREHENSIVE_THEME_DIRS = [
    "/edx/app/edxapp/edx-platform/themes/"
]
TEMPLATES[1]["DIRS"] = _make_mako_template_dirs
derive_settings(__name__)
Üstteki görünümdeki gibi,

Sonrasında
make dev.static.lms
make lms-restart

Sonrasında admin panel'den site themes kısmından add kısmından tema isimlerini ekleyebilirsin. Örneğin "dark-theme" veya "red-theme" veya "my-theme" 
