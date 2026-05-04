# **black**_**hole**

Black hole simulation project

Here is the black hole raw code, everything will be inside a src bin incase you want to copy the files

I'm writing this as I'm beginning this project (hopefully I complete it ;D) here is what I plan to do:

1. Ray-tracing : add ray tracing to the gravity simulation to simulate gravitational lensing

2. Accretion disk : simulate accreciate disk using the ray tracing + the halos

3. Spacetime curvature : demonstrate visually the "trapdoor in spacetime" that is black holes using spacetime grid

4. [optional] try to make it run realtime ;D

I hope it works :/

Edit: After completion of project -

## **Building Requirements:**

1. C++ Compiler supporting C++ 17 or newer

2. [Cmake](https://cmake.org/)

3. [Vcpkg](https://vcpkg.io/en/)

4. [Git](https://git-scm.com/)

## **Build Instructions:**

1. Clone the repository:
	-  `git clone https://github.com/kavan010/black_hole.git`
2. CD into the newly cloned directory
	- `cd ./black_hole` 
3. Install dependencies with Vcpkg
	- `vcpkg install`
4. Get the vcpkg cmake toolchain file path
	- `vcpkg integrate install`
	- This will output something like : `CMake projects should use: "-DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake"`
5. Create a build directory
	- `mkdir build`
6. Configure project with CMake
	-  `cmake -B build -S . -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake`
	- Use the vcpkg cmake toolchain path from above
7. Build the project
	- `cmake --build build`
8. Run the program
	- The executables will be located in the build folder

### Alternative: Debian/Ubuntu apt workaround

If you don't want to use vcpkg, or you just need a quick way to install the native development packages on Debian/Ubuntu, install these packages and then run the normal CMake steps above:

```bash
sudo apt update
sudo apt install build-essential cmake \
	libglew-dev libglfw3-dev libglm-dev libgl1-mesa-dev
```

This provides the GLEW, GLFW, GLM and OpenGL development files so `find_package(...)` calls in `CMakeLists.txt` can locate the libraries. After installing, run the `cmake -B build -S .` and `cmake --build build` commands as shown in the Build Instructions.

## **How the code works:**
for 2D: simple, just run 2D_lensing.cpp with the nessesary dependencies installed.

for 3D: black_hole.cpp and geodesic.comp work together to run the simuation faster using GPU, essentially it sends over a UBO and geodesic.comp runs heavy calculations using that data.

should work with nessesary dependencies installed, however I have only run it on windows with my GPU so am not sure!

LMK if you would like an in-depth explanation of how the code works aswell :)


## **Matematiksel ifade (tüm kullanımlar)**

Aşağıda projedeki tüm ana kullanım senaryoları (2D merceklenme, 3D geodezik izleme, disk/parıltı modelleme ve uzay-zaman ızgarası) matematiksel olarak özetlenmiştir.

### 1) Kütleçekim alanı ve temel ölçekler

Siyah deliğin karakteristik yarıçapı Schwarzschild yarıçapıdır:

\[
r_s = \frac{2GM}{c^2}
\]

Burada \(G\) evrensel kütleçekim sabiti, \(M\) kara deliğin kütlesi, \(c\) ışık hızıdır.

### 2) Fotonu/geodeziği izleme (ray tracing çekirdeği)

Işık ışınları eğri uzay-zamanda geodezik denklemi sağlar:

\[
\frac{d^2 x^\mu}{d\lambda^2} + \Gamma^\mu_{\alpha\beta}
\frac{dx^\alpha}{d\lambda}\frac{dx^\beta}{d\lambda}=0
\]

- \(x^\mu(\lambda)\): ışının 4-boyutlu konumu,
- \(\lambda\): afin parametre,
- \(\Gamma^\mu_{\alpha\beta}\): metrikten türetilen Christoffel sembolleri.

Sayısal adımda (özet form):

\[
\mathbf{p}_{n+1}=\mathbf{p}_n + h\,\mathbf{v}_n,
\qquad
\mathbf{v}_{n+1}=\mathbf{v}_n + h\,\mathbf{a}(\mathbf{p}_n,\mathbf{v}_n)
\]

Buradaki \(\mathbf{a}\), geodezik denkleminden gelir; GPU sürümünde bu hesap paralel yapılır.

### 3) 2D lensing görünümü

Zayıf alan yaklaşımında sapma açısı:

\[
\hat{\alpha} \approx \frac{4GM}{c^2 b}
\]

- \(b\): etki parametresi (ışının en yakın geçiş uzaklığı).

Her piksel için ışın yönü \(\hat{\mathbf{d}}\) bulunur, sapma uygulanır ve arka plan örneklenir:

\[
\hat{\mathbf{d}}' = \mathcal{L}(\hat{\mathbf{d}}, M, b)
\]

\(\mathcal{L}\) burada lensleme dönüşümünü temsil eder.

### 4) 3D render ve piksel rengi

Ekrandaki piksel rengi tipik olarak yol boyunca birikimli yazılır:

\[
I_{\text{pixel}} = \int_{\lambda_0}^{\lambda_1}
\epsilon(\mathbf{x}(\lambda))\,T(\lambda)\,d\lambda
\]

- \(\epsilon\): yerel yayım (emissivity),
- \(T\): geçirgenlik/soğurma terimi.

Sayısal ayrık form:

\[
I \approx \sum_k \epsilon_k\,T_k\,\Delta \lambda
\]

### 5) Akresyon diski (parlaklık modeli)

Disk düzleminde örnek bir yarıçap-parlaklık ilişkisi:

\[
\epsilon(r) \propto r^{-q}, \qquad q>0
\]

Doppler/kırmızıya kayma etkileri için gözlenen frekans oranı:

\[
g \equiv \frac{\nu_{obs}}{\nu_{emit}}
\]

ve yoğunluk dönüşümü çoğunlukla:

\[
I_{obs} \sim g^3 I_{emit}
\]

şeklinde kullanılır.

### 6) Uzay-zaman ızgarası görselleştirmesi

Izgara deformasyonu, yerel potansiyel veya metrik bileşenine bağlı bir gömme fonksiyonu ile gösterilir:

\[
z = f(r), \quad r = \sqrt{x^2+y^2}
\]

Örnek (yalnızca görselleştirme amaçlı) potansiyel tabanlı eğrilik:

\[
f(r) \propto -\frac{GM}{r}
\]

Bu, fiziksel 4B geometrinin birebir gömmesi değil; görsel sezgi üretmek için kullanılan bir modeldir.

### 7) Performans/GPU kullanımı (compute shader)

Her piksel/ışın için bağımsız geodezik çözümü:

\[
\text{Ray}_i \;	\longrightarrow\; \text{Thread}_i
\]

Toplam iş yükü yaklaşık:

\[
\mathcal{O}(N_{pixel}\cdot N_{step})
\]

GPU paralelliği, sabit \(N_{step}\) altında efektif süreyi ciddi biçimde düşürür.
