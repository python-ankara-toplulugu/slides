---
marp: true
lang: tr-TR
class: invert
header: "Python Packaging ve PyPI"
footer: "Slides by [@hasansezertasan]"
paginate: true
_paginate: false
---
<!-- markdownlint-disable MD035 -->
<!-- headingDivider: 3 -->

# Python Packaging ve PyPI

<hr>

Python Ankara Topluluğu, Paketleme 101 Workshop'u için hazırlanmıştır. Python Packaging 🐍, PyPI 📦, GitHub Actions 🤖 ve Trusted Publishing ⭐️ gibi konulara değineceğiz. Sonunda hep birlikte [Test PyPI](https://test.pypi.org/) üzerinden paket dağıtımı yapmış olacağız! 🚀

[@hasansezertasan]

<!-- transition: slide -->

## Sorular?

- `module` nedir?
- `package` nedir?
- `pypi` nedir?
- `pip` nedir?
- `build system` nedir?
- `publishing` nedir?
- GitHub Actions ile nasıl `publishing` yapılır?

## Ama önce, neden?

Ben neden bu konuyu seçtim?

- Ankara Python Topluluğu, açık kaynak projeler ve "paketler" yayınlayabilsin.
- Yakın zamanda bu konularda öğrendiklerimi paylaşmak istedim.

## Module - Modül nedir?

En basit haliyle bir Python dosyasıdır. Herhangi bir Python dosyası modül olarak kullanılabilir.

Örneğin `calc` isimli bir modülü `calc.py` dosyasında oluşturalım.

```python
def add(x, y):
    return (x+y)

def subtract(x, y):
    return (x-y)
```

### Modülün kullanımı

Bu modülü diğer modüllerden, bir scriptten veya Python REPL'den çağırabiliriz.

```python
from calc import add, subtract

print(add(1, 2))
print(subtract(1, 2))
```

## Package - Paket nedir?

Bir Python Paketi, birbiriyle ilişkili bir dizi modülden oluşur. Paket terimi modül teriminin genişletilmiş halidir.

Aşağıda `mylib` isimli bir paketin yapısını görebilirsiniz.

```plaintext
mylib/                 (kök dizin)
    main.py            (ana script)
    mylib/             (kaynak dizini)
        calc.py        (modül dosyası)
        utils.py       (modül dosyası)
        __init__.py    (paket dosyası)
```

### Paketin kullanımı

Bu paketi `main.py` isimli bir modülden kullanalım.

```python
from mylib.calc import add, subtract

print(add(1, 2))
print(subtract(1, 2))
```

## PyPI - Python Paket Endeksi (Python Package Index) nedir?

[Software Repository](https://en.wikipedia.org/wiki/Software_repository): Yazılım deposu, yazılım paketleri için bir depolama konumudur.

[PyPI](https://pypi.org/), [Python Paket Endeksi](https://en.wikipedia.org/wiki/Python_Package_Index), Python için resmi üçüncü taraf yazılım deposudur.

`pypa` (Python Packaging Authority), Python Paketleme için kullanılan temel yazılımlara bakan bir gruptur.

[astral-sh](https://github.com/astral-sh), geçtiğimiz gün [pyx](https://astral.sh/blog/introducing-pyx) adında bir Python Paket Endeksi hazırladığını duyurdu.

## pip - Python Paket İndirme Aracı (Python Package Installer) nedir?

[Package Manager](https://en.wikipedia.org/wiki/Package_manager): Paket yöneticisi, programların kurulumu, güncellenmesi, yapılandırılması ve kaldırılması sürecini tutarlı bir şekilde otomatikleştiren bir yazılımdır.

[pip](https://en.wikipedia.org/wiki/Pip_(package_manager)), Python'da yazılmış bir paket yöneticisidir ve yazılım paketlerini yüklemek ve yönetmek için kullanılır.

[uv](https://docs.astral.sh/uv/), Rust'ta yazılmış bir paket yöneticisidir. `pip` yerine `uv` kullanabilirsiniz.

## Diğer Programlama Dillerinde

Farklı programlama dillerinde bu kavramlar ve araçlar farklı isimlerle ifade edilebilir.

| Programlama Dili | Paket İsmi | Depo | Paket Yöneticisi |
|-----------------|------------|------|-----------------|
| Python          | `package`  | [PyPI](https://pypi.org/) | [pip](https://en.wikipedia.org/wiki/Pip_(package_manager)) |
| Node.js         | `package`  | [npm](https://www.npmjs.com/) | [npm](https://en.wikipedia.org/wiki/Npm_(software)) |
| Ruby            | `gem`      | [RubyGems](https://rubygems.org/) | [gem](https://en.wikipedia.org/wiki/RubyGems) |
| Go              | `package`  | [Go](https://go.dev/ref/mod) | [go](https://en.wikipedia.org/wiki/Go_(programming_language)) |
| Rust            | `crate`    | [Crates.io](https://crates.io/) | [cargo](https://en.wikipedia.org/wiki/Cargo_(package_manager)) |

## Build System - Yapı Sistemi nedir?

[Build System](https://en.wikipedia.org/wiki/Build_system_(software_development)) (Derleme Sistemi), kaynak kodunun derlenmesini ve yürütülebilir bir programa veya kütüphaneye bağlanmasını otomatikleştiren bir araç veya araç setidir.

En basit haliyle, Derleme sistemi bir paketi dağıtıma hazır hale getirmek için kullanılır.

Python ekosisteminde birçok derleme sistemi mevcuttur. Ben yapısal esnekliği ve popülerliği nedeniyle [hatchling](https://hatch.pypa.io/latest/) derleme sistemini tercih ediyorum.

[uv](https://docs.astral.sh/uv/), kendi içerisinde bir derleme sistemi barındırır ve diğer derleme sistemleriyle uyumludur.

## Publishing - Yayınlamak nedir?

Bir paketi ilgili endekslerde yayınlamak için kullanılan bir terimdir.

Günümüzde birçok paket yöneticisi, kendi içerisinde bir yayınlama sistemi barındırır.

## Ellerimizi Kirletme Zamanı

Kendi bilgisayarımızda bir paket oluşturup PyPI üzerinde yayınlayalım.

> Workshop'ta oluşturduğumuz pakete [python-ankara-toplulugu/ossin](https://github.com/python-ankara-toplulugu/ossin) reposundan erişebilirsiniz.


### Araçları Kuralım

Bu aşamada `uv` ve `hatch` kullanılacaktır.

`uv` kurulumu için:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

`hatch` kurulumu için:

```sh
uv tool install hatch
```

### Yeni Proje Oluşturma

Projeyi oluşturacağınız dizinde aşağıdaki komutu çalıştırın:

```sh
uv run hatch new ossin
```

### Versiyon Numarası

Versiyon numarasını `hatch` kullanarak kontrol edebiliriz.

```sh
uv run hatch version minor
```

### Derleme

Projemizi `hatch` kullanarak dağıtıma hazır hale getirelim.

```sh
uv run hatch build
```

### Dağıtım Dosyaları

`hatch` ile oluşturulan dağıtım dosyalarını `dist` dizininde görebiliriz.

```sh
ls -l dist
```

### Dosyaların içeriğine bakalım

```sh
uv run -m zipfile -e dist/ossin-0.1.0-py3-none-any.whl ossin-0.1.0-wheel-unpacked
uv run -m tarfile -e dist/ossin-0.1.0.tar.gz ossin-0.1.0-tar-unpacked
```

### Yayın Zamanı

```sh
uv run hatch publish --repo test --user __token__ --auth <token>
```

> [Test PyPI](https://test.pypi.org/) üzerinde hesap oluşturduktan sonra token oluşturup yukarıdaki komutu çalıştırabilirsiniz.

### Yayını Test Edelim

```sh
uv pip install --index-url https://test.pypi.org/simple/ ossin
```

## GitHub Actions nedir?

[GitHub Actions](https://docs.github.com/en/actions), sürekli entegrasyon ve sürekli dağıtım (CI/CD) işlemlerini otomatikleştirmenizi sağlayan bir platformdur.

Bilgisayarımızda yapabileceğimiz hemen hemen tüm işleri GitHub Actions üzerinde yapabiliriz.

## GitHub Actions ile nasıl `publishing` yapılır?

[hasansezertasan/pyproject](https://github.com/hasansezertasan/pyproject) reposunda [Trusted Publishing](https://docs.pypi.org/trusted-publishers/) süreciyle ilgili basit bir template bulunmaktadır.

## Bonus: `uv run`

`uv` yakın zamanda [PEP 723 – Inline script metadata](https://peps.python.org/pep-0723/) desteğini biraz daha [geliştirdi](https://github.com/astral-sh/uv/pull/15058).

```sh
uv run https://gist.githubusercontent.com/hasansezertasan/c032e9d4824d56f1e4264ae689e88296/raw/b2e0f295dfec03c9dfb8e3bca4943eb23dbb0cb7/main.py
```

> [Simon Willison'dan bir örnek.](https://gist.github.com/simonw/848a3b91169a789bc084a459aa7ecf83)

## Karanlık Sulara Doğru

Buraya kadar konuştuklarımız ilginizi çektiyse,

Araştırmanızı tavsiye ettiğim bazı kavramlar: `wheel`, `egg`, `dist`, `bundle`, `release`, `versioning`, `metadata`, `entry-point`, `namespace`.

İzlemenizi tavsiye ettiğim kaynaklar:

- [How to Build a Complete Python Package Step-by-Step - YouTube](https://www.youtube.com/watch?v=5KEObONUkik&ab_channel=ArjanCodes)
- [An unbiased evaluation of Python packaging tools - Talk Python to Me Ep.436 - YouTube](https://www.youtube.com/watch?v=sxN-Iu-okdo&ab_channel=TalkPython)
- [The past, present, and future of virtual environments - Zanie Blue - YouTube](https://www.youtube.com/watch?v=CV8KRvWKYDw&ab_channel=PyConUS)
- ["The perfect setup? Not setup.py! Building packages the right way" - Caleb Brown (Pycon AU 2024) - YouTube](https://www.youtube.com/watch?v=JC5Dex47vxo&ab_channel=PyConAU)

## Sorusu olan var mı?

## Teşekkürler

[@hasansezertasan]: https://github.com/hasansezertasan
